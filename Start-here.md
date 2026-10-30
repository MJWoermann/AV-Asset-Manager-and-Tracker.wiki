# Start here

**Who this is for:** sponsors, inventory leads, and admins standing up AV Asset Manager for a commercial team.  
**What you will achieve:** a clear day-one path from empty system to first real Compare — without mixing floor work and server work.

Success is not “the URL works.” Success is named owners, clean identifiers, one real stocktake completed, and a cadence so locations stay current. See [[RACI-and-success-criteria]] and [[Go-live-checklist]] when you are ready for a formal go-live.

---

## Before you train people

### IT must have ready (staff steps wait on these)

| Need | Done when… | Wiki |
|------|------------|------|
| App reachable on LAN / VPN | Staff can open the URL and sign in | [[Deploy-Ubuntu-Nginx]] |
| HTTPS for phones | Camera opens on a test phone (not blank) | [[Self-signed-TLS-and-device-trust]] · [[MDM-and-fleet-device-trust]] |
| Accounts | No self-signup; admins create users with roles | [[Roles-and-permissions]] · [[Account-lifecycle]] |
| Optional SSO | Only after accounts exist | [[SSO-Google-and-Microsoft]] |
| Backup awareness | Storage/backup path known to IT | [[Backup-and-storage]] |

**Facts to share with sponsors**

- Online-only PWA: installable shortcut, but scans and saves need network.  
- Mobile camera scan requires HTTPS.  
- No self-registration.  
- SSO (if enabled) signs in **existing** users only — it does not create people.

### Ops must have ready (before large training)

| Gate | Ready when… |
|------|-------------|
| Location tree | Sites / rooms / stores match how staff talk about places |
| Item types & field sets | Types cover the pilot kit; custom fields only where you will use them |
| Identifier strategy | Primary scan targets filled consistently (FMI AST#, TP barcode, RIG tag, serial, MAC, etc.) |
| Import / cutover | Columns mapped; test import succeeded; blank IDs and duplicates cleaned |
| Lists for first stocktake | One **inventory list** (expected) and one empty **event list** |
| Optional modules | Labels, stock, connections, RU, rigging stay **off** until scan → Compare habit sticks |

Details: [[Data-standards]], [[Migration-from-spreadsheets]], [[Preview-features]].

---

## Day-one path (commercial rollout)

Follow this order. Skip ahead only if a previous step is already green for your pilot scope.

### 1. Admin creates users and roles

**Staff (Admin)**

1. Sign in as an administrator.  
2. Create accounts for the pilot team.  
3. Assign each person exactly one app role: **Administrator**, **Inventory manager**, **Scanner**, **External repairer**, or a custom role. Tick departments for non-admins.  
4. Share the URL and how they sign in (password or SSO).

**Password rules** (when setting or changing a password): at least 8 characters, one uppercase letter, and one number **or** symbol. Examples that work: `Stocktake1`, `Warehouse!`. Details: [[Roles-and-permissions]].

**Done when:** every pilot user can sign in and is not blocked with a roleless **403**.

### 2. Managers set locations, types, and fields

**Staff (Inventory manager)**

1. Under **Data**, build the **location** tree for the pilot site.  
2. Define **item types** for the kit you will stocktake first.  
3. Attach **custom field sets** only where the team will actually fill them.

**Done when:** a new asset of each pilot type shows the fields you expect, and locations match floor language.

### 3. Import or create assets; confirm barcodes

**Staff (Inventory manager)**

1. Use **Import** (Excel/CSV) or create a small sample by hand.  
2. Map columns to identifier fields the scanner will hit.  
3. Preview, then process. Spot-check barcodes against physical labels.

Cookbook: [[Import-export-cookbook]]. Spreadsheet cutover: [[Migration-from-spreadsheets]]. Hardware tips: [[Barcode-and-scanning-hardware]].

**Done when:** scanning a known label finds the right asset on the first try.

### 4. Build one inventory list and one event list

**Staff (Inventory manager)**

1. Create an **inventory list** — “what we expect” for the pilot aisle, case family, or hire package.  
2. Create an empty **event list** — “what we scanned.”  
3. Agree names so scanners can pick the right lists without guessing (see [[Stocktake-playbook]]).

**Done when:** both lists exist before anyone opens **Scan** for the real session.

### 5. Run a short stocktake on a phone, then Compare

**Staff (Scanner + champion)**

1. On a phone over **HTTPS**, open the app (optional: Add to Home Screen — [[Phone-and-PWA-setup]]).  
2. Open **Scan**, start a session: event list, optionally the inventory list for live feedback.  
3. Scan kit. Duplicate scans **warn**; they do not double-insert. Racks can bring in children.  
4. Close the session.  
5. Open **Reports → Compare**: matched / inventory only / scanned only. Export if needed.

Playbook: [[Stocktake-playbook]]. Report meaning: [[Reports-explained]].

**Done when:** the team has reviewed a real Compare on live kit the same day.

### 6. Walk Files, Maintenance, and History on one asset

**Staff (any role)**

1. Open an asset from **Assets**.  
2. Check **Files** (manuals/photos), **Maintenance** (fault or note), and **History** (read-only audit).  

**Done when:** scanners know where to log a fault without inventing a free-text location in chat.

### 7. Keep preview modules off until later

Leave Connections, RU visualiser, Labels, Stock/consumables, Rigging, and email integrations until the core habit is solid. When you stage them, use [[Preview-features]] and the module pages.

---

## After day one

| Next | Page |
|------|------|
| Role drills and champions | [[Champions-and-training]] · [[Onboarding-checklist]] |
| Weekly / monthly tidy | [[Freshness-cadence]] · [[Housekeeping-checklist]] |
| Formal go-live gate | [[Go-live-checklist]] |
| Org change messaging | [[Organizational-change-ADKAR]] |

---

## Related

* [[Home]]
* [[Glossary]]
* [[Roles-and-permissions]]
* [[Quickstart-Scanner]]
* [[Quickstart-Inventory-Manager]]
* [[Quickstart-Admin]]
* [[FAQ]]
