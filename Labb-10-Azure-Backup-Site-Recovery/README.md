# Lab 10 – Implementera dataskydd (Azure Backup & Azure Site Recovery)

Målet med labben var att implementera och utvärdera dataskydd för virtuella maskiner i Azure. Fokus låg på att förstå skillnaderna mellan säkerhetskopiering av data (Azure Backup) och kontinuerlig katastrofåterställning (Azure Site Recovery – ASR). Labben omfattade konfigurering av ett Recovery Services-valv (RSV), schemaläggning av backuppolicyer, diagnostikloggning samt replikering och redundans mellan Azure-regioner.

---

## Genomförande

### Task 1: Driftsätta infrastruktur via anpassad ARM-mall
1. Öppnade mallfilerna och anpassade konfigurationen för att optimera resursanvändningen mot prenumerationskvoterna:
   * Ändrade VM-storleken från `Standard_D2s_v2` till den mer resurssnåla `Standard_DS1_v2` (sparade en vCPU).
   * Uppdaterade operativsystemsavbildningen från Windows Server 2022 till Windows Server 2025.
2. Namngav filerna strukturerat enligt praxis (`template.json` och `template.parameters.json`).
3. Genomförde en **Custom deployment** i portalen utan fel.

### Task 2: Skapa och konfigurera ett Recovery Services Vault (RSV)
Ett Recovery Services-valv används för att lagra och hantera återställningspunkter och säkerhetskopior:
1. Skapade ett valv med namnet `az104-rsv-region1`.
2. Under **Properties** > **Backup Configuration**:
   * Granskade lagringsredundansen (LRS, GRS, ZRS). 
   > **Viktigt:** Lagringsredundansen kan **endast** ändras innan några resurser har säkerhetskopierats till valvet. När data väl skyddas låses inställningen.
3. Under **Security Settings**:
   * Granskade **Soft Delete** (skyddar säkerhetskopierad data mot oavsiktlig eller illasinnad radering under en karenstid på vanligtvis 14 dagar).

### Task 3: Konfigurera backup på VM-nivå
1. Gick till valvet > **Overview** > **+ Backup**.
2. Valde arbetsbördan **Azure Virtual Machine**.
3. Skapade en anpassad policy med daglig schemalagd körning klockan 12:00 samt definierad kvarhållningspolicy (*retention policy*).
4. Associerade den virtuella maskinen till policyn och initierade en första manuell säkerhetskopiering omedelbart (**Backup now**) för att inte behöva vänta in schemat.

### Task 4: Övervaka Azure Backup och diagnostik
1. Skapade ett Azure Storage Account (`Standard_LRS`) avsett för logglagring.
2. Navigerade till Recovery Services-valvet > **Diagnostic settings** > **Add diagnostic setting**.
3. Dirigerade diagnostikloggar och mätvärden (t.ex. `CoreAzureBackup`, `AddonAzureBackupJobs`) till lagringskontot för historisk granskning och felsökning.
> **Struktur:**  
> * **Recovery Services Vault:** Lagrar själva säkerhetskopiorna (återställningspunkterna).  
> * **Diagnostic Settings / Storage Account:** Lagrar driftsloggar, statusrapporter och telemetri om backupjobben.

### Task 5: Replikering och Disaster Recovery med Azure Site Recovery (ASR)
1. Undersökte hur replikering av en virtuell maskin konfigureras från primärregionen till en sekundär målregion via Azure Site Recovery.
2. **Kapacitetsutmaning i studentmiljö:**
   * ASR kräver att ett Azure Automation Account skapas för att orkestrera replikeringsprocesser och runbooks.
   * I den begränsade studentprenumerationen fanns policyrestriktioner mot att skapa Automation Accounts i målområdet, vilket blockerade slutförandet av den fulla ASR-etableringen.
   * Scenariot gav dock en tydlig teknisk förståelse för ASR:s beroenden och arkitektur.

---

## Azure Backup (RSV) vs. Azure Site Recovery (ASR)

Det är kritiskt att skilja på dataskydd (Backup) och tillgänglighet/verksamhetskontinuitet (Disaster Recovery):

