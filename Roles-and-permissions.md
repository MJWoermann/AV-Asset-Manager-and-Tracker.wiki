# Roles and permissions

**Who this is for:** admins assigning access, and staff who need to know what their role can do.  
**What you will achieve:** pick the right role, apply password rules, and understand how SSO fits (existing users only).

There are three application roles. An administrator assigns them when creating or editing a user. A signed-in person with **no** app role is blocked with **403** on the web app and cannot receive a working API token.

---

## Role matrix

| Capability | Admin | Inventory manager | Scanner |
|------------|:-----:|:-----------------:|:-------:|
| Dashboard, Scan, view/edit assets | ✓ | ✓ | ✓ |
| Delete assets | ✓ | ✓ | |
| View lists; use Reports | ✓ | ✓ | ✓ |
| Create locations, manufacturers, and models | ✓ | ✓ | ✓ |
| Edit/delete locations & catalogue; create/edit lists, item types, field sets | ✓ | ✓ | |
| Import / export spreadsheets | ✓ | ✓ | |
| File library (central index & delete) | ✓ | ✓ | |
| Attach files on assets / maintenance | ✓ | ✓ | ✓ |
| Add maintenance logs; use Maintenance hub (repairs / spares) | ✓ | ✓ | ✓ |
| Delete maintenance logs | ✓ | ✓ | |
| Manage users, departments, SSO, storage/backup, export columns, email | ✓ | | |
| Enable preview / developer features on profiles | ✓ | | |

**How to choose**

| Role | Give to people who… |
|------|---------------------|
| **Scanner** | Run stocktakes, update location/status on the floor, log faults — but should not own import, types, or user admin. |
| **Inventory manager** | Own catalogue quality: locations, types, lists, import/export, Compare follow-up, bulk cleanup. |
| **Admin** | Create users, configure SSO/storage/export columns, and handle server-facing settings in the UI. Keep this group small. |

---

## Signing in

**Staff**

- Default: email and password.  
- Optional: **Google** or **Microsoft** sign-in if your admin enabled SSO.  
- There is **no self-registration** in normal commercial setups (`ALLOW_REGISTRATION` defaults off). Wait for an admin to create your account.

**IT / Admin**

- Create the user and assign a role **before** asking them to use SSO.  
- SSO binds to an **existing** user (typically by email). It does **not** auto-provision new people (no JIT).  
- Domain allow-lists apply when SSO is configured — see [[SSO-Google-and-Microsoft]].  
- Full create / reset / offboard steps: [[Account-lifecycle]].

### Departments

Admins manage **Departments** under Admin → Departments and assign users on the user form. Non-admin users only see operational data in departments they belong to; admins can browse without membership.


---

## Password rules

When you set or change a password (first login, Profile → Update Password, Admin → Users, or install), it must meet all of:

1. At least **8 characters**  
2. At least **one uppercase letter** (A–Z)  
3. At least **one number** (0–9) **or** **one symbol** (for example `!`, `@`, `#`, `-`)

| Works | Does not work |
|-------|----------------|
| `Stocktake1` | `password` |
| `Warehouse!` | `Password` (no number/symbol) |
| `ChangeMeNow!` | `pass1234` (no uppercase) |

Login uses attempt lockout after repeated failures. Prefer SSO for day-to-day sign-in when your organisation has it.

---

## Preview features and finer gates

- Optional modules (connections, RU, labels, stock, etc.) stay hidden until enabled. Enabling developer features on a profile is an **admin** action.  
- Some writes inside those modules are further limited to admin or inventory manager (for example connection/RU placement).  
- **Guest stock QR** is a separate risk surface: anyone with a live token URL can adjust that stock item. Policy: [[Module-Stock-consumables]] and [[Known-limitations]].

---

## Offboarding (summary)

- There is **no soft-disable** user flag today. Offboard by deleting the account when policy allows.  
- Administrators cannot be deleted while they remain the last admin / by product rules — plan succession first.  
- **History** keeps actor identity on past changes after a user is removed.  
- Details: [[Account-lifecycle]].

---

## Related

* [[Start-here]]
* [[Quickstart-Admin]]
* [[Account-lifecycle]]
* [[SSO-Google-and-Microsoft]]
* [[FAQ]]
* [[Known-limitations]]
