# Lab 09B – Implementera Azure Container Instances (ACI) och händelsestyrd serverless-automatisering

Målet med labben var att utvärdera Azure Container Instances (ACI) och Docker som ett serverlöst alternativ till traditionella virtuella maskiner. Labben utvecklades till att bygga ett komplett händelsestyrt arbetsflöde: när en fil laddas upp till en Blob Storage-container triggas en Azure Function (PowerShell), som via en hanterad identitet (Managed Identity) autentiserar mot ARM API och automatiskt startar en ACI-container för databearbetning.

---

## Genomförande

### Task 1: Driftsätta och testa en Azure Container Instance (ACI)
1. Skapade en ny containerinstans under **Container Instances** i Azure-portalen.
2. Använde en publik Linux-standardimage från Microsoft och konfigurerade ett DNS-namnprefix (FQDN).
3. Testade anslutningen mot containern i webbläsaren via HTTP och dess FQDN.
4. Verifierade anropen under **Settings** > **Containers** > **Logs**, där webbserverns inkommande förfrågningar loggades i realtid.

### Task 2: Händelsestyrd Function App och Blob Trigger
Skapade en serverlös dirigent för att automatiskt starta containern:
1. Skapade ett Azure Storage Account med en blob-container döpt till `incoming`.
2. Skapade en **Azure Function App** på en Consumption-plan (serverless) med PowerShell-runtime.
3. Konfigurerade en **Blob Trigger** med sökvägen `incoming/{name}`, där `{name}` fångar filnamnet vid uppladdning.

```text
Arkitekturflöde: Händelsestyrd ACI-start
Fil laddas upp
      │
      ▼
Storage Account (incoming/{name})
      │
      ▼ Triggar händelse
Azure Function App (PowerShell)
      │
      ▼ Autentiserar via Managed Identity
Azure Resource Manager (ARM API)
      │
      ▼ Start-AzContainerGroup
Azure Container Instance (Startar ──► Bearbetar ──► Termineras)
```

---

## Centrala tekniska utmaningar och felsökning

### 1. Polling vs. Event Grid Triggers
* **Traditionell Blob Trigger (Polling):** Function-motorn frågar periodvis lagringskontot om nya filer tillkommit. Detta orsakar fördröjning och onödiga API-anrop.
* **Event Grid-baserad Trigger (Push):** Lagringskontot skickar omedelbart en händelse via Event Grid när filen skapas. 
> **Lärdom:** Om `Microsoft.EventGrid` inte är registrerat som Resource Provider i prenumerationen fallerar Event Grid-triggern. Då används istället en klassisk Blob Storage Trigger med en definierad anslutningssträng (`<StorageAccount>_STORAGE`).

### 2. Management Plane vs. Data Plane (RBAC & Managed Identity)
En Azure Function behöver två skilda typer av behörigheter via sin **System-Assigned Managed Identity**:
1. **Data Plane:** För att läsa blobben som triggade funktionen krävs RBAC-rollen `Storage Blob Data Contributor` (eller `Storage Blob Data Reader`). En administrativ roll som `Contributor` eller `Owner` räcker inte på dataplanet.
2. **Management Plane / Control Plane:** För att köra `Start-AzContainerGroup` mot ARM API krävs administratörsbehörighet (`Contributor`) över resursgruppen eller direkt på ACI-resursen.

### 3. PowerShell-moduler i Azure Functions
Som standard laddas inte Az-modulerna automatiskt in i en PowerShell-baserad Function App. För att kunna köra container-kommandon behövde `requirements.psd1` uppdateras:

```powershell
# requirements.psd1 i Function App
@{
    'Az.Accounts'          = '3.*'
    'Az.ContainerInstance' = '4.*'
}
```

När filen sparades laddade Functions-runtimen ned modulerna i bakgrunden så att cmdlets som `Connect-AzAccount -Identity` och `Start-AzContainerGroup` blev tillgängliga.

### 4. Telemetri och loggfördröjning
* **Live Metrics / Log Stream:** Visar output direkt från konsolen i realtid (snabbast för felsökning).
* **Application Insights:** Lagrar spårningsdata och telemetri, men kan ha någon minuts fördröjning.
* **Invocations-bladet:** Bygger på aggregerad data från Application Insights och har längst fördröjning. Det kan därför se tomt ut en stund trots att funktionen redan har exekverats.

---

## PowerShell: Exekveringskod i Function App

Skriptet i `run.ps1` som körs när en ny blob registreras:

```powershell
param([byte[]] $InputBlob,$TriggerMetadata)

Write-Host "Blob Trigger aktiverad av fil: $($TriggerMetadata.Name)"

# 1. Autentisera mot Azure med Function Appens Managed Identity
Connect-AzAccount -Identity | Out-Null

# 2. Starta containerinstansen via dess kontrollplan
$rgName        = "az104-rg9b"
$containerName = "az104-aci-worker"

Write-Host "Startar ACI-containern: $containerName..."
Start-AzContainerGroup -ResourceGroupName $rgName -Name$containerName

Write-Host "Kommando skickat till ARM API för $containerName."
```

---

## Jämförelse: Beräkningsmodeller i Azure

| Tjänst | Typiskt körmönster | Infrastrukturansvar | Bäst lämpad för |
|---|---|---|---|
| **Virtual Machine (VM)** | Konstant drift (24/7) | Högt (OS-patchning, nätverk, diskar) | Legacy-system, full OS-kontroll |
| **Azure Container Instances (ACI)** | Kortlivad / On-demand | Minimalt (Serverlös container, ingen nodhantering) | Batchkörningar, filbehandling, CI/CD-agenter |
| **Azure Kubernetes Service (AKS)** | Kontinuerlig drift / Mikrotjänster | Medel (Hanterat kontrollplan, skalbara nodpooler) | Komplexa kluster, containerorkestrering |
| **Azure Functions** | Strikt händelsestyrd | Obefintligt (Ren serverlös kodexekvering) | API-kopplingar, lätta integrationer, händelsehantering |

---

## Cleanup
Raderade resursgruppen för att stoppa ACI-instansen, ta bort Function Appen, lagringskontot och all Application Insights-telemetri:

```powershell
Remove-AzResourceGroup -Name "az104-rg9b" -Force
```

---

## Reflektion och slutsatser

* **ACI för kortlivade arbetsbördor:** ACI är inte tänkt att ersätta virtuella servrar för webbhosting med jämn trafik över tid, utan excellerar vid batchjobb och burst-kapacitet. Containern startar på några sekunder, bearbetar filen och termineras utan att generera onödiga tomgångskostnader.
* **Allt i Azure är ett API-anrop:** När Azure-portalen används skickas HTTPS REST-anrop mot ARM API under huven. Samma princip gäller när en serverlös funktion körs; med rätt Managed Identity och RBAC-roller kan en Function App agera som en självständig systemoperatör över molninfrastrukturen.
* **Strikt rollseparation:** Åtskillnaden mellan *Management Plane* (skapa/starta resurser) och *Data Plane* (läsa innehåll i en blob eller databas) är central för behörighetsstyrning i Azure. En Managed Identity behöver explicita tilldelningar på båda planen för att driva händelsestyrda processer.