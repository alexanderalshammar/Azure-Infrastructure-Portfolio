# Lab 07 – Hantera Azure Storage

Målet med labben var att förstå och konfigurera Azure Storage Accounts, utforska skillnader i datatyper och redundansnivåer, konfigurera livscykelhantering (*Lifecycle Management*) för blobbar, säkra åtkomsten med delade åtkomstsignaturer (SAS) samt begränsa nätverksåtkomsten via Service Endpoints och lagringskontots integrerade brandvägg.

---

## Genomförande

### Task 1: Skapa lagringskonto och konfigurera nätverksbrandvägg
1. **Skapa resursgrupp och lagringskonto:**
   * Skapade resursgrupper dynamiskt via en PowerShell-loop baserad på tillåtna regioner från prenumerationens policytilldelning.
   * Skapade ett Azure Storage Account i standardprestandanivå (*Standard performance tier*). 
   > **Namnkonvention:** Namn på Storage Accounts måste vara globalt unika och får enbart innehålla gemener (små bokstäver) och siffror (3–24 tecken).
2. **Redundansbegränsningar:**
   * Noterade att GRS (Geo-Redundant Storage) inte var tillgängligt i alla regioner (t.ex. saknades det i `austriaeast`). Valet av redundansmodell (LRS, ZRS, GRS) beror därför på regionalt stöd.
3. **Konfigurera brandvägg (Selected Networks):**
   * Under fliken **Networking** sattes *Public network access* till **Enabled from selected virtual networks and IP addresses**.
   * Lade under *Firewall* till min egen klients publika IPv4-adress för att kunna administrera kontot under pågående labb.

---

## Blob-typer och livscykelhantering

Azure Blob Storage delar in data i olika typer beroende på användningsmönster:

| Typ | Användningsområde | Egenskap |
|---|---|---|
| **Block Blob** | Dokument, bilder, videor, säkerhetskopior | Standardtypen; stöder nivåerna Hot, Cool, Cold och Archive |
| **Append Blob** | Loggar, granskningsspår (*audit trails*), telemetri | Optimerad för att addera data i slutet av filen utan ändring i befintligt innehåll |
| **Base Blob** | Den aktiva, aktuella versionen av en fil | Det huvudsakliga målet för Lifecycle Management |
| **Snapshot** | Skrivskyddad ögonblicksbild vid en viss tidpunkt | Används som säkerhetskopia |
| **Version** | Tidigare versioner av en fil | Skapas automatiskt när Blob Versioning är aktivt |

### Lifecycle Management (Regelverk)
Skapade en regel för automatisk kostnadsoptimering:
* Filtrerade på **Block blobs** och målet **Base blobs**.
* Konfigurerade regeln så att filer som inte ändrats på ett visst antal dagar flyttas automatiskt från **Hot** till **Cool**, och därefter till **Archive** eller raderas.

---

### Task 2: Containrar, RBAC och SAS-tokens
1. Skapade en blob-container och lade till en mappstruktur med uppladdade testbilder.
2. Tilldelade nödvändiga Azure RBAC-roller för dataplanet på resurs- och containernivå:
   * **Storage Blob Data Contributor** (tillåter läs-, skriv- och raderingsåtgärder via Entra ID).
   * **Storage File Data Privileged Contributor** (motsvarande behörighet för filresurser).
3. Etablerade åtkomst via **Shared Access Signature (SAS)**:
   * Jämförde Account Key SAS med User Delegation SAS.

```text
Jämförelse av SAS-typer:

🔑 Account Key SAS
├── Signeras direkt med Storage Account Key
├── Ger bred åtkomst kopplad till hela kontot
└── Kan inte användas om "Shared Key Access" är inaktiverat

👤 User Delegation SAS (Best Practice)
├── Signeras via en User Delegation Key hämtad via Microsoft Entra ID
├── Begränsas strikt av användarens Azure RBAC-roll
└── Rekommenderas av Microsoft för maximal säkerhet
```

---

### Task 3: Azure Files, Service Endpoints och nätverksisolering
1. **Azure Files (Filresurs):**
   * Skapade en ny filresurs (`share1`) under valt prestandasteg (*Transaction optimized*, *Hot*, *Cool* eller *Premium*).
   * Verifierade och hanterade filer direkt i webbläsaren via **Storage Browser**.
2. **Virtuellt nätverk & Service Endpoint:**
   * Skapade ett VNet (`vnet1`) med ett subnät.
   * Aktiverade en **Service Endpoint** för `Microsoft.Storage` på subnätet. Detta dirigerar trafiken internt över Azures stamnät direkt till lagringskontot utan att gå via det publika internet.
