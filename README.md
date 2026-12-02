# Azure Administrator Portfolio

Välkommen till mitt labbarkiv! Parallellt med under tiden jag genomförde min praktik på Hydroscand så gjorde jag denna fortsatta praktiska djupdykning i administration, arkitektur och drift av infrastruktur i Microsoft Azure. Här är min dokumention av jag mina labbar som har ett fokus på identitetshantering, nätverksarkitektur, lagring, skalbarhet, övervakning och styrning.

**Mål:** Att bygga en djup teknisk konceptuell förståelse för hur man designar och driftsätter en funktionell molninfrastruktur i Azure. Jag beskriver varje labb övergripande med fokus på arkitektur, best practices och tekniska lärdomar snarare än steg-för-steg-instruktioner.

---

## Dokumenterade Labbar

| Labb | Ämne | Fokusområde | Status | Dokumentation |
| :--- | :--- | :--- | :--- | :--- |
| **01** | Microsoft Entra ID | Identity & Access Management | ✅ Klar | [Visa Labb](./labb-01.md) |
| **02** | Subscriptions & RBAC | Access Control & Least Privilege | ✅ Klar | [Visa Labb](./labb-02.md) |
| **02B** | Azure Policy | Cloud Governance & Compliance | ✅ Klar | [Visa Labb](./labb-02b.md) |
| **03** | ARM Templates & Bicep | Infrastructure as Code (IaC) | ✅ Klar | [Visa Labb](./labb-03.md) |
| **04** | Virtual Networking (VNet, NSG, ASG & DNS) | Core Network Architecture | ✅ Klar | [Visa Labb](./labb-04.md) |
| **05** | Intersite Connectivity (Peering & UDR) | Network Routing & Connectivity | ✅ Klar | [Visa Labb](./labb-05.md) |
| **06** | Load Balancer & Application Gateway | Traffic Management (Layer 4 & 7) | ✅ Klar | [Visa Labb](./labb-06.md) |
| **07** | Azure Storage & SAS | Storage & Data Protection | ✅ Klar | [Visa Labb](./labb-07.md) |
| **08** | Virtual Machines & VMSS | Compute & Autoscaling | ✅ Klar | [Visa Labb](./labb-08.md) |
| **09A** | Azure Web Apps & Deployment Slots | PaaS & CI/CD (GitHub Actions) | ✅ Klar | [Visa Labb](./labb-09a.md) |
| **09B** | Azure Container Instances (ACI) | Event-Driven Serverless Automation | ✅ Klar | [Visa Labb](./labb-09b.md) |
| **09C** | Azure Container Apps (ACA) | Serverless Microservices & Containers | ✅ Klar | [Visa Labb](./labb-09c.md) |
| **10** | Azure Backup & Site Recovery (ASR) | Business Continuity & Disaster Recovery | ✅ Klar | [Visa Labb](./labb-10.md) |
| **11** | Azure Monitor, Log Analytics & Alerts | Observability & KQL Telemetry | ✅ Klar | [Visa Labb](./labb-11.md) |

---

## Takeaways från projektet

- **Strukturerad nätverksdesign:** En genomtänkt grund är avgörande i molnet – planera alltid adressutrymme först, därefter subnät, sedan säkerhetslager (NSG/ASG) och sist konnektivitet (Peering/UDR/DNS).
- **Automatisering & IaC:** Genom att kombinera Bicep/ARM-mallar med CI/CD (GitHub Actions) och händelsestyrd automatisering (Functions + Managed Identities) blir infrastrukturen reproducerbar, skalbar och fri från hårdkodade hemligheter.
- **Resiliens och styrning i lager:** Hög tillgänglighet och kontroll kräver rätt verktyg på rätt nivå – från RBAC och Azure Policy för styrning, till Availability Zones, VMSS, Backup och Site Recovery för driftsäkerhet och katastrofåterställning.

---

## Kontakt & Info

- **Certifiering:** AZ-104 – Microsoft Azure Administrator (Under utbildning 2026)
- **LinkedIn:** [Alexander Alshammar](#)
- **Källor:** Praktiska scenarier inspirerade av och baserade på Microsoft Learn / AZ-104 utbildningsmaterial.