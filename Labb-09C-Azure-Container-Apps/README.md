# Lab 09C – Implementera Azure Container Apps (ACA)

Målet med labben var att utvärdera Azure Container Apps (ACA) som en serverlös containerplattform för webbapplikationer och mikrotjänster. Till skillnad från enskilda, kortlivade instanser (som ACI) erbjuder Container Apps full hantering av HTTP-trafik, dynamisk skalning ner till noll instanser samt versions- och revisionshantering på en underliggande, abstraherad Kubernetes-arkitektur.

---

## Genomförande

### Task 1: Skapa och konfigurera en Container App
1. Navigerade till **Container Apps** i Azure-portalen och initierade skapandet av en ny applikation.
2. Skapade en underliggande **Container Apps Environment**, vilket fungerar som den säkra gränsen (nätverk och loggning) kring en eller flera containerappar.
3. Valde en publik start-image (Microsofts standardiserade *Hello World*-container) på Linux-baserad miljö.

### Task 2: Exponera HTTP Ingress och verifiera applikationen
1. Konfigurerade **Ingress** för inkommande trafik:
   * **Ingress:** Enabled (öppen för extern trafik från internet).
   * **Target port:** Port `80`.
2. Azure Container Apps tilldelade automatiskt ett unikt, fullständigt domännamn (FQDN).
3. Öppnade webbadressen i webbläsaren och verifierade att startsidan svarade korrekt.

---

## Arkitektur och containeröversikt i Azure

Azure erbjuder flera olika beräkningsplattformar för containers beroende på arkitektur och livscykel:

```text
Container Image Workflow:
Utvecklare / CI-CD
        │
        ▼ Bygg image
Azure Container Registry (ACR) ── Lagring av privata container-avbildningar
        │
        ▼ Hämtar (Pull)
┌───────┴────────────────────────┐
▼                                ▼
Azure Container Instances (ACI)   Azure Container Apps (ACA)
- Kortlivade batchjobb           - Långkörande mikrotjänster / API:er
- Startar, kör, avslutar         - Autoskalning (KEDA) & Revisionshantering
```

### Jämförelse av containerplattformar

| Tjänst | Huvudsakligt användningsområde | Körmönster | Skalning |
|---|---|---|---|
| **ACR** (Container Registry) | Lagringsplats för OCI/Docker-images | Passiv datalagring | SKU: Basic, Standard, Premium |
| **ACI** (Container Instances) | Snabb start av isolerade containers | *Ephemeral* (Kortlivade körningar) | Manuell / fast instansstorlek |
| **ACA** (Container Apps) | Webbapplikationer och mikrotjänster | Långkörande processer | Automatisk (KEDA, kan skala till 0) |
| **AKS** (Kubernetes Service) | Fullskalig containerorkestrering | Kontinuerlig drift i kluster | Nodpooler, full kontroll över Kubernetes |

---

## Azure Container Registry (ACR) – SKU och funktioner

För att driftsätta egna appar lagras containeravbildningar i Azure Container Registry. Valet av SKU styrs ofta av enterprise-krav:

* **Basic:** Kostnadsoptimerad nivå för labbar och mindre utvecklingsmiljöer.
* **Standard:** Utökad lagringskapacitet och bandbredd för produktionsnära miljöer.
* **Premium:** Erfordras vid avancerade krav som:
  * **Geo-replication:** Automatisk replikering av container-images över flera regioner för snabb lokal utrullning.
  * **Availability Zones & Private Endpoints:** Säker nätverksisolering i stängda företagsmiljöer.

> **Säkerhetsrekommendation:** För att hämta (pull) images från ACR till ACA eller ACI rekommenderas autentisering via **Managed Identity** och RBAC (`AcrPull`), snarare än att använda administratörskontots statiska lösenord (*Admin user*).

---

## Cleanup
Raderade resursgruppen för att ta bort Container Appen, Container Apps-miljön samt tillhörande Log Analytics-arbetsyta:

```powershell
Remove-AzResourceGroup -Name "az104-rg9c" -Force
```

---

## Reflektion och slutsatser

* **Mellanläget mellan ACI och AKS:** Azure Container Apps fyller tomrummet mellan enkla ACI-containrar och fullstora AKS-kluster. Du slipper komplexiteten med att underhålla Kubernetes-noder och manifest, men behåller funktioner som HTTP-ingress, certifikathantering och automatisk trafikfördelning.
* **Trafikstyrning och revisioner:** I en produktionsmiljö tillåter ACA parallella revisioner. Detta gör det enkelt att driftsätta en ny version i bakgrunden, köra A/B-testning eller gradvis leda om trafikprocent (Canary deployments) utan driftstopp.
* **Kostnadseffektivitet:** Tack vare den inbyggda integrationen med KEDA (Kubernetes Event-driven Autoscaling) kan HTTP-appar i ACA skala ner till noll instanser när ingen trafik tas emot, vilket eliminerar onödiga beräkningskostnader.