# Labb 01 – Hantera identiteter i Microsoft Entra ID

## Översikt & Mål
Målet med labben var att sätta upp användare som autentiseras via Microsoft Entra ID och säkerställa att de placeras i rätt grupper baserat på titel och roll.

> **Viktig lärdom:** Labben gick inte att genomföra fullt ut i en **Azure Student Subscription**, eftersom skapande av användare och grupper kräver administratörsbehörighet/RBAC på Entra ID-nivå.

---

## Genomförande i Azure-portalen

### 1. Skapa användare
1. Gå till **Microsoft Entra ID** > **Manage** > **Users**.
2. Klicka på **New user** (eller **Invite external user** för gäståtkomst).
3. Fyll i användaruppgifter och slutför stegen för att skapa kontot.

### 2. Skapa och konfigurera grupper
Navigera till **Microsoft Entra ID** > **Manage** > **Groups**. Här väljs grupptyp och medlemskap:
* **Grupptyper:** *Security groups* (används primärt för åtkomststyrning) eller *Microsoft 365 groups* (byggda för samarbete med delad inkorg, Teams och SharePoint).
* **Medlemskap:** *Statiskt* (manuellt tilldelade medlemmar) eller *Dynamiskt* (styrs automatiskt via regler baserade på användarattribut som avdelning eller titel).

> **Obs:** Dynamiska grupper kräver en **Microsoft Entra ID P1- eller P2-licens** och ingår inte i gratisnivån.

---

## Skapa grupper och roller via PowerShell

Grupphantering och rolltilldelning går smidigt att automatisera med PowerShell:

```powershell
# 1. Skapa en ny säkerhetsgrupp
New-AzADGroup `
  -DisplayName "IT Admins" `
  -MailNickname "ITAdmins" `
  -SecurityEnabled

# -DisplayName     -> Namnet som syns i portalen.
# -MailNickname    -> Krävs som ett unikt alias internt.
# -SecurityEnabled -> Tvingar fram en Security Group istället för M365 Group.

# 2. Verifiera att gruppen skapades
Get-AzADGroup -DisplayName "IT Admins"

# 3. Tilldela en Azure RBAC-roll till gruppen
New-AzRoleAssignment `
  -ObjectId "<GroupObjectId>" `
  -RoleDefinitionName "Reader"
```

### Best Practice: RBAC via säkerhetsgrupper
Ett etablerat mönster i Azure är att tilldela RBAC-roller till säkerhetsgrupper istället för enskilda användare. Det följer principen om minsta behörighet (*least privilege*) och förenklar den löpande administrationen: när en medarbetare byter roll räcker det att uppdatera grupptillhörigheten.

---

## Skillnad: Security Groups vs. Microsoft 365 Groups

| Egenskap | Microsoft 365 Group | Security Group |
| :--- | :--- | :--- |
| **Huvudsyfte** | Samarbete | Åtkomstkontroll och behörighetsstyrning |
| **Inkluderar** | Mailbox, Teams, SharePoint-site, Planner | Inga delade samarbetsverktyg |
| **Åtkomststyrning** | Begränsad | Ja, fullt stöd för RBAC och applikationsåtkomst |
| **E-postadress** | Skapas automatiskt | Nej (inte som standard) |
| **Teams-koppling** | Ja, kan kopplas direkt | Nej |
| **Typexempel** | *Finansavdelningen* | *IT Admins* |

---

## Cleanup

Ingen resursrensning krävdes här då labben berör **Microsoft Entra ID** (identitetslagret/katalogtjänsten) snarare än dedikerade Azure-resurser som kostar pengar per timme.

---

## Reflektion och slutsatser

Den viktigaste insikten handlar om sambandet mellan katalog, behörigheter och resurser:

1. **Identitet:** En användare skapas i Entra ID.
2. **Gruppering:** Användaren blir medlem i en grupp (manuellt eller via dynamiska regler).
3. **Behörighet:** Gruppen tilldelas en RBAC-roll över ett specifikt scope i Azure.
4. **Arv:** Användaren ärver därmed behörigheterna automatiskt.