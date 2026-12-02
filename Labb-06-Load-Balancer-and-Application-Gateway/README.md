# Lab 06 – Implementera hantering av nätverkstrafik (Load Balancer & Application Gateway)

Målet med labben var att konfigurera belastningsutjämning på både Layer 4 (Azure Load Balancer) och Layer 7 (Azure Application Gateway). Scenariot kräver en publik webbplats som fördelar inkommande förfrågningar över flera virtuella maskiner, samt dirigerar specifik trafik (bilder respektive video) till dedikerade backend-pooler via sökvägsbaserad routning (*path-based routing*).

---

## Genomförande

### Task 1: Infrastruktur och VM-etablering
1. **Scope & Quota-audit:** Använde PowerShell för att kontrollera tillåtna regioner och verifiera VM-kvoter via `Get-AzVMUsage` innan distribution. Valde slutligen regionen `austriaeast`.
2. **Nätverkskonfiguration:** Skapade ett VNet (`10.60.0.0/22`) med tre subnät (`subnet0`, `subnet1`, `subnet2` som alla är `/24`) och kopplade en NSG med tillåtande regler för HTTP (port 80) och RDP (port 3389).
3. **Virtuella maskiner:** Distribuerade tre Windows Server 2025-maskiner (`az104-06-vm0`, `az104-06-vm1`, `az104-06-vm2`).
4. **Metoder för konfiguration av webbserver (IIS):**
   * **Manuell via RDP:** Inloggning och körning av PowerShell lokalt på maskinen (testades på `vm0`).
   * **Azure Run Command (`Invoke-AzVMRunCommand`):** Fjärrkörning av skript direkt mot Azure VM Agent utan krav på öppen RDP-port. Användes för att konfigurera standardstartsidan och `/video`-katalogen.
   * **Custom Script Extension (CSE):** Automatiserad provisionering där skript laddades upp till Azure Blob Storage med en SAS-token (`fileUris`) och exekverades lokalt av agenten under driftsättningen.

```text
Provisioneringsmetoder för Azure VM:
┌─────────────────────────┬──────────────┬─────────────────────────┐
│ Metod                   │ Kräver RDP?  │ Användningsområde       │
├─────────────────────────┼──────────────┼─────────────────────────┤
│ Manuell RDP             │ Ja           │ Engångsarbete / Felsök  │
│ Run Command             │ Nej          │ Snabb fjärrexekvering   │
│ Custom Script Extension │ Nej          │ Automatisk deployment   │
│ ARM / Bicep Extension   │ Nej          │ Infrastructure as Code  │
└─────────────────────────┴──────────────┴─────────────────────────┘
```

### Task 2: Azure Load Balancer (Layer 4)
Implementerade en publik Azure Load Balancer i Standard SKU framför virtuella maskiner i samma VNet:
1. Skapade en Load Balancer (`az104-lb`) med en publik Frontend IP.
2. Skapade en **Backend Pool** och associerade nätverkskorten (NIC) för de virtuella maskinerna.
3. Skapade en **Health Probe** (HTTP port 80) för att avgöra vilka instanser som är friska och kan ta emot trafik.
4. Skapade en **Load Balancing Rule** som dirigerar inkommande trafik på port 80 till samma port i backend-poolen.

```text
Arkitektur – Azure Load Balancer (L4):
Internet
   │
   ▼
Frontend Public IP (Exponeras utåt)
   │
   ▼
Load Balancer (Layer 4 TCP/UDP)
   │
   ├─► VM1 (10.60.1.4) ── Privat IP
   └─► VM2 (10.60.2.4) ── Privat IP
```

Genom att placera resurserna bakom en Load Balancer minimeras attackytan: enbart lastbalanserarens publika IP exponeras, medan serverinstanserna förblir dolda bakom privata IP-adresser.

### Task 3: Azure Application Gateway (Layer 7)
Implementerade en Application Gateway för att möjliggöra avancerad HTTP-routning och sessionshantering:
1. **Dedikerat subnät:** Skapade ett subnät i VNet:et (`subnet-appgw`, `10.60.3.224/27`). Application Gateway kräver ett eget dedikerat subnät på minst `/27`.
2. **Backend Pools:** Skapade tre separata logiska pooler:
   * `az104-appgwbe`: Standardpool med både `VM1` och `VM2`.
   * `az104-imagebe`: Dedikerad pool för bildtrafik (`VM1`).
   * `az104-videobe`: Dedikerad pool för videotrafik (`VM2`).
3. **HTTP Settings:** Konfigurerade port 80 med Cookie-based Affinity och aktiverade Connection Draining för kontrollerad urkoppling vid underhåll.
4. **Path-Based Routing:**
   * `/image/*` ──► Dirigeras till `az104-imagebe` (`VM1`).
   * `/video/*` ──► Dirigeras till `az104-videobe` (`VM2`).
   * Standard/Övrigt ──► Dirigeras till `az104-appgwbe` (Balanseras mellan `VM1` och `VM2`).

```text
Trafikflöde i Application Gateway:
Användare (HTTP:80)
    │
    ▼
[Listener] ── Tar emot trafiken
    │
    ▼
[Path-based Rule] ── Granskar URL-strukturen
    │
    ├── /image/*  ──► az104-imagebe (VM1) ──► C:\inetpub\wwwroot\image\
    ├── /video/*  ──► az104-videobe (VM2) ──► C:\inetpub\wwwroot\video\
    └── Default   ──► az104-appgwbe (VM1+VM2)
```