```text
Azure Backup (Data Protection)
Produktions-VM ──► Säkerhetskopia (Snapshot / Data) ──► Recovery Services Vault
* Mål: Återskapa förlorad, korrupt eller raderad data.
* Återställning: Data återställs oftast i samma region; kräver att en ny VM byggs upp från valvet.

Azure Site Recovery (Business Continuity & Disaster Recovery)
Produktions-VM (Region 1)
       │
       ▼ Kontinuerlig blockreplikering (Diskar, metadata, nätverkskonfig)
Vilande replika (Region 2)
       │
       ▼ Vid regional incident: FAILOVER
Aktiv produktions-VM i Region 2 startas omedelbart
* Mål: Skydda applikationens tillgänglighet och minimera driftstopp (RTO/RPO).
* Återställning: Tjänsten körs vidare i den sekundära regionen.
```

### Jämförelse

| Egenskap | Azure Backup (RSV) | Azure Site Recovery (ASR) |
|---|---|---|
| **Huvudsyfte** | Skyddar **DATA** (mot oavsiktlig radering/ransomware) | Skyddar **TILLGÄNGLIGHET** (mot regionala datacenteravbrott) |
| **Driftkostnad** | Låg (betalar enbart för lagrad backupdata och instanslicens) | Högre (replikerade diskar, lagring och nätverk i målregionen) |
| **RTO (Recovery Time)** | Timmar (data måste laddas ned och en ny VM provisioneras) | Minuter (en förberedd VM bootas upp direkt vid failover) |
| **Mekanism** | Schemalagda ögonblicksbilder (Point-in-time snapshots) | Kontinuerlig asynkron datablock-replikering |

---

## Raderingsprocedur för Recovery Services Vault

Till skillnad från vanliga Azure-resurser går det inte att radera en resursgrupp som innehåller ett aktivt Recovery Services-valv rakt av. Azure skyddar backuper mot oavsiktlig radering:

```text
Arbetsgång för att radera ett Recovery Services Vault:
1. Gå till valvet ──► Backup Items
2. Klicka på varje skyddat objekt (t.ex. virtuell maskin)
3. Välj "Stop backup" ──► Välj alternativet "Delete backup data"
4. Bekräfta raderingen (ange orsak och resursnamn)
5. Om Soft Delete är aktivt: Stäng av Soft Delete i valvets säkerhetsinställningar eller vänta ut karenstiden
6. Radera själva Recovery Services-valvet
7. Radera resursgruppen via portalen eller PowerShell
```

---

## PowerShell-kommandon

```powershell
# 1. Lista skyddade virtuella maskiner i valvet
$vault = Get-AzRecoveryServicesVault -ResourceGroupName "az104-rg10" -Name "az104-rsv-region1"
Get-AzRecoveryServicesBackupItem -VaultId $vault.ID -WorkloadType "AzureVM"

# 2. Rensa resursgruppen efter att valvet tömts
Remove-AzResourceGroup -Name "az104-rg10" -Force
```

---

## Cleanup
1. Avbröt backuper och raderade säkerhetskopieringsdata från alla Backup Items i valvet.
2. Inaktiverade Soft Delete i valvets säkerhetsinställningar för att tillåta omedelbar borttagning.
3. Raderade Recovery Services-valvet.
4. Raderade resursgruppen `az104-rg10`, vilket rensade den virtuella maskinen, tillhörande diskar, nätverkskort och lagringskonton.

---

## Reflektion och slutsatser

* **Backup är inte katastrofskydd:** Om en hel Azure-region drabbas av ett omfattande haveri kan ett lokalt redundant valv (LRS) i samma region inte hjälpa till att hålla tjänsten igång. För verksamhetskritiska system krävs antingen geo-redundant backup (GRS med Cross-Region Restore) eller ASR till en sekundär region.
* **ASR kör inte dubbla maskiner i onödan:** En vanlig missuppfattning är att ASR kräver att två identiska servrar står påslagna 24/7. ASR replikerar diskarna kontinuerligt, men själva beräkningsresursen (Compute/VM) skapas och startas först när en faktisk **Failover** initieras.
* **Soft Delete som skyddsbarriär:** Skyddsmekanismen Soft Delete är avgörande i produktionsmiljöer för att förhindra att hotaktörer eller misstag raderar historiska säkerhetskopior. I labbmiljöer innebär det dock att man aktivt måste stänga av funktionen eller rensa papperskorgen innan valvet kan avvecklas.