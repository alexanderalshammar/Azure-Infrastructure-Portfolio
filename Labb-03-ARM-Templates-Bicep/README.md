# Lab 03 – Hantera Azure-resurser med Azure Resource Manager (ARM) Templates och Bicep

Målet med labben var att automatisera distributioner genom Infrastructure as Code (IaC) med hjälp av ARM-mallar (JSON) och Bicep. Labben omfattade export av befintliga mallar, parameterisering, manuell distribution via Custom Deployment i portalen samt automatiserade körningar via PowerShell, Azure CLI (Bash) och Bicep.

---

## Genomförande

### Task 1: Skapa resurs och exportera ARM-mall
1. Skapade en ny resursgrupp (`az104-rg3`) via PowerShell i regionen `italynorth`.
2. Skapade en Managed Disk via portalen:
   * **Namn:** `az104-disk1`
   * **Typ:** Standard HDD
   * **Storlek:** 32 GiB
3. Gick in på den skapade disken > bladet **Automation** > **Export template**.
4. Laddade ner zip-filen innehållande både mallfilen (`template.json`) och parameterfilen (`parameters.json`).

### Task 2: Custom Deployment i Azure-portalen
1. Sökte upp **Deploy a custom template** i portalen.
2. Öppnade mallen i editorn och generaliserade parameternamn:
   * Bytte parameternamnet från det autogenererade `disks_az104_disk1_name` till ett renare `disk_name` (i både definition och resursreferens).
3. Uppdaterade parameterfilen så att den matchade det nya parameternamnet och satte värdet till `az104-disk2`.
4. Laddade upp båda filerna och genomförde distributionen.
> **Tips:** Alla distributionsdetaljer loggas under resursgruppens **Deployments**-flik. Det är god praxis att granska de första körningarna där innan mallar rullas ut i större skala.

### Task 3: Distribuera ARM-mall via PowerShell (Cloud Shell)
1. Öppnade Azure Cloud Shell i PowerShell-läge.
2. Säkerställde att rätt prenumerationskontext var vald med `Set-AzContext` (särskilt viktigt vid användning av kortlivade/ephemeral Cloud Shell-sessioner).
3. Laddade upp mall- och parameterfilerna till sessionen.
4. Körde distributionen med `New-AzResourceGroupDeployment` och verifierade den skapade disken med `Get-AzDisk`.

### Task 4: Distribuera ARM-mall via Azure CLI (Bash)
1. Bytte till Bash i Cloud Shell.
2. Verifierade aktiv prenumeration med `az account show` och satte rätt med `az account set`.
3. Verifierade filerna med `ls` och distribuerade mallen med `az deployment group create`.
4. Bekräftade att den nya disken skapades med `az disk list --output table`.

### Task 5: Distribuera infrastruktur med Bicep
1. Laddade ner labbens Bicep-mallfiler från GitHub och förde över dem till Cloud Shell.
2. Justerade parametrar för resursnamn, diskstorlek och prestandanivå (SKU).
3. Distribuerade Bicep-mallen direkt via Azure CLI (vilket internt kompileras till en ARM-mall automatiskt).
4. Verifierade resursen med `az disk list`.

---

## CLI- och PowerShell-kommandon

### PowerShell

```powershell
# 1. Skapa resursgrupp (Obs: kommandot heter New-AzResourceGroup, inte Create)
New-AzResourceGroup -Name "az104-rg3" -Location "italynorth"

# 2. Kontrollera och sätt aktiv prenumeration
Get-AzContext
Set-AzContext -Subscription "<SubscriptionID>"

# 3. Distribuera ARM-mall med tillhörande parameterfil
New-AzResourceGroupDeployment `
  -ResourceGroupName "az104-rg3" `
  -TemplateFile "template.manageddisk1.json" `
  -TemplateParameterFile "template.manageddisk1.parameters.json"

# 4. Verifiera att disken skapats
Get-AzDisk -ResourceGroupName "az104-rg3" | Format-Table Name, ResourceGroupName, Location, DiskSizeGb, ProvisioningState
```

### Azure CLI (Bash)

```bash
# 1. Hantera prenumerationskontext
az account show --output table
az account set --subscription "<SubscriptionID>"

# 2. Verifiera filer i Cloud Shell
ls -l

# 3. Distribuera ARM-mall
az deployment group create \
  --resource-group az104-rg3 \
  --template-file template.manageddisk1.json \
  --parameters template.manageddisk1.parameters.json

# 4. Verifiera distributionen
az disk list --resource-group az104-rg3 --output table
```

---

## Parameterflöde i ARM-mallar

När mallen exekveras skickas parametervärden från parameterfilen till mallens parametervariabel, och därefter vidare till själva resursdeklarationen:

```text
Parameter file (t.ex. disk_name = "az104-disk2")
    │
    ▼ ger värde till
Template parameter (deklareras i mallen, kan ha ett defaultValue)
    │
    ▼ tilldelas till
Resource block (resursens "name"-egenskap sätts)
```

Skillnad mellan variabel och faktiskt resursnamn:
* `disks_az104_disk1_name` / `disk_name` är själva variabelnamnet (nyckeln).
* `az104-disk1` / `az104-disk2` är det faktiska värdet som disken döps till i Azure.

---

## Två sätt att exportera ARM-mallar

Det finns två sätt att hämta ARM-mallar från Azure, och de fyller olika syften:

| Metod | Typ | Resultat |
|---|---|---|
| **Resursnivå**<br>(*Resurs > Automation > Export template*) | Snapshot | Exporterar resursens exakta nuvarande tillstånd. Många värden är hårdkodade (t.ex. fast plats och storlek). Bra för felsökning och dokumentation. |
| **Resursgruppsnivå**<br>(*Resource Group > Deployments > Export template*) | Blueprint | Exporterar den ursprungliga mallen som användes vid distributionen. Mycket högre grad av parameterisering och optimerad för återanvändning. |

---

## Cleanup
Raderade hela resursgruppen, vilket tar bort alla skapade diskar och sparar lagringskostnader:

```powershell
Remove-AzResourceGroup -Name "az104-rg3" -Force
```

---

## Reflektion och slutsatser

* **ARM (JSON) vs. Bicep:** JSON-mallar för ARM kan snabbt bli svårlästa och komplexa med djupa nästlade parenteser och escape-tecken. Bicep är ett modernt domänspecifikt språk (DSL) som erbjuder en betydligt renare syntax, bättre typsäkerhet och enklare modularisering utan att förlora funktionerna i ARM.
* **Molnskalbarhet:** Att gå från portalklickande till deklarativa mallar gör miljöer reproducerbara och minimerar mänskliga fel. Mallar kan dessutom versionshanteras i Git och integreras direkt i CI/CD-pipelines.