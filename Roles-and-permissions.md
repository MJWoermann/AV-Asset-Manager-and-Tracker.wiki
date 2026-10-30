# Roles and permissions

**Who this is for:** admins assigning access, and staff who need to know what their role can do.  
**What you will achieve:** pick a built-in or custom role, see which permission each role has by default, and understand departments, passwords, and SSO.

Each user has **one** role. An administrator assigns it on **Admin → Manage users** (**Add user** / **Edit**). A signed-in person with **no** app role is blocked with **403** on the web app and cannot receive a working API token.

The role names staff see are **Administrator**, **Inventory manager**, **Scanner**, and **External repairer**, plus any custom name you create. System role names stay fixed.

---

## How to choose

| Role | Give to people who… |
|------|---------------------|
| **Scanner** | Run stocktakes, update location/status on the floor, check kit out, log faults and repairs — but should not own import, item types, export, or user admin. |
| **Inventory manager** | Own catalogue quality: locations, types, lists, import/export, Compare, checkout holdings, and file-library cleanup. |
| **Administrator** | Create users, roles, and departments, and configure SSO, storage, and export columns. This role has every operational permission. Keep the group small. |
| **External repairer** | Work only on repairs assigned to them (a contractor or bench tech). They do not get Dashboard, Scan, Assets, Lists, Reports, or Data. |
| **Custom** | The built-in sets are too wide or too narrow. Tick the permissions you want. The name you type is what appears on the user. |

Prefer least privilege. A custom role does not inherit a built-in set — it starts with the boxes you tick.

---

## Default permission matrix

Ticks are the **defaults** seeded for that system role. **Administrator** is not stored as a list of boxes: that role passes every operational check. On **Edit role**, the form says “Administrators have every operational permission. Optional previews stay on each administrator's profile.”

**External repairer** is limited to assigned repair work even if you tick more boxes. Extra permissions do not open the staff menus.

Blank means the permission is off until an administrator ticks it (on that system role, or on a custom role).

### Account

| Permission | Administrator | Inventory manager | Scanner | External repairer |
|------------|:-------------:|:-----------------:|:-------:|:-----------------:|
| Read current user | ✓ | ✓ | ✓ | |

### Assets

| Permission | Administrator | Inventory manager | Scanner | External repairer |
|------------|:-------------:|:-----------------:|:-------:|:-----------------:|
| List and view assets | ✓ | ✓ | ✓ | ✓ |
| Create and update assets | ✓ | ✓ | ✓ | |
| Delete assets, maintenance logs, and duplicate tools | ✓ | ✓ | | |
| Read asset audit history | ✓ | ✓ | ✓ | |

External repairers do not get the **Assets** menu. **List and view assets** only lets them open an asset that has an active repair assigned to them, and only the **Details** and **Maintenance** tabs.

### Locations

| Permission | Administrator | Inventory manager | Scanner | External repairer |
|------------|:-------------:|:-----------------:|:-------:|:-----------------:|
| List and view locations | ✓ | ✓ | ✓ | |
| Create locations | ✓ | ✓ | ✓ | |
| Update, delete, and bulk-update locations | ✓ | ✓ | | |

### Catalogue

| Permission | Administrator | Inventory manager | Scanner | External repairer |
|------------|:-------------:|:-----------------:|:-------:|:-----------------:|
| View manufacturers, models, item types, field sets | ✓ | ✓ | ✓ | |
| Create manufacturers and models | ✓ | ✓ | ✓ | |
| Edit the catalogue, item types, and field sets | ✓ | ✓ | | |
| Bulk-update item types | ✓ | | | |

**Data** follows these boxes. Scanners see **Locations** and **Manufacturers**. **Item Types**, **Field sets**, and **Files** need the edit-catalogue and file-library permissions (Inventory manager and Administrator by default).

### Lists and scan

