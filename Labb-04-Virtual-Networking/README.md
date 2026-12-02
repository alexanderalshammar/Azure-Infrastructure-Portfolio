# Lab 04 – Implementera virtuella nätverk (Virtual Networking)

Målet med labben var att lära sig grunderna i virtuella nätverk (VNet) och subnät i Azure, hur nätverk skyddas med Network Security Groups (NSG) och Application Security Groups (ASG), samt hur Azure DNS konfigureras med både publika och privata DNS-zoner.

En central tumregel vid nätverksdesign i molnet:
> **Designordning:** Adressutrymme (Address Space) först → Subnät → Säkerhet (NSG/ASG) → Konnektivitet (Peering/Routing/DNS).

---

## Genomförande

### Task 1: Skapa VNet och subnät
1. Skapade resursgruppen `az104-rg4` i regionen `italynorth` via PowerShell.
2. Skapade ett VNet med adressutrymmet `10.20.0.0/16`.
3. Tog bort standard-subnätet och skapade istället två nya `/24`-subnät:
   * **CoreServicesVnet:** `10.20.10.0/24`
   * **DatabaseSubnet:** `10.20.20.0/24`
4. Verifierade adressutrymmet under **Settings** > **Subnets** och exporterade resursen som en ARM-mall under **Automation** > **Export template**.

### Task 2: Redigera och driftsätta VNet via ARM-mall
Målet var att skapa ytterligare ett virtuellt nätverk baserat på den exporterade mallen:
1. Öppnade mallen i VS Code och bytte globalt ut parametervärden (med `Ctrl + H` för att ersätta samtliga förekomster utan att missa beroenden):
   * Adressutrymmet ändrades från `10.20.0.0/16` till `10.30.0.0/16`.
   * Subnäten uppdaterades till `SensorSubnet1` (`10.30.20.0/24`) och `SensorSubnet2` (`10.30.21.0/24`).
2. Genomförde en **Custom deployment** i portalen. Efter en första felläsning rensades resursen med PowerShell, mallen korrigerades och återdriftsattes felfritt.

### Task 3: Skydda trafiken med ASG och NSG
Kopplade ihop applikationssäkerhetsgrupper (ASG) med nätverkssäkerhetsgrupper (NSG):
1. **ASG:** Skapade en ASG avsedd för att logiskt gruppera virtuella maskiner utifrån arbetsbörda (t.ex. webbservrar) istället för att behöva hantera enskilda IP-adresser.
2. **NSG:** Skapade en NSG och associerade den med subnätet i mitt första VNet.
3. **Regelverk:**
   * **Inbound:** Skapade en inkommande regel som tillåter trafik från den skapade ASG:n.
   * **Outbound:** Skapade en utgående regel med prioritet inom det tillåtna intervallet (`100–4096`) för att blockera internetåtkomst (`Destination: Internet`, `Action: Deny`). Detta åsidosatte standardregeln `65001 AllowInternetOutBound` som har lägre prioritet.

### Task 4: Konfigurera Public och Private DNS Zones
1. **Public DNS Zone:**
   * Skapade en publik DNS-zon (`hydroscand.se`).
   * Lade till ett Record Set av typen **A** som pekar mot webbserverns publika IP-adress.
   * Testade uppslagningen lokalt via `nslookup` mot en av de tilldelade Azure DNS-namnservrarna och fick korrekt IP-svar.
   > **Viktigt:** Att skapa en publik DNS-zon i en Azure-prenumeration innebär enbart att ett zon-objekt skapas. Det validerar inte ägandeskap och leder inte automatiskt internettrafik dit förrän domänens registrar delegerats till Azures namnservrar.
2. **Private DNS Zone:**
   * Skapade en privat DNS-zon för intern namnmatchning mellan resurser.
   * Skapade en **Virtual Network Link** till mitt VNet.
   * Lade till A-records för intern namnmatchning för virtuella maskiner i nätverket.

---

## PowerShell-kommandon

