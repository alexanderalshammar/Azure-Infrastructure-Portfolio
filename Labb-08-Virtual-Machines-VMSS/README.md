# Lab 08 – Hantera virtuella maskiner och Virtual Machine Scale Sets (VMSS)

Målet med labben var att utforska driftsättning, manuell och automatisk skalning av beräkningsresurser i Azure. Först undersöktes manuell vertikal och horisontell skalning av virtuella maskiner i separata tillgänglighetszoner (*Availability Zones*), följt av automatiserad autoskalning med hjälp av Virtual Machine Scale Sets (VMSS).

---

## Tillgänglighetsmodeller och SLA

Azure erbjuder flera nivåer för feltolerans och hög tillgänglighet (HA):

```text
Availability Set
├── Skyddar mot lokala hårdvaru- och rackfel (Update/Fault Domains)
├── Placeras inom samma fysiska datacenter
└── 99.95 % SLA

Availability Zone
├── Separata, feltoleranta fysiska datacenter inom samma region (egen kraft, kylning, nätverk)
├── Zonindelning: Zone 1, Zone 2, Zone 3
└── 99.99 % SLA

VM Scale Set (VMSS)
├── Hanterar en uppsättning identiska virtuella maskiner
├── Kan sprida instanser över flera tillgänglighetszoner
└── Har inbyggt stöd för regelbaserad horisontell autoskalning
```

---

## Genomförande

### Task 1: Driftsätta virtuella maskiner i tillgänglighetszoner
Målet var att placera två fristående virtuella maskiner i olika tillgänglighetszoner (t.ex. Zone 1 och Zone 2) inom samma Azure-region för att nå maximalt SLA (99.99 %):
* När en virtuell maskin driftsätts skapas och hanteras de underliggande resurserna (nätverkskort/NIC, hanterade diskar och eventuell publik IP-adress) som oberoende objekt i resursgruppen.
* **Kapacitetsutmaning i labbmiljö:** Ett vanligt fel vid distribution i delade prenumerationer är `SkuNotAvailable` (kapacitetsbegränsningar för den valda VM-storleken i en specifik region/zon). Lösningen är att auditera tillgängliga SKU:er eller byta region.

### Task 2: Manuell vertikal skalning och dischantering
Vertikal skalning innebär att ändra hårdvarustorleken på en befintlig maskin:
1. **Stänga av och avallokera:** Navigerade till maskinen och valde **Stop**. Först när statusen visar `Stopped (deallocated)` upphör beräkningskostnaden (*compute costs*) och icke-statiska publika IP-adresser släpps.
2. **Ändra storlek (Resize):** Under bladet **Availability + scale** > **Size** valdes en ny SKU för att tilldela mer eller mindre CPU/RAM.
3. **Koppla loss datadiskar (Detach):**
   * Vid behov kan en datadisk kopplas bort från maskinen via **Disks** > **Detach** > **Apply**.
   * Att göra en *detach* raderar inte disken; den kvarstår som en intakt `Managed Disk` i resursgruppen och kan senare kopplas till en annan instans.

### Task 3: Konfigurera Virtual Machine Scale Sets (VMSS)
VMSS minskar den administrativa arbetsbördan genom att automatiskt provisionera och hantera en grupp identiska maskiner:
1. Skapade en VMSS-definition baserad på en gemensam operativsystemsavbildning.
2. Konfigurerade nätverket med en integrerad nätverkssäkerhetsgrupp (NSG) för HTTP-trafik och kopplade instanserna direkt till en Azure Load Balancer med en gemensam publik IP.
3. Till skillnad från enskilda VM:ar (som är låsta till en zon) kan en VMSS automatiskt sprida instanser jämnt över Zon 1, 2 och 3.

### Task 4: Konfigurera automatisk horisontell skalning (Autoscale)
I en VMSS styrs kapaciteten av regler för utskalning (*scale out*) och inskalning (*scale in*):
1. **Metrisk regel (Scale Out):**
   * **Mätvärde:** Genomsnittlig CPU-belastning (*Average CPU load*) > 70 % under en tidsperiod på 10 minuter.
   * **Åtgärd:** Öka antalet instanser med 50 % (eller med ett fast antal instanser).
