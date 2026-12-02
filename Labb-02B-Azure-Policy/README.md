# Lab 02B – Hantera styrning (Governance) via Azure Policy

Målet med labben var att implementera organisatorisk styrning och förstå hur Azure Policy säkerställer att IT-beslut efterlevs konsekvent i hela organisationen. Labben omfattade även resurstaggning för kostnadskontroll och rapportering – en central del i både Microsoft Cloud Adoption Framework (CAF) och Azure Well-Architected Framework (WAF).

En grundregel för ansvarsfördelningen:
* **Azure Policy:** *Pre-deployment* – Säkerställer att resurser uppfyller reglerna innan de skapas eller ändras (förhindrar felaktiga distributioner).
* **RBAC & Resource Locks:** *Post-deployment* – Styr vem som kan göra vad med befintliga resurser och skyddar dem mot oavsiktliga ändringar eller borttagning.

---

## Genomförande

### Task 1: Skapa resursgrupp med tagg
Skapade en ny resursgrupp (`az104-rg2`) och lade till en tagg under fliken **Tags**:
* **Name:** `CostCenter`
* **Value:** `000`

### Task 2: Testa efterlevnad via Azure Policy (Deny)
Skapade och tilldelade en inbyggd policy på resursgruppsnivå som kräver att en specifik tagg finns med vid distribution.
* **Test:** Försökte distribuera ett nytt Storage Account i resursgruppen utan att ange taggen `CostCenter`.
* **Resultat:** Distributionen blockerades omedelbart vid valideringen med felmeddelande om att resursen bryter mot policyn.

### Task 3: Automatisk åtgärd via Remediation (Inherit Tag)
Tog bort den blockerande policyn och tilldelade istället en policy för arv:
* **Policy:** *Inherit a tag from the resource group if missing*.
* **Konfiguration:** Aktiverade **Remediation Task** så att saknade taggar appliceras automatiskt i efterhand.
* **Test:** Skapade ett nytt Storage Account i samma resursgrupp utan taggar.
* **Resultat:** Resursen skapades felfritt och ärvde automatiskt taggen `CostCenter: 000` från den överordnade resursgruppen.

### Task 4: Applicera Resource Locks
Skapade ett resurslås på resursgruppsnivå:
1. Navigerade till resursgruppen > **Locks** > **Add**.
2. Typen sattes till **Delete** (förhindrar radering, men tillåter ändringar).
3. Testade att radera resursgruppen, vilket omedelbart blockerades av låset oavsett mina behörigheter.
> **Notera:** Azure har två typer av lås: **ReadOnly** (resursen kan bara läsas) och **Delete** (resursen kan ändras men inte tas bort). Lås trumfar alltid RBAC-behörigheter.

---

## PowerShell-kommandon

Användbara kommandon för hantering och automatisering under labben:

```powershell
# 1. Hantera resurslås
Get-AzResourceLock -ResourceGroupName "az104-rg2"
Remove-AzResourceLock -LockName "rg-lock" -ResourceGroupName "az104-rg2"

# 2. Ta bort resursgruppen
Remove-AzResourceGroup -Name "az104-rg2" -Force

# 3. Lista och ta bort policytilldelningar
Get-AzPolicyAssignment -Scope "/subscriptions/<SubscriptionID>/resourceGroups/az104-rg2"
Remove-AzPolicyAssignment -Name "<AssignmentName>" -Scope "/subscriptions/<SubscriptionID>/resourceGroups/az104-rg2"

# 4. Hitta och radera egna Custom Policy Definitions
Get-AzPolicyDefinition | Where-Object { $_.Properties.PolicyType -eq "Custom" }
Remove-AzPolicyDefinition -Name "CostCenterPolicy"
```

---

## Jämförelse: Azure Policy vs. Azure RBAC

| Egenskap | Azure Policy | Azure RBAC |
|---|---|---|
| **Fokus** | Resursernas egenskaper (*Vad får skapas och hur ska det konfigureras?*) | Användarnas identiteter (*Vem får göra vad?*) |
| **Exekvering** | Pre-deployment & kontinuerlig compliance-skanning | Vid API-anrop (auktorisering i kontrollplanet) |
| **Effekter** | Deny, Audit, Modify, Append, DeployIfNotExists | Allow (explicit nekande via Deny Assignments) |
| **Typexempel** | Blockera skapande av VM:ar utanför regionen *Sweden Central* | Ge användaren rollen *Virtual Machine Contributor* |

---

## Exempel: Built-in Policy JSON (Allowed Locations)

Utdrag ur en policydefinition som begränsar tillåtna regioner för distributioner:

```json
{
  "properties": {
    "displayName": "Allowed resource deployment regions",
    "policyType": "BuiltIn",
    "mode": "Indexed",
    "description": "This policy maintains a set of best available regions where your subscription can deploy resources.",
    "parameters": {
      "listOfAllowedLocations": {
        "type": "Array",
        "metadata": {
          "description": "The list of locations that can be specified when deploying resources.",
          "strongType": "location",
          "displayName": "Allowed locations"
        }
      }
    },
    "policyRule": {
      "if": {
        "allOf": [
          {
            "field": "location",
            "notIn": "[parameters('listOfAllowedLocations')]"
          },
          {
            "field": "location",
            "notEquals": "global"
          },
          {
            "field": "type",
            "notEquals": "Microsoft.AzureActiveDirectory/b2cDirectories"
          }
        ]
      },
      "then": {
        "effect": "deny"
      }
    }
  }
}
```

---

## Cleanup
1. Tog bort resurslåset på `az104-rg2` via PowerShell.
2. Raderade hela resursgruppen `az104-rg2`, vilket automatiskt rensade båda tillhörande lagringskonton samt policytilldelningen bunden till resursgruppen.
3. Raderade eventuella skapade Custom Policy Definitions.

---

## Reflektion och slutsatser

* **Definition vs. Assignment:** En policydefinition är själva regeln, medan en tilldelning (Assignment) applicerar regeln på ett specifikt scope (Management Group, Prenumeration eller Resursgrupp). Att skapa en definition ändrar ingenting förrän den faktiskt tilldelas.
* **Scope och livscykel:** Om en Custom Policy Definition skapas med ett resursgrupps-scope, tas definitionen och dess tilldelning bort automatiskt när resursgruppen raderas. För återanvändning i hela organisationen bör definitioner istället sparas på Management Group- eller Subscription-nivå.
* **Nätverk vs. Auktorisering:** Inställningen *Public network access = Enabled from all networks* på ett Storage Account innebär enbart att slutpunkten är nåbar över internet. Åtkomsten styrs fortfarande av autentisering och RBAC. Nätverket svarar på frågan *"Kan jag nå tjänsten?"*, medan identitetshanteringen avgör *"Får jag läsa datan?"*.