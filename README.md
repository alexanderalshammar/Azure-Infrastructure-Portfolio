# Azure Administrator (AZ-104) Portfolio

Välkommen till mitt labbarkiv! Parallellt med under tiden jag genomförde min praktik på Hydroscand så gjorde jag denna fortsatta praktiska djupdykning i administration, arkitektur och drift av infrastruktur i Microsoft Azure. Här är min dokumention av jag mina labbar som har ett fokus på identitetshantering, nätverksarkitektur, lagring, skalbarhet, övervakning och styrning.

Hela den här repositoryn är baserad på Microsofts officiella AZ-104 labbar som finns att hitta här : 
https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator

**Mål:** Att bygga en djup teknisk konceptuell förståelse för hur man designar och driftsätter en funktionell molninfrastruktur i Azure. Jag beskriver varje labb övergripande med fokus på arkitektur, best practices och tekniska lärdomar snarare än steg-för-steg-instruktioner.

---

## Dokumenterade Labbar

| Labb | Ämne | Fokusområde | Status | Dokumentation |
| :--- | :--- | :--- | :--- | :--- |
| **01** | Microsoft Entra ID | Identity & Access Management | ✅ Klar | [Visa Labb](./Labb-01-Microsoft-Entra-ID) |
| **02** | Subscriptions & RBAC | Access Control & Least Privilege | ✅ Klar | [Visa Labb](./Labb-02-Subscriptions-RBAC) |
| **02B** | Azure Policy | Cloud Governance & Compliance | ✅ Klar | [Visa Labb](./Labb-02B-Azure-Policy) |
| **03** | ARM Templates & Bicep | Infrastructure as Code (IaC) | ✅ Klar | [Visa Labb](./Labb-03-ARM-Templates-Bicep) |
| **04** | Virtual Networking (VNet, NSG, ASG & DNS) | Core Network Architecture | ✅ Klar | [Visa Labb](./Labb-04-Virtual-Networking) |
| **05** | Intersite Connectivity (Peering & UDR) | Network Routing & Connectivity | ✅ Klar | [Visa Labb](./Labb-05-Intersite-Connectivity) |
| **06** | Load Balancer & Application Gateway | Traffic Management (Layer 4 & 7) | ✅ Klar | [Visa Labb](./Labb-06-Load-Balancer-Application-Gateway) |
| **07** | Azure Storage & SAS | Storage & Data Protection | ✅ Klar | [Visa Labb](./Labb-07-Azure-Storage-SAS) |
| **08** | Virtual Machines & VMSS | Compute & Autoscaling | ✅ Klar | [Visa Labb](./Labb-08-Virtual-Machines-VMSS) |
| **09A** | Azure Web Apps & Deployment Slots | PaaS & CI/CD (GitHub Actions) | ✅ Klar | [Visa Labb](./Labb-09A-Azure-Web-Apps) |
| **09B** | Azure Container Instances (ACI) | Event-Driven Serverless Automation | ✅ Klar | [Visa Labb](./Labb-09B-Azure-Container-Instances) |
| **09C** | Azure Container Apps (ACA) | Serverless Microservices & Containers | ✅ Klar | [Visa Labb](./Labb-09C-Azure-Container-Apps) |
| **10** | Azure Backup & Site Recovery (ASR) | Business Continuity & Disaster Recovery | ✅ Klar | [Visa Labb](./Labb-10-Azure-Backup-Site-Recovery) |
| **11** | Azure Monitor, Log Analytics & Alerts | Observability & KQL Telemetry | ✅ Klar | [Visa Labb](./Labb-11-Azure-Monitor-Log-Analytics) |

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