2. **Instansgränser (Instance Limits):**
   * Definierade minimi-, standard- och maximigränser för antalet noder för att förhindra okontrollerad kostnadsökning samt säkerställa grundläggande tillgänglighet:
     * **Minimum:** Minsta tillåtna antal instanser (t.ex. 2).
     * **Maximum:** Taket för utskalning under hög belastning (t.ex. 10).
     * **Default:** Standardantalet instanser vid systemstart eller vid utebliven telemetri.

---

## PowerShell-automatisering

### Skapa en virtuell maskin i en specifik zon

```powershell
# Skapa en virtuell maskin i Tillgänglighetszon 1 via PowerShell
New-AzVm `
    -ResourceGroupName 'az104-rg8' `
    -Name 'myPSVM' `
    -Location 'East US' `
    -Image 'Win2019Datacenter' `
    -Zone '1' `
    -Size 'Standard_D2s_v5' `
    -Credential (Get-Credential)

# Kontrollera driftstatus och avallokerat tillstånd
Get-AzVM -ResourceGroupName 'az104-rg8' -Name 'myPSVM' -Status | 
    Select-Object Name, ProvisioningState, PowerState
```

### Dynamisk hantering av resursgrupper

```powershell
# 1. Hämta tillåtna regioner från begränsande policy
$assignment = Get-AzPolicyAssignment -Name "sys.regionrestriction"
$baseName   = "az104-rg8"

foreach ($location in $assignment.Parameter.listOfAllowedLocations.value) {
    New-AzResourceGroup `
        -Name "$baseName-$location" `
        -Location $location
}

# 2. Rensa alla labbens resursgrupper
Get-AzResourceGroup | 
    Where-Object { $_.ResourceGroupName -like 'az104-rg8-*' } | 
    ForEach-Object { Remove-AzResourceGroup -Name $_.ResourceGroupName -Force }
```

---

## Jämförelse: Enskild VM vs. VMSS

| Egenskap | Fristående Azure VM | Virtual Machine Scale Set (VMSS) |
|---|---|---|
| **Zonplacering** | Enskild instans är bunden till exakt en zon | Sprider instanser automatiskt över flera zoner |
| **Skalningstyp** | Primärt vertikal (ändra CPU/RAM manuellt) | Horisontell (ändra antalet noder dynamiskt) |
| **Automatisering** | Kräver manuellt ingripande eller externa skript | Inbyggd autoskalning baserat på CPU, minne eller schema |
| **Konfiguration** | Varje VM administreras individuellt | Alla noder är identiska och bygger på samma grundimage |
| **Hög tillgänglighet** | Kräver manuell uppsättning bakom en lastbalanserare | Integreras automatiskt med Azure Load Balancer / App Gateway |

---

## Cleanup
Raderade alla skapade resursgrupper, vilket tar bort de virtuella maskinerna, VMSS-resurserna, tillhörande OS- och datadiskar, nätverkskort samt publika IP-adresser:

```powershell
Get-AzResourceGroup | 
    Where-Object { $_.ResourceGroupName -like 'az104-rg8-*' } | 
    ForEach-Object { Remove-AzResourceGroup -Name $_.ResourceGroupName -Force }
```

---

## Reflektion och slutsatser

* **Stopped vs. Deallocated:** Det är viktigt att skilja på att stänga av operativsystemet inifrån maskinen (*Stopped*) och att stoppa den via Azure Portal/CLI (*Deallocated*). Först när statusen är `Stopped (deallocated)` frigörs beräkningshårdvaran i Azures datacenter och debiteringen för beräkning upphör.
* **Vertikal vs. Horisontell skalning:** Att byta maskinstorlek (vertikal skalning) kräver omstart och medför nertid. VMSS med horisontell skalning tillhandahåller däremot noll nertid genom att lägga till nya instanser parallellt vid hög belastning.
* **Regional kapacitetsplanering:** Tillgängligheten för specifika VM-serier (SKU:er) kan variera mellan regioner och zoner. I produktionsmiljöer bör tillgängliga kvoter granskas med PowerShell i förväg så att automationsskript inte fallerar på grund av `SkuNotAvailable`.