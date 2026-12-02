# Lab 11 – Implementera övervakning (Azure Monitor, Log Analytics & Alerts)

Målet med labben var att implementera en heltäckande övervakningslösning i Azure. Fokus låg på loggbaserad övervakning av en virtuell maskin med Azure Monitor Agent (AMA) och Data Collection Rules (DCR), att verifiera insamlad telemetri i en Log Analytics Workspace med Kusto Query Language (KQL), samt att sätta upp en händelsestyrd avisering via Activity Log, Action Groups och Alert Processing Rules för att hantera planerade underhållsfönster.

---

## Genomförande

### Task 1: Driftsätta övervakningsinfrastruktur via ARM-mall
1. Navigerade till **Deploy a custom template** i Azure-portalen och laddade upp labbens mallfil (`az104-11-vm-template.json`).
2. Konfigurerade parametrarna:
   * **Resource Group:** `az104-rg11`
   * **Region:** `polandcentral` (valde denna framför default för att matcha prenumerationens tillåtna regioner och tillgängliga kvoter).
   * **VM-storlek:** Valde `Standard_D2s_v5` (med fallback till `Standard_D2s_v6` eller `Standard_D2s_v7` vid regional kapacitetsbrist/SKU-kvoter).
3. Efter distributionen verifierades resurserna i resursgruppen:
   * Virtuell maskin (`az104-vm0`).
   * Log Analytics Workspace (`az104-law11-...`).
   * Data Collection Rule (`az104-dcr11`).
   * Tillhörande VNet, NIC, Public IP och NSG.
4. Kontrollerade på den virtuella maskinen under **Extensions + applications** att tillägget **AzureMonitorWindowsAgent** hade statusen `Provisioning succeeded`.
5. Öppnade `az104-dcr11` och verifierade under **Configuration** > **Resources** att maskinen var korrekt associerad med regeln för datainsamling.

### Task 2: Verifiera telemetri med Azure Monitor Logs och KQL
Innan maskinen togs bort behövde datainflödet säkerställas i Log Analytics Workspacen:
1. Navigerade till Log Analytics Workspacen > **Logs** och växlade till KQL-läge.
2. **Kontroll av hjärtslag (Heartbeat):**  
   Körde följande KQL-fråga för att verifiera att agenten aktivt rapporterar livstecken:
   ```kusto
   Heartbeat
   | where TimeGenerated > ago(30m)
   | where Computer =~ "az104-vm0"
   | summarize HeartbeatCount = count(), LastHeartbeat = max(TimeGenerated) by Computer, Category
   ```
3. **Kontroll av gästprestanda (InsightsMetrics):**  
   Körde en analys av CPU-användningen aggregerad per fem minuter:
   ```kusto
   InsightsMetrics
   | where TimeGenerated > ago(30m)
   | where Computer =~ "az104-vm0"
   | where Name == "UtilizationPercentage"
   | summarize AverageUtilization = avg(Val) by bin(TimeGenerated, 5m), Computer
   | render timechart
   ```
4. Båda frågorna gav träffar och genererade prestandagrafer, vilket bekräftade att logg-ingestion fungerade som förväntat.

### Task 3: Skapa en Action Group
Skapade en central mottagargrupp för notifieringar vid larm:
1. Gick till **Monitor** > **Alerts** > **Action groups** > **Create**.
2. **Basics:**
   * **Action group name:** `Alert the operations team`
   * **Display name:** `AlertOpsTeam`
   * **Region:** `Global`
3. **Notifications:**
   * **Typ:** `Email/SMS message/Push/Voice`
   * **Konfiguration:** Valde Email och angav min e-postadress.
4. Slutförde skapandet och verifierade att bekräftelsemailet om medlemskap i gruppen anlände.

### Task 4: Skapa ett larm baserat på Activity Log (VM Deletion)
Eftersom radering av en virtuell maskin är en administrativ kontrollplansoperation (inte ett prestandamått) konfigurerades ett larm mot aktivitetsloggen:
1. Gick till **Monitor** > **Alerts** > **Create** > **Alert rule**.
2. **Scope:** Hela Azure-prenumerationen.
3. **Condition:**
   * **Signal:** Activity Log
   * **Operation name:** `Delete Virtual Machine (Virtual Machines)` (`Microsoft.Compute/virtualMachines/delete`).
   * **Event level / Status:** Alla valda som standard.
4. **Actions:** Associerade den tidigare skapade gruppen `Alert the operations team`.
5. **Details:** Döljde larmet under namnet `VM was deleted` och aktiverade regeln direkt.

### Task 5: Konfigurera en Alert Processing Rule (Maintenance Window)
För att förhindra larmtrötthet och onödiga notifieringar vid planerade servicefönster konfigurerades en dämpningsregel:
1. Gick till **Monitor** > **Alerts** > **Alert processing rules** > **Create**.
2. **Scope:** Prenumerationen.
3. **Rule settings:** Valde **Suppress notifications**.
4. **Scheduling:**
   * Schemalades till ett specifikt tidsfönster (t.ex. kl. 22:00 till 07:00 lokal tid).
   * Tidsfönstret sattes utanför labbtillfället så att testlarmet inte skulle undertryckas under labbens gång.