> **Arkitekturregel (L → P → B → H):**  
> **L**istener (Tar emot) ──► **P**ath Rule (Väljer väg) ──► **B**ackend Pool (Väljer server) ──► **H**TTP Settings (Bestämmer protokoll/port).

---

## PowerShell-automatisering och diagnostik

### Granska och hantera kapslade Azure-objekt
När cmdlets som `Get-AzVMUsage` exekveras returneras ofta komplexa objektstrukturer där relevanta strängvärden ligger kapslade:

```powershell
# Inspektera kapslade egenskaper i VMUsage-objektet
$usage = Get-AzVMUsage -Location "austriaeast"
$usage[0].Name.Value           # Sträng: "LowPriorityCores"
$usage[0].Name.LocalizedValue  # Sträng: "Total Regional Low-priority vCPUs"

# Extrahera kvoter med anpassade kolumner (Calculated Properties)
Get-AzVMUsage -Location "austriaeast" | 
    Where-Object { $_.Limit -gt 0 } | 
    Select-Object `
        @{Name='Resource'; Expression={$_.Name.LocalizedValue}}, 
        CurrentValue, 
        Limit
```

### Konfiguration av Custom Script Extension med Blob Storage SAS

```powershell
$rgName   = "az104-rg-austriaeast"
$location = "austriaeast"
$sasUri   = "[https://scriptbigboi.blob.core.windows.net/scripts/installiis.ps1](https://scriptbigboi.blob.core.windows.net/scripts/installiis.ps1)?<SAS-TOKEN>"

Set-AzVMCustomScriptExtension `
    -ResourceGroupName $rgName `
    -VMName "az104-06-vm2" `
    -Location $location `
    -Name "InstallIIS" `
    -FileUri $sasUri `
    -Run "installiis.ps1"
```

---

## Jämförelse: Load Balancer vs. Application Gateway

| Egenskap | Azure Load Balancer | Azure Application Gateway |
|---|---|---|
| **OSI-nivå** | Layer 4 (Transport: TCP / UDP) | Layer 7 (Applikation: HTTP / HTTPS / HTTP/2) |
| **Routningsbeslut** | IP-adress och port (5-tuple hash) | URL-sökväg, Host Headers, Cookies |
| **Säkerhetsfunktioner** | Endast nätverksnivå (kopplas med NSG) | Möjlighet till integrerad Web Application Firewall (WAF) |
| **SSL/TLS-terminering** | Stöds ej (pass-through) | Stöd för SSL-offloading och end-to-end-kryptering |
| **Subnätkrav** | Kan ligga i samma subnät som resurser | Kräver ett eget dedikerat subnät (minst `/27`) |

---

## ARM Template: Custom Script Extension via fileUris

Istället för att hårdkoda PowerShell-kommandon i klartext inuti mallen används `fileUris` för att hämta skriptet från ett privat lagringskonto:

```json
{
  "type": "Microsoft.Compute/virtualMachines/extensions",
  "apiVersion": "2023-03-01",
  "name": "[concat(parameters('virtualMachines_az104_06_vm2_name'), '/customScriptExtension')]",
  "location": "[resourceGroup().location]",
  "dependsOn": [
    "[resourceId('Microsoft.Compute/virtualMachines', parameters('virtualMachines_az104_06_vm2_name'))]"
  ],
  "properties": {
    "autoUpgradeMinorVersion": true,
    "publisher": "Microsoft.Compute",
    "type": "CustomScriptExtension",
    "typeHandlerVersion": "1.10",
    "settings": {
      "fileUris": [
        "[https://scriptbigboi.blob.core.windows.net/scripts/installiis.ps1](https://scriptbigboi.blob.core.windows.net/scripts/installiis.ps1)?<SAS-TOKEN>"
      ],
      "commandToExecute": "powershell.exe -ExecutionPolicy Bypass -File installiis.ps1"
    }
  }
}
```

---

## Cleanup
Raderade alla skapade resursgrupper för labben via PowerShell med `-like`-filtrering och `-Force` för att undvika manuell bekräftelse per resurs:

```powershell
Get-AzResourceGroup | 
    Where-Object { $_.ResourceGroupName -like "az104-rg6-*" } | 
    ForEach-Object { Remove-AzResourceGroup -Name $_.ResourceGroupName -Force }
```

---

## Reflektion och slutsatser

* **Policy vs. Quota:** En Azure Policy avgör *vad* och *var* du har rätt att distribuera, medan Resource Quotas sätter den hårda gränsen för *hur mycket* beräkningskapacitet eller publika IP-adresser prenumerationen tillåts förbruka i regionen.
* **Trafikstyrning i Layer 7:** Application Gateway inspekterar själva HTTP-trafiken. En förfrågan till `/video/*` omdirigeras på applikationsnivå till rätt pool utan att klienten behöver veta vilken specifik virtuell maskin som svarar.
* **Säker proviantdragning:** Att distribuera skript via Blob Storage med tidsbegränsade SAS-tokens och Custom Script Extension eliminerar behovet av öppna inkommande management-portar (som RDP/SSH) och publika IP-adresser på enskilda virtuella maskiner.