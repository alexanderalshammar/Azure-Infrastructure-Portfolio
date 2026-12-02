# Labb 01 – Hantera identiteter i Microsoft Entra ID

Målet med labben var att sätta upp användare som autentiseras via Microsoft Entra ID och se till att de placeras i rätt grupper baserat på titel och roll. En viktig lärdom direkt från start: detta gick inte att genomföra fullt ut i en Azure Student Subscription, eftersom det kräver administratörsbehörighet/RBAC på Entra ID-nivå.

---

## Genomförande

### 1. Skapa användare
I Azure-portalen:
1. Gå till **Microsoft Entra ID** > **Manage** > **Users**.
2. Klicka på **New user** (eller **Invite external user** för gäståtkomst).
3. Gick igenom stegen för att simulera skapandet av nya användarkonton.

### 2. Skapa och konfigurera grupper
Navigerade till **Groups** i Entra ID. Här finns två huvudsakliga grupptyper:
* **Security groups:** Används primärt för åtkomststyrning.
* **Microsoft 365 groups:** Byggda för samarbete (delad inkorg, Teams, SharePoint).

Medlemskap kan sättas upp antingen **statiskt** (manuellt tilldelade medlemmar) eller **dynamiskt** (medlemskap styrs automatiskt via regler baserade på användarattribut som avdelning eller titel).
> **Obs:** Dynamiska grupper kräver en Microsoft Entra ID P1- eller P2-licens och ingår inte i gratisnivån.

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
  -ObjectId <GroupObjectId> `
  -RoleDefinitionName "Reader"
  

Ett etablerat mönster i Azure är att tilldela RBAC-roller till säkerhetsgrupper istället för enskilda användare. Det följer principen om minsta behörighet (_least privilege_) och förenklar den löpande administrationen: när en medarbetare byter roll räcker det att uppdatera grupptillhörigheten.

## Skillnad: Security Groups vs. Microsoft 365 Groups

|**Egenskap**|**Microsoft 365 Group**|**Security Group**|
|---|---|---|
|**Huvudsyfte**|Samarbete|Åtkomstkontroll och behörighetsstyrning|
|**Inkluderar**|Mailbox, Teams, SharePoint-site, Planner|Inga delade samarbetsverktyg|
|**Åtkomststyrning**|Begränsad|Ja, fullt stöd för RBAC och applikationsåtkomst|
|**E-postadress**|Skapas automatiskt|Nej (inte som standard)|
|**Teams-koppling**|Ja, kan kopplas direkt|Nej|
|**Typexempel**|_Finansavdelningen_|_IT Admins_|

## Cleanup

Ingen resursrensning krävdes här då labben berör Entra ID (identitetslager/katalogtjänst) snarare än dedikerade Azure-resurser som kostar pengar per timme.

## Reflektion och slutsatser

Den viktigaste insikten handlar om sambandet mellan katalog, behörigheter och resurser:

1. En användare skapas i Entra ID.
    
2. Användaren blir medlem i en grupp (manuellt eller via dynamiska regler).
    
3. Gruppen tilldelas en RBAC-roll över ett specifikt scope i Azure.
    
4. Användaren ärver därmed behörigheterna automatiskt.