5. Sparade regeln under namnet `Planned Maintenance`.

### Task 6: Trigga och verifiera larmet
1. Navigerade till **Virtual machines** och raderade `az104-vm0`.
2. Bekräftade borttagningen genom att skriva `delete` och inväntade att Azure slutförde kommandot.
3. Efter några minuter togs ett e-postmeddelande emot med notifiering om att larmet `VM was deleted` hade löst ut.
4. Gick till **Monitor** > **Alerts** och granskade larmloggen, historiken samt anropsdetaljerna.
5. Körde om KQL-frågorna i Log Analytics: datan som samlats in före raderingen fanns fortfarande kvar i valvet enligt kvarhållningspolicyn.

---

## Loggarkitektur i Azure Monitor

Flödet från gästoperativsystem till avisering:

```text
az104-vm0 (Gäst-OS i polandcentral)
    │
    ▼ Azure Monitor Agent (AMA)
Data Collection Rule (DCR: az104-dcr11)
    │
    ▼ Dirigerar data till
Log Analytics Workspace (az104-law11-...)
    │
    ▼ Frågas via
KQL (Kusto Query Language)

Administrativ händelse: Radera VM
    │
    ▼ Azure Control Plane (ARM API)
Azure Activity Log (Microsoft.Compute/virtualMachines/delete)
    │
    ▼ Alert Rule (VM was deleted)
Alert Processing Rule (Kontrollerar underhållsfönster / Suppress)
    │
    ▼ Om ej undertryckt
Action Group (Alert the operations team ──► E-post / SMS)
```

---

## Fallback och CLI / PowerShell-kommandon

Om signalväljaren i portalen felar vid val av Activity Log-signaler kan motsvarande larm sättas upp direkt via Azure CLI i Cloud Shell:

```bash
# Hämta prenumerations- och Action Group-ID
subscriptionId=$(az account show --query id --output tsv)
actionGroupId=$(az monitor action-group show \
  --resource-group az104-rg11 \
  --name "Alert the operations team" \
  --query id \
  --output tsv)

# Skapa Activity Log Alert via CLI
az monitor activity-log alert create \
  --name "VM was deleted" \
  --resource-group az104-rg11 \
  --scope "/subscriptions/$subscriptionId" \
  --condition "category=Administrative and operationName=Microsoft.Compute/virtualMachines/delete" \
  --action-group "$actionGroupId" \
  --description "A VM in the subscription was deleted"
```

### PowerShell: Kontroll och rensning

```powershell
# Kontrollera status på tilldelad DCR
Get-AzDataCollectionRule -ResourceGroupName "az104-rg11" -Name "az104-dcr11"

# Ta bort hela labbens resursgrupp
Remove-AzResourceGroup -Name "az104-rg11" -Force
```

---

## Jämförelse: Övervakningssignaler i Azure

| Signal / Källa | Typ | Exempel | Lämpligt verktyg |
|---|---|---|---|
| **Plattformsmått (Metrics)** | Numeriska realtidsdata för prestanda | VM CPU, Network In/Out | Metric Alerts, Metrics Explorer |
| **Gästloggar (Guest Logs)** | Detaljerade händelse- och prestandaloggar från OS | Heartbeat, eventloggar, IIS-loggar | Azure Monitor Agent (AMA) + Log Analytics |
| **Aktivitetslogg (Activity Log)** | Revisionslogg för kontrollplanet (*Vem gjorde vad och när?*) | Start, Stop, Delete VM, ändring av RBAC | Activity Log Alerts |
| **Resursloggar (Resource Logs)** | Diagnostikloggar från själva Azure-resursen | Key Vault-åtkomst, NSG Flow Logs | Diagnostic Settings ──► LAW / Storage |

---

## Cleanup
Raderade hela resursgruppen `az104-rg11`, vilket automatiskt avvecklade Log Analytics Workspacen, lagringskonton, Data Collection Rules, Action Groups och eventuellt kvarvarande nätverksresurser:

```powershell
Remove-AzResourceGroup -Name "az104-rg11" -Force
```

---

## Reflektion och slutsatser

* **Mått vs. Administrativa händelser:** Det är lätt att tro att borttagning av en maskin hanteras som ett prestandamått (metric), men det är en kontrollplansåtgärd. Den loggas uteslutande i Activity Log under namnet `Microsoft.Compute/virtualMachines/delete`.
* **AMA och DCR ersätter äldre agenter:** Den moderna Azure Monitor Agent (AMA) bygger helt på Data Collection Rules (DCR). Detta gör att man centralt kan bestämma exakt vilka händelser och mätvärden som ska samlas in och skickas till vilken workspace, utan att behöva konfigurera maskinerna individuellt.
* **Separera larm och filtrering:** Genom att frikoppla varningsregeln (*Alert Rule*) från dess hanteringsregler (*Alert Processing Rules*) kan notifieringar dämpas under planerade servicefönster utan att själva grundlarmet behöver stängas av eller redigeras.