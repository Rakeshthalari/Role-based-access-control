#  Role-Based Access Control (RBAC) in Okta

##  Project Overview

Role-Based Access Control (RBAC) ensures users receive access **based on their role** in the organization, instead of manual, ad-hoc assignments. This project demonstrates how to implement RBAC in **Okta** by mapping user attributes to groups, automating role assignments, and enforcing least privilege access across multiple applications.

---

##  Architecture

```mermaid
flowchart LR
    H[HR System] -->|Send User Data| O[Okta Directory]
    O -->|Role Mapping| G[Okta Groups]
    G -->|App Assignment| A[Applications: Jira, Confluence, Salesforce, Slack]
    U[User] -->|Login| O
    O -->|SSO Assertion| A
```

---

##  Key Features

* **Role Hierarchy**: Defined organizational roles (Admin, Manager, Employee).
* **Automated Group Assignments**: Okta Workflows map user attributes (e.g., department, title) to groups.
* **Application Access via Groups**: Applications assigned to groups, not individuals.
* **Separation of Duties (SoD)**: Enforced to prevent conflicting role assignments.
* **Audit Ready**: Clear mapping between users, roles, and app access.

---

##  Implementation

### 1. **Define Roles & Permissions**

| Role     | Application Access          | Okta Group  |
| -------- | --------------------------- | ----------- |
| Admin    | Okta Admin, Jira Admin      | `Admins`    |
| Manager  | Jira, Confluence            | `Managers`  |
| Employee | Slack, Confluence Read-Only | `Employees` |

---

### 2. **Automated Role Assignment with Okta Workflows**

**Logic:**

* IF `department=Engineering` → Assign `Developers` group.
* IF `department=Sales` → Assign `Sales` group.
* IF `title contains "Manager"` → Assign `Managers` group.

**Workflow Example (Pseudocode):**

```json
{
  "trigger": "User.Created",
  "conditions": {
    "department": "Engineering"
  },
  "actions": [
    {
      "type": "AddUserToGroup",
      "groupId": "00g1abcdEFG12345"
    }
  ]
}
```

---

### 3. **App Assignment via Groups**

* `Admins` group → Assigned to Jira Admin + Okta Admin.
* `Managers` group → Assigned to Jira, Confluence.
* `Employees` group → Assigned to Slack, Confluence Read.

---

### 4. **Enforce Separation of Duties (SoD)**

* Defined policy: A user **cannot** belong to both `Finance` and `Finance-Auditor` groups.
* Okta Workflows used to **auto-remove conflicting assignments**.

---

### 5. **Sample Okta API Script (Python)**

```python
import requests

OKTA_DOMAIN = "https://your-okta-org.okta.com"
API_TOKEN = "your_api_token"

headers = {
    "Authorization": f"SSWS {API_TOKEN}",
    "Content-Type": "application/json"
}

def add_user_to_group(user_id, group_id):
    url = f"{OKTA_DOMAIN}/api/v1/groups/{group_id}/users/{user_id}"
    response = requests.put(url, headers=headers)
    return response.status_code

# Example Usage
user_id = "00u1abcdEFG1234XYZ"
group_id = "00g1abcdEFG12345"
print(add_user_to_group(user_id, group_id))
```

---

##  Outcomes

* **Reduced access management overhead** by automating role assignment.
* **Improved least privilege enforcement**, reducing excessive permissions.
* **Audit-ready access model** with clear mappings of users → roles → apps.
* **Scalable model** for onboarding new apps.

---