```powershell
# 1. Skapa resursgrupp
New-AzResourceGroup -Name "az104-rg4" -Location "italynorth"

# 2. Ta bort ett specifikt virtuellt nätverk
Remove-AzVirtualNetwork -Name "ManufacturingVnet" -ResourceGroupName "az104-rg4" -Force

# 3. Verifiera skapade nätverk och subnät
Get-AzVirtualNetwork -ResourceGroupName "az104-rg4" | Select-Object Name, Location, AddressSpace

# 4. Rensa hela resursgruppen
Remove-AzResourceGroup -Name "az104-rg4" -Force
```

---

## ARM-mallsstruktur: Subnät i VNet

När ett nätverk exporteras till ARM/JSON visas subnät ofta på två sätt samtidigt, vilket beskriver samma resurs på olika nivåer:

```text
Metod A: Nästlat i VNet-objektet
ManufacturingVnet
 └─ SensorSubnet2

Metod B: Som en separat underresurs (Child Resource)
ManufacturingVnet/SensorSubnet2 (med dependsOn -> ManufacturingVnet)
```

Ett utdrag ur mallen som visar strukturen:

```json
{
  "resources": [
    {
      "type": "Microsoft.Network/virtualNetworks",
      "apiVersion": "2025-07-01",
      "name": "[parameters('virtualNetworks_ManufacturingVnet_name')]",
      "location": "italynorth",
      "properties": {
        "addressSpace": {
          "addressPrefixes": [
            "10.30.0.0/16"
          ]
        },
        "subnets": [
          {
            "name": "SensorSubnet1",
            "properties": {
              "addressPrefixes": [
                "10.30.20.0/24"
              ]
            }
          },
          {
            "name": "SensorSubnet2",
            "properties": {
              "addressPrefixes": [
                "10.30.21.0/24"
              ]
            }
          }
        ]
      }
    },
    {
      "type": "Microsoft.Network/virtualNetworks/subnets",
      "apiVersion": "2025-07-01",
      "name": "[concat(parameters('virtualNetworks_ManufacturingVnet_name'), '/SensorSubnet2')]",
      "dependsOn": [
        "[resourceId('Microsoft.Network/virtualNetworks', parameters('virtualNetworks_ManufacturingVnet_name'))]"
      ],
      "properties": {
        "addressPrefixes": [
          "10.30.21.0/24"
        ]
      }
    }
  ]
}
```

---

## Jämförelse: Säkerhet och DNS-komponenter

| Komponent | Syfte | Viktig egenskap |
|---|---|---|
| **NSG** (Network Security Group) | Filtrerar trafik (Inbound/Outbound) via IP, port och protokoll | Egna regler körs på prioritet `100–4096` (lägst siffra vinner) |
| **ASG** (Application Security Group) | Logisk märkning av VM-nätverkskort (NIC) | Möjliggör regler som *"Allow Web-ASG to DB-ASG on port 1433"* utan IP-hårdkodning |
| **Public DNS Zone** | Hanterar DNS-records externt | Kräver att domänens namnservrar (NS) delegeras hos registraren |
| **Private DNS Zone** | Säkerställer intern namnmatchning inom/mellan VNets | Kräver en **Virtual Network Link** för att vara aktiv i ett VNet |

---

## Cleanup
Raderade resursgruppen vilket tar bort samtliga ingående VNets, NSG:er, ASG:er och DNS-zoner för att hålla labbmiljön ren:

```powershell
Remove-AzResourceGroup -Name "az104-rg4" -Force
```

---

## Reflektion och slutsatser

* **Undvik överlappande adressrymder:** Vid planering av virtuella nätverk är det kritiskt att inte överlappa IP-block om nätverken i framtiden ska kopplas samman via VNet Peering eller VPN.
* **Global sök och ersätt i ARM-mallar:** När nätverksresurser dupliceras manuellt i JSON måste alla referenser (både under `subnets`-arrayen och i underresurser med `concat()`) synkroniseras för att undvika valideringsfel vid distributionen.
* **ASG förenklar regelhanteringen:** Genom att koppla NSG-regler till en ASG slipper man uppdatera säkerhetsreglerna varje gång nya servrar läggs till eller byter IP-adress.