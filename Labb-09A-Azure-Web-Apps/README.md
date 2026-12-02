# Lab 09A – Implementera Azure Web Apps (App Service, Deployment Slots & Autoskalning)

Målet med labben var att migrera en webbapplikation till Azure App Service (PaaS), implementera och testa distributionsplatser (*Deployment Slots/Staging Slots*), driftsätta applikationskod kontinuerligt via GitHub Actions samt konfigurera och verifiera regelbaserad autoskalning med belastningstester.

---

## Genomförande

### Task 1: Skapa och konfigurera en Azure Web App
1. Navigerade till **App Services** i portalen och initierade skapandet av en ny webbapplikation.
2. Konfigurerade runtime-stacken (PHP på Windows, motsvarande en on-prem-miljö).
3. **App Service Plan & SKU:** 
   * Granskade SKU-nivåerna (Free/Shared, Basic, Standard, Premium). 
   * För att kunna nyttja funktioner som Deployment Slots och autoskalning krävs minst **Standard** (eller Premium). Valde en tillgänglig Premium V1/V2-instans baserat på prenumerationens regionala kvot.

### Task 2: Skapa och konfigurera Deployment Slots
Deployment slots gör det möjligt att driftsätta och verifiera ny kod i en isolerad miljö innan den exponeras för slutanvändare:
1. Gick till appens blad under **Deployment** > **Deployment slots** > **Add Slot**.
2. Skapade en ny slot med namnet `staging`.
3. Noterade att staging-sloten får en unik URL (t.ex. `spartuspantus-staging.azurewebsites.net`), vilket möjliggör dedikerad testning och förvärmning (*pre-warming*) av applikationen före produktionssättning.

### Task 3: Konfigurera kontinuerlig driftsättning (CI/CD)
Kopplade källkodshanteringen till GitHub Actions:
1. Skapade en fork av labb-repot på GitHub.
2. Konfigurerade **Deployment Center** i Azure-portalen mot GitHub-repot.
3. **Autentisering:** 
   * Moderna pipelines använder primärt federerad autentisering (OpenID Connect / OIDC) mot en Managed Identity för att eliminera lagring av statiska lösenord eller Service Principal Secrets.
   * I den begränsade labbmiljön föll autentiseringen först på OIDC-rättigheter, vilket löstes genom att byta distributionsmetod till **Basic Auth / Publish Profile** (inbyggda distributionsuppgifter).
4. Verifierade att GitHub Actions-arbetsflödet triggades automatiskt och driftsatte koden till staging-sloten.

```text
Autentiseringsflöde vid modern CI/CD:
GitHub Actions Workflow
       │
       ▼ Skickar OIDC-token
Microsoft Entra ID (Verifierar federation utan hemligheter)
       │
       ▼ Antar Managed Identity
Azure App Service (Driftsätter ny kodversion)
```

### Task 4: Genomföra Slot Swap
1. Granskade staging-webbplatsen för att säkerställa att den nya koden fungerade.
2. Navigerade till **Deployment slots** och klickade på **Swap**.
3. Satte *Source* till `staging` och *Target* till `production`.
4. När swappen var klar bytte de båda miljöerna virtuella IP-adresser och nätverksrutning utan driftavbrott (*zero-downtime deployment*).
5. Verifierade att produktions-URL:en nu visade den nya versionen.

### Task 5: Konfigurera och testa autoskalning (Autoscale)
1. Gick till **Scale out (App Service Plan)** och valde regelbaserad autoskalning.
2. Definierade skalningsregler:
   * **Mätvärde:** Genomsnittlig CPU-belastning eller elastiska instansgränser.
   * **Instansgränser:** Satte minimum, maximum och defaultvärden för att reglera kostnad och kapacitet.
3. Uppdaterade elastiska instanser via Azure CLI efter att inställningarna sparats:
   ```bash
   az webapp update \
     --resource-group az104-rg9 \
     --name <web-app-name> \
     --slot staging \
     --minimum-elastic-instance-count 1
   ```
4. Körde ett belastningstest (*Load Test*) direkt via diagnos- och prestandaverktygen för att generera syntetisk trafik och verifierade i prestandagraferna att instanserna skalade upp som förväntat.

---

## Jämförelse: App Service Tier & Slot-egenskaper

| Egenskap / Inställning | Ingår i Slot Swap? | Förklaring |
|---|---|---|
| **Källkod & Binärer** | Ja (Swappas) | Applikationsinnehållet flyttas direkt över till produktion |
| **Allmänna inställningar (Framework/Platform)** | Ja (Swappas) | Versioner av runtime, 32/64-bit etc. följer med |
| **Publishing Endpoints & URL:er** | Nej (Fast per slot) | Varje slot behåller sin egen fasta DNS/URL |
| **Slot-specifika appinställningar (Slot Settings)** | Nej (Fast per slot) | Inställningar som markeras som "Deployment slot setting" (t.ex. staging-databassträngar) flyttas inte |

---

## Sammanhang: Serverless, Funktioner och Containers (Arkitekturinsikt)

I moderna molnlösningar kompletteras App Services ofta av händelsestyrda funktioner och temporära containers:

```text
Händelsekedja: Event-Driven Processing
Blob Storage (incoming/invoice.pdf uppladdad)
       │
       ▼ Triggar
Azure Function (Blob Trigger / Serverless Event Handler)
       │
       ▼ Startar beräkning via Managed Identity
Azure Container Instances - ACI (Kortlivad container: kör OCR & parsing)
       │
       ▼ Sparar resultat
Blob Storage (processed/invoice.json) ──► Containern termineras
```

* **Data vs. Compute:** Lagringen (`Blob Storage`) hanterar beständig data, medan beräkningen (`ACI` eller `Function App`) är kortlivad (*ephemeral*) och enbart existerar under tiden uppgiften utförs.
* **Separation of Concerns:** Azure Functions agerar dirigenter för att hantera händelser och orkestrera resurser, medan tunga arbetsbördor delegeras till containers eller bakgrundsjobb.

---

## Cleanup
Raderade resursgruppen för att stoppa App Service-planen och ta bort samtliga webbappar, slots och lagringsresurser:

```powershell
Remove-AzResourceGroup -Name "az104-rg9" -Force
```

---

## Reflektion och slutsatser

* **Zero-Downtime Releases:** Genom att använda Deployment Slots elimineras driftstopp helt vid uppdateringar. Koden kan förvärmas (*warm up*) och verifieras mot en staging-URL; vid fel kan en ny swap genomföras omedelbart för att rulla tillbaka.
* **Autentisering i CI/CD:** OIDC är den rekommenderade standarden för GitHub Actions mot Azure eftersom det eliminerar behovet av att spara statiska lösenord eller hemligheter i repot. I miljöer där rättigheter saknas för federerade identiteter förblir distributionsprofiler/Basic Auth ett fungerande reservalternativ.
* **PaaS-effektivitet:** Genom att flytta webbhotell från virtuella servrar till en hanterad App Service minimeras underhåll av operativsystem och hårdvara, samtidigt som autoskalning och lastbalansering hanteras out-of-the-box.