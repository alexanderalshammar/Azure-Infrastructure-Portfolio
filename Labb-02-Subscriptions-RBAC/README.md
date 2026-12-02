# Labb02 – Hantera subscriptions och RBAC

Målet med labben var att fördjupa förståelsen kring hantering av Azure Subscriptions och rollbaserad åtkomstkontroll (RBAC). Åtkomst och scope är centrala byggstenar för att styra vad olika identiteter tillåts göra. Fokus låg på att organisera resurser hierarkiskt med Management Groups, tilldela inbyggda roller samt skapa en egen Custom RBAC Role enligt principen om minsta behörighet (*least privilege*).

---

## Genomförande

### Task 1 & 2: Skapa Management Groups och tilldela roller
För att hantera Management Groups på rotnivå krävs normalt förhöjd behörighet i Microsoft Entra ID (**Access management for Azure resources** under Properties). I detta fall gick det dock bra att söka upp och skapa en Management Group direkt i portalen trots begränsningarna i en studentmiljö:

1. Navigerade till **Management groups** och skapade en ny undergrupp.
2. Flyttade min subscription till den nya Management Group-strukturen för att etablera en hierarki där policies och RBAC kan ärvas nedåt.
3. Gick till **Access control (IAM)** på Management Group-nivån för att tilldela roller. 
4. Eftersom jag inte hade behörighet att skapa nya grupper i den delade student-tenanten fick jag tilldela roller direkt till enskilda användare. I en produktionsmiljö är best practice alltid att tilldela roller till en **Security Group** istället för direkt till användare.

### Task 3: Skapa en Custom RBAC Role
För att implementera minsta behörighet skapades en skräddarsydd roll via Management Group-vyn:
1. Gick till **Access control (IAM)** > **Roles** > **Add custom role**.
2. Valde **Clone a role** baserat på en befintlig supportroll.
3. Under fliken **Permissions** lades ett undantag till via **Exclude permissions** för åtgärden `Microsoft.Support/register/action`. Den hamnade då under `notActions`.
4. Kontrollerade att `assignableScopes` pekade på rätt prenumeration och sparade rollen.

### Task 4: Verifiera via Activity Log
För att granska genomförda förändringar:
1. Navigerade till min Management Group > **Activity log**.
2. Filtrerade på **Operation** > `Create role assignment`.
3. Verifierade att rolltilldelningen loggats korrekt med tidsstämpel och utförare.

---

## JSON-struktur för en Custom RBAC Role

Custom roles i Azure definieras med ett JSON-objekt som i huvudsak består av `assignableScopes` och en lista över `permissions`:

```json
{
  "properties": {
    "roleName": "Custom Support Request",
    "description": "A custom contributor role for support requests",
    "assignableScopes": [
      "/subscriptions/adfb6c32-c116-4e65-a163-ee1fc3700933"
    ],
    "permissions": [
      {
        "actions": [
          "Microsoft.Authorization/*/read",
          "Microsoft.Resources/subscriptions/resourceGroups/read",
          "Microsoft.Support/*"
        ],
        "notActions": [
          "Microsoft.Support/register/action"
        ],
        "dataActions": [],
        "notDataActions": []
      }
    ]
  }
}
```

### Förklaring av JSON-strukturen:
* **`assignableScopes`:** En array `[]` som anger exakt var rollen kan tilldelas (t.ex. Management Group, Subscription eller Resource Group).
* **`permissions`:** En array `[]` bestående av behörighetsobjekt:
  * **`actions`:** Kontrollplansoperationer som användaren tillåts göra (läsa resurser, skapa supportärenden).
  * **`notActions`:** Undantag som subtraheras från `actions`.
  * **`dataActions` / `notDataActions`:** Motsvarande åtgärder för dataplanet (t.ex. läsa blobbar i ett lagringskonto).

```text
permissions (Array [])
    └── permission object ({})
            ├── actions
            ├── notActions
            ├── dataActions
            └── notDataActions
```

---

## PowerShell-kommandon

För att ta bort en Management Group efter avslutad labb:

```powershell
# Tar bort den skapade Management Group-resursen
Remove-AzManagementGroup -GroupName "az104-mg1"
```

---

## Cleanup
Strukturer som Management Groups, RBAC-roller och rolltilldelningar medför inga driftskostnader i Azure. Det krävs därför ingen omedelbar resursrensning av kostnadsskäl.

---

## Reflektion och slutsatser

En intressant upptäckt under labben var att alla användare i hela universitetets delade tenant dök upp vid rolltilldelning via IAM. Det belyser en central princip:
* **Entra ID är den gemensamma katalogen:** Om du har läsrättigheter till katalogen ser du användarobjekten.
* **RBAC styr gränserna:** Även om en användare syns i katalogen har personen ingen faktisk åtkomst till resurserna förrän en roll explicit tilldelas på rätt scope.

Hierarkin och arv är den stora styrkan med Management Groups: tilldelar du en behörighet på Management Group-nivå ärvs den automatiskt nedåt till alla underliggande Subscriptions och Resource Groups.