3. **Brandväggsvalidering:**
   * Lade till `vnet1` under tillåtna nätverk i lagringskontots brandvägg.
   * Tog bort min egen klients publika IP-adress från listan över godkända adresser.
   * **Resultat:** Åtkomst via webbläsare/Storage Browser blockerades omedelbart med felmeddelandet *"This request is not authorized to perform this operation"*, trots fullständiga behörigheter i rollen som administratör.

---

## Säkerhetsmodell: Nätverk vs. Identitet

En av labbmiljöns viktigaste principer är utvärderingsordningen mellan nätverkssäkerhet och identitetskontroll:

```text
Utvärderingsordning vid anrop:

            Inkommande anrop
                   │
                   ▼
     ┌───────────────────────────┐
     │  Dörr 1: Nätverkskontroll │
     │  (Brandvägg, VNet, IP)    │
     └─────────────┬─────────────┘
                   │
        Godkänd?  ─┼─► NEJ ──► Blockeras direkt (403 Forbidden)
                   │
                  JA
                   │
                   ▼
     ┌───────────────────────────┐
     │  Dörr 2: Identitets-      │
     │  auktorisering            │
     │  (RBAC, SAS-token, Nyckel)│
     └─────────────┬─────────────┘
                   │
        Godkänd?  ─┼─► NEJ ──► Blockeras (Unauthorized)
                   │
                  JA
                   │
                   ▼
            Åtkomst beviljad
```

* **Nätverksregeln vinner alltid:** En SAS-token eller en ägarroll (*Owner*) kan aldrig kringgå lagringskontots nätverksbrandvägg. Både nätverkskontrollen (Dörr 1) och identitetskontrollen (Dörr 2) måste vara uppfyllda för att begäran ska gå igenom.
* **Publik fildelning ("Dropbox-konfiguration"):** För att dela en fil publikt via en SAS-URL måste nätverksbrandväggen vara öppen (*Enabled from all networks*), SAS-tokenen vara begränsad till enbart läsbehörighet (*Read*), ha en kort giltighetstid och tvinga fram HTTPS.

---

## PowerShell-automatisering

```powershell
# 1. Hämta godkända regioner från policy och skapa resursgrupper dynamiskt
$assignment = Get-AzPolicyAssignment -Name "sys.regionrestriction"
$baseName   = "az104-rg7"

foreach ($location in$assignment.Parameter.listOfAllowedLocations.value) {
    New-AzResourceGroup `
        -Name "$baseName-$location" `
        -Location $location
}

# 2. Rensa alla labbens skapade resursgrupper
Get-AzResourceGroup | 
    Where-Object { $_.ResourceGroupName -like "az104-rg7-*" } | 
    ForEach-Object { Remove-AzResourceGroup -Name $_.ResourceGroupName -Force }
```

---

## Sammanfattning av lagringskomponenter

| Tjänst | Format | Primärt användningsområde | Åtkomstprotokoll |
|---|---|---|---|
| **Blob Storage** | Ostrukturerat | Dokument, säkerhetskopiering, streaming | REST API, HTTP/HTTPS |
| **Azure Files** | Strukturerat filsystem | Delade nätverksmappar, lift-and-shift | SMB 3.0, NFS 4.1, REST |
| **Azure Queues** | Meddelandeköer | Asynkron kommunikation mellan mikrotjänster | REST API, HTTP/HTTPS |
| **Azure Tables** | NoSQL (Nyckel/Värde) | Strukturerade schemalösa datamängder | REST API, HTTP/HTTPS |

---

## Cleanup
Raderade samtliga resursgrupper skapade för labben, vilket automatiskt rensar lagringskonton, filresurser, containrar och tillhörande virtuella nätverk:

```powershell
Get-AzResourceGroup | 
    Where-Object { $_.ResourceGroupName -like "az104-rg7-*" } | 
    ForEach-Object { Remove-AzResourceGroup -Name $_.ResourceGroupName -Force }
```

---

## Reflektion och slutsatser

* **Nätverksanslutning kontra autentisering:** Att vara inloggad med full administrativ behörighet i Azure-portalen garanterar inte dataåtkomst. Lagringskontots brandvägg filtrerar anrop innan autentiseringslagret granskar användarens token.
* **Säker generering av SAS-tokens:** User Delegation SAS är alltid att föredra framför kontonycklar i produktionsmiljöer eftersom de kan spåras direkt till enskilda Entra ID-användare och återkallas centralt via RBAC utan att hela kontonyckeln behöver roteras.
* **Kostnadsstyrning:** Genom att kombinera rätt datalagringsnivå (Hot/Cool/Archive) med automatiserade regler i Lifecycle Management säkerställs att data automatiskt flyttas till billigare lagringsklasser när den åldras.