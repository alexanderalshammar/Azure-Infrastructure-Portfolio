# Lab 05 – Implementera nätverkskonnektivitet mellan platser (Intersite Connectivity)

Målet med labben var att etablera och testa kommunikation mellan virtuella nätverk (VNets) med hjälp av VNet Peering, verifiera anslutningar via Network Watcher och PowerShell samt styra nätverkstrafik genom användardefinierade rutter (User Defined Routes – UDR) mot en virtuell nätverksapparat (Network Virtual Appliance – NVA).

---

## Genomförande

### Task 1 & 2: Driftsätta virtuella maskiner och nätverk i olika regioner
1. Skapade resursgrupper, VNets och virtuella maskiner i två skilda regioner:
   * **CoreServicesVM:** Placerad i `polandcentral` med tillhörande VNet (`10.0.0.0/16`) och subnät.
   * **ManufacturingVM:** Placerad i `austriaeast` med tillhörande VNet (`10.1.0.0/16`) och subnät.
2. Valde VM-storleken `Standard_D2s_v3`:
   * **D:** Allmän beräkningsserie (*General purpose*).
   * **2:** Antal virtuella vCPU:er.
   * **s:** Stöd för Premium SSD (*Managed Disks*).
   * **v3:** Hårdvarugeneration.
> **Diskstruktur i Azure VM:**
> * **OS Disk (C:):** Beständig hanterad disk (*Managed Disk*) för operativsystem och applikationer.
> * **Temporary Disk (D:):** Temporärt skrapminne som ligger direkt på den fysiska Azure-värden. Data raderas vid omallokering eller underhåll.
> * **Data Disk (E:, F: etc.):** Valfria beständiga diskar för databaser och applikationsdata.

### Task 3: Testa konnektivitet före Peering (Network Watcher)
1. Öppnade **Network Watcher** och använde funktionen **Connection troubleshoot**.
2. Angav `CoreServicesVM` som källa och `ManufacturingVM` som mål.
3. Testet misslyckades som väntat, eftersom virtuella nätverk i Azure är helt isolerade från varandra som standard.

### Task 4: Konfigurera VNet Peering
1. Navigerade till `CoreServicesVnet` > **Peerings** > **Add**.
2. Etablerade peering mot målnätverket `ManufacturingVnet`.
3. Aktiverade trafiktillåtelser (bland annat *Allow forwarded traffic*) i båda riktningarna för att säkerställa tvåvägskommunikation.
4. Verifierade att peering-statusen visade **Connected** i portalen.

### Task 5: Verifiera anslutning via Run Command och PowerShell
1. På `CoreServicesVM`:
   * Gick till **Operations** > **Run command** > **RunPowerShellScript**.
   * Aktiverade brandväggsregeln för RDP:
     ```powershell
     Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
     ```
2. På `ManufacturingVM`:
   * Körde motsvarande skript via **Run command** för att testa anslutningen mot kärnmaskinens privata IP-adress (`10.0.0.4`):
     ```powershell
     Test-NetConnection -ComputerName 10.0.0.4 -Port 3389
     ```
3. Testet returnerade `TcpTestSucceeded : True`, vilket bekräftar att VNet Peering dirigerar trafik över Azures interna backbone.

### Task 6: Trafikstyrning via User Defined Routes (UDR)
1. Skapade ett nytt subnät (`perimeter`, `10.0.1.0/24`) i `CoreServicesVnet` avsett för en framtida NVA/brandvägg i en DMZ-zon.
2. Skapade en ny **Route Table** i samma region (`polandcentral`) och lade till en rutt:
   * **Address prefix destination:** Målnätverket.
   * **Next hop type:** Virtual Appliance.
   * **Next hop IP address:** Den tänkta NVA:ns IP-adress.
3. Associerade routningstabellen med det relevanta subnätet.
> **Lärdom om UDR:** En Route Table kan enbart associeras med virtuella nätverk och subnät som ligger i **samma region** som routningstabellen själv.

---

## PowerShell-automatisering

### Loopa igenom och radera flera resursgrupper

```powershell
# Alternativ A: Radera från en explicit lista
$RGs = @("az104-rg5-polandcentral", "az104-rg5-austriaeast")
foreach ($RG in $RGs) {
    Remove-AzResourceGroup -Name $RG -Force
}

# Alternativ B: Hitta och radera via Regular Expressions (Regex)
# '^az104-rg5-' matchar alla resursgrupper som börjar med prefixet
Get-AzResourceGroup |
    Where-Object ResourceGroupName -match '^az104-rg5-' |
    Remove-AzResourceGroup -Force
```

### Identifiera tillåtna regioner via Azure Policy och skapa resursgrupper dynamiskt

```powershell
# 1. Hämta tillåtna regioner från tilldelad policy
$assignment = Get-AzPolicyAssignment -Name "sys.regionrestriction"
$allowedLocations = $assignment.Parameter.listOfAllowedLocations.value

# 2. Skapa en resursgrupp per tillåten region
$baseName = "az104-rg5"
foreach ($location in $allowedLocations) {
    New-AzResourceGroup `
        -Name "$baseName-$location" `
        -Location $location
}
```

---

## Översikt: VNet Peering och Routning

| Funktion | Beskrivning | Viktig egenskap |
|---|---|---|
| **VNet Peering** | Kopplar ihop två VNets över Azures backbone med låg latens | Icke-transitivt (A till B och B till C innebär inte att A når C automatiskt) |
| **System Routes** | Standardrutter som Azure genererar automatiskt | Hanterar lokal VNet-trafik, peering och internet som standard |
| **User Defined Route (UDR)** | Anpassade rutter som åsidosätter Azures systemrutter | Krävs för att tvinga trafik via en NVA eller brandvägg |

---

## Cleanup
Raderade resursgrupperna, vilket automatiskt rensar virtuella maskiner, tillhörande nätverkskort, lagringsdiskar, VNets, peering-kopplingar och routningstabeller:

```powershell
Get-AzResourceGroup |
    Where-Object ResourceGroupName -match '^az104-rg5' |
    Remove-AzResourceGroup -Force
```

---

## Reflektion och slutsatser

* **Regionala matchningar:** Resursgruppens placering begränsar inte alltid var resurser kan ligga, men nätverkskomponenter som Route Tables och subnät måste strikt dela samma Azure-region för att kunna associeras.
* **VM Bootstrapping:** För framtida labbar och produktionsmiljöer kan konfiguration av operativsystemet automatiseras redan vid driftsättning med hjälp av `custom_data` (cloud-init/PowerShell-skript) eller efteråt via verktyg som Ansible.
* **Transitivitet i Peering:** Standardpeering är inte transitiv. Om trafik mellan nätverk ska passera en central knutpunkt (Hub-Spoke-topologi) krävs UDR och en NVA/Azure Firewall som agerar router i hubben.