| Permission | Administrator | Inventory manager | Scanner | External repairer |
|------------|:-------------:|:-----------------:|:-------:|:-----------------:|
| List and view inventory/event lists | ✓ | ✓ | ✓ | |
| Create, update, and delete lists | ✓ | ✓ | | |
| Bulk-update lists | ✓ | | | |
| Compare scanned and inventory lists | ✓ | ✓ | ✓ | |
| Record scans into a scan session | ✓ | ✓ | ✓ | |
| Start, update, and close scan sessions | ✓ | ✓ | ✓ | |

### Spares

| Permission | Administrator | Inventory manager | Scanner | External repairer |
|------------|:-------------:|:-----------------:|:-------:|:-----------------:|
| List and view spares and groups | ✓ | ✓ | ✓ | |
| Record spare movements | ✓ | ✓ | ✓ | |
| Create and update spares, groups, and supersede | ✓ | ✓ | | |

### Repairs

| Permission | Administrator | Inventory manager | Scanner | External repairer |
|------------|:-------------:|:-----------------:|:-------:|:-----------------:|
| View repairs | ✓ | ✓ | ✓ | ✓ |
| Create and update repairs | ✓ | ✓ | ✓ | ✓ |
| Manage repair procedures | ✓ | ✓ | | |

External repairers only see repairs **assigned to them**. They can complete steps and issue spares on those jobs. They cannot **Cancel repair**. See [[Repairs-and-spares]].

### Files

| Permission | Administrator | Inventory manager | Scanner | External repairer |
|------------|:-------------:|:-----------------:|:-------:|:-----------------:|
| Search, download, and view linked files | ✓ | ✓ | ✓ | |
| Upload and link files | ✓ | ✓ | ✓ | |
| File library index and delete | ✓ | ✓ | | |

### Reports

| Permission | Administrator | Inventory manager | Scanner | External repairer |
|------------|:-------------:|:-----------------:|:-------:|:-----------------:|
| Unknown scans, dashboard stats | ✓ | ✓ | ✓ | |
| Update and link unknown scans | ✓ | ✓ | ✓ | |
| Export assets, lists, and checkout holdings | ✓ | ✓ | | |
| Purge and dedupe unknown scans | ✓ | | | |
| Run spreadsheet imports | ✓ | ✓ | | |

**Reports → Checkout holdings** uses **Export assets, lists, and checkout holdings**. Scanners still get **Compare** and **Unknown scans**. See [[Reports-explained]].

### Connections

| Permission | Administrator | Inventory manager | Scanner | External repairer |
|------------|:-------------:|:-----------------:|:-------:|:-----------------:|
| View asset connections and maps | ✓ | ✓ | ✓ | |
| Manage interfaces, connections, buses, and rack placements | ✓ | ✓ | | |

Saving a rack placement also needs the **RU visualiser** feature. Half-width bays: [[Module-RU-visualiser]].

### Stock

| Permission | Administrator | Inventory manager | Scanner | External repairer |
|------------|:-------------:|:-----------------:|:-------:|:-----------------:|
| View stock levels and guest tokens | ✓ | ✓ | ✓ | |
| Record stock movements | ✓ | ✓ | ✓ | |
| Rotate guest tokens and print kanban tags | ✓ | ✓ | | |
| Edit or delete a stock movement | ✓ | | | |

These screens stay hidden until **Stock / consumables** is enabled ([[Module-Stock-consumables]]).

### Labels

| Permission | Administrator | Inventory manager | Scanner | External repairer |
|------------|:-------------:|:-----------------:|:-------:|:-----------------:|
| View shelf tag layouts and PDFs | ✓ | ✓ | | |
| Manage shelf tag layouts | ✓ | ✓ | | |

**Reports → Labels** also needs the **Label generator** feature ([[Module-Labels]]).

### Rigging

| Permission | Administrator | Inventory manager | Scanner | External repairer |
|------------|:-------------:|:-----------------:|:-------:|:-----------------:|
| View rigging events and calculators | ✓ | ✓ | ✓ | |
| Manage rigging events and calculations | ✓ | ✓ | ✓ | |

The **Rigging** menu stays hidden until the feature is on ([[Module-Rigging]]).

### Email

| Permission | Administrator | Inventory manager | Scanner | External repairer |
|------------|:-------------:|:-----------------:|:-------:|:-----------------:|
| Apply or reject inbound email actions | ✓ | ✓ | | |

Email settings themselves use **Export columns, storage, SSO, and email settings** ([[Email-notifications]]).

### Administration

| Permission | Administrator | Inventory manager | Scanner | External repairer |
|------------|:-------------:|:-----------------:|:-------:|:-----------------:|
| View users and departments | ✓ | | | |
| Manage users, departments, and roles | ✓ | | | |
| Export columns, storage, SSO, and email settings | ✓ | | | |

The profile menu **Admin** section lists **Manage users**, **Departments**, **Roles**, **Export columns**, **Storage**, **SSO**, and (when email is enabled) **Email**.

---

## Custom roles

1. Sign in as an administrator.
2. Open **Admin → Roles** (or the **Roles** card on the Admin page).
3. Choose **Add role**.
4. Enter **Name**. This is the label on the user form.
5. Tick permissions. Each group has **Select all**. The mono text under each label is the internal permission name.
6. Under **Developer features**, tick optional modules only for people who will maintain them. A feature also needs the matching operational permission before its screens open.
7. **Save**.
8. Assign the role on **Add user** or **Edit**.

**Edit** on a system role keeps the name fixed (“System role names stay fixed.”). **Delete** appears only on a custom role that has no users. The confirm says the delete cannot be undone. The list marks **System** or **Custom**.

You cannot delete a system role.

---

## Departments

Departments limit whose operational records a person sees. The Departments page says they isolate assets, lists, scans, files, and spares. Locations and catalogue data stay shared.

1. Open **Admin → Departments**.
2. **Add department**. Set **Name**, **Colour**, and **Active**.
3. Optional: tick **Colour asset rows by department when a user can see 2+ departments**, then **Save**.
4. On the user, tick **Departments**. The form says non-admins only see operational data in assigned departments.

**Profile → Departments** is where someone with more than one department sets **Active department** (**Save active department**). New records use that department. Administrators also get **Departments to show**; clearing every box means every department.

A non-admin with no department membership sees the Profile notice: “Your account needs a department membership before you can see inventory data.” Administrators are not blocked that way. External repairers are gated by repair assignment, not department membership.

---

## Signing in

**Staff**

- Default: email and password.  
- Optional: **Google** or **Microsoft** sign-in if your admin enabled SSO.  
- There is **no self-registration** in normal commercial setups (`ALLOW_REGISTRATION` defaults off). Wait for an admin to create your account.

**IT / Admin**

- Create the user, assign a role, and tick departments **before** asking them to use SSO.  
- SSO binds to an **existing** user (typically by email). It does **not** auto-provision new people (no JIT).  
- Domain allow-lists apply when SSO is configured — see [[SSO-Google-and-Microsoft]].  
- Full create / reset / offboard steps: [[Account-lifecycle]].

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

## Preview features

- Optional modules (connections, RU, labels, stock, email, rigging) stay hidden until enabled. Administrators tick their own flags under **Profile → Developer features**. Other users receive flags from **Admin → Roles → Developer features** ([[Preview-features]]).
- The role form says a feature also needs the matching operational permission before its screens open, and that external repairers stay on their assigned repair work.
- **Guest stock QR** is a separate risk surface: anyone with a live token URL can adjust that stock item. Policy: [[Module-Stock-consumables]] and [[Known-limitations]].

---

## Offboarding (summary)

- There is **no soft-disable** user flag today. Offboard by deleting the account when policy allows.  
- Users who currently have the **Administrator** role cannot be deleted in the UI. Change their role first if policy allows deletion.  
- **History** keeps actor identity on past changes after a user is removed.  
- Details: [[Account-lifecycle]].

---

## Related

* [[Start-here]]
* [[Quickstart-Admin]]
* [[Repairs-and-spares]]
* [[Reports-explained]]
* [[Account-lifecycle]]
* [[SSO-Google-and-Microsoft]]
* [[FAQ]]
* [[Known-limitations]]
