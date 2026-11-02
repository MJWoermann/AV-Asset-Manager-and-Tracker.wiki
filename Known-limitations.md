# Known limitations

**Who this is for:** sponsors evaluating fit, and admins setting expectations with staff.  
**What you will achieve:** know what the product does **not** do today so you can plan process around it — not surprise the floor on go-live day.

This page is about product limits, not temporary bugs. For day-to-day gotchas, see [[FAQ]]. For server symptoms, see [[Troubleshooting]].

---

## Connectivity and devices

| Limitation | What it means for you | Workaround / plan |
|------------|----------------------|-------------------|
| **No offline scan sync** | PWA can be installed, but scanning and saving need the server. Wi‑Fi/VPN drops mid-aisle stop the session from saving new scans. | Keep warehouse Wi‑Fi reliable; pause and resume when online. Track offline as future product work. |
| **Camera needs HTTPS** | Phone/tablet camera APIs require a secure context. HTTP to a LAN IP fails even if pages load. | Deploy TLS; trust private CA via MDM where possible. [[Self-signed-TLS-and-device-trust]] · [[MDM-and-fleet-device-trust]] |
| **Online-only data ops** | Cached shell assets ≠ local database. | Treat the app as always needing network for real work. |

---

## Identity and access

| Limitation | What it means for you | Workaround / plan |
|------------|----------------------|-------------------|
| **No SSO JIT provisioning** | Google/Microsoft sign-in only works for users an admin already created. | Create accounts (and roles) before inviting people to SSO. [[SSO-Google-and-Microsoft]] |
| **No self-registration (default)** | `ALLOW_REGISTRATION` defaults false; staff cannot sign up. | Admins create users. Keep registration off on production. |
| **Roleless users get 403** | A signed-in user with no role cannot use the app or get an API token. | Always assign a role when creating a user. Built-in roles include **External repairer**; custom roles are allowed. [[Roles-and-permissions]] |
| **External repairer is not a staff login** | That role only opens assigned repairs (and **Details** / **Maintenance** on those assets). Dashboard, Scan, Assets, the API, and CoPilot MCP return **403**. | Use Scanner or a custom role when the person also stocktakes. [[Repairs-and-spares]] · [[CoPilot-MCP]] |
| **CoPilot is the same permissions, not a second admin** | The Copilot agent can look up kit, stocktake, repairs, spares, and checkout. It cannot change users, SSO, storage, import, files, or history. | Use the web admin for those. [[CoPilot-MCP]] |
| **Non-admins need a department** | With no department ticked, Profile says the account needs a department membership before inventory data appears. Locations and the catalogue stay shared. | Tick **Departments** on the user. Administrators use **Departments to show**. |
| **Checkout user list is built-in roles** | **Checked out to (user)** and repair **Assignee** list **Administrator**, **Inventory manager**, **Scanner**, and **External repairer** only. | Use **Guest** (name, email, company) for someone on a custom role, or give them a built-in role. |
| **No soft-disable user flag** | Offboarding is delete-oriented today; there is no “disabled but retained login” switch. | Delete leavers promptly; plan admin succession. History retains actor identity. [[Account-lifecycle]] |
| **Email verification not used for access** | Access is role-gated, not “must click mail link.” | Fine for isolated LEMP; still treat mailbox compromise via IdP as an SSO risk. |

---

## Files, privacy, and audit

| Limitation | What it means for you | Workaround / plan |
|------------|----------------------|-------------------|
| **No per-file ACLs** | Any user with an app role can search/download/thumbnail attachments according to product rules — not per-file ownership. | Do not store highly sensitive HR/legal docs here; use org file policy. [[Data-privacy-and-retention]] · [[Security-hardening]] |
| **History is append-only** | Nobody can edit or delete History rows for compliance/trust. | Correct mistakes with new changes, not by rewriting the past. |
| **Audit log growth** | `audit_logs` accumulate over time as assets change. | Plan DB size and retention with IT; do not grant app DB users DELETE on audit tables if you follow hardening guidance. |
| **Backup sensitivity** | SQL dumps include password hashes and operational data. Admin → Storage restore replaces that data, including sessions, so people must sign in again; older backups are CLI-only. | Protect backup disks; run restore drills. [[Disaster-recovery]] · [[Admin-Storage-UI]] |

---

## Stock, guests, and preview modules

| Limitation | What it means for you | Workaround / plan |
|------------|----------------------|-------------------|
| **Guest stock QR risk** | A live token URL lets someone adjust that stock item without login (rate-limited). | Print only in controlled stores; revoke unused tokens; set `STOCK_GUEST_ENABLED=false` if unused. [[Module-Stock-consumables]] |
| **Preview modules hidden until enabled** | Connections, RU visualiser, labels, stock, etc. stay hidden until an administrator enables them (own account on Profile; other users on their role). The role also needs the matching permission before those screens save. | Stage deliberately after core scan → Compare habit sticks. [[Preview-features]] |
| **Rigging and other modules** | Some shipped capabilities are lightly documented in repo docs; wiki module pages carry staff SOPs. | Enable only when the org owns the process. [[Module-Rigging]] |

---

## Inventory freshness (process, not product)

| Limitation | What it means for you | Workaround / plan |
|------------|----------------------|-------------------|
| **No built-in “last verified” aging** | The product does not auto-flag stale assets by date. | Run cadence, champions, Compare, and housekeeping. [[Freshness-cadence]] · [[Why-daily-use-matters]] |
| **Single-tenant app** | One deployment is one organisation catalogue — not multi-company SaaS isolation. | Multi-site is a **location tree + process** model, not separate tenants. [[Multi-site-operations]] |

---

## Sizing context (not a handheld limit)

Server sizing guidance (~10k assets / ~20 concurrent users on a typical LAN host) is about the **server**, not barcode gun hardware. Handheld choice is separate: [[Barcode-and-scanning-hardware]] · [[Hardware-sizing]].

---

## Related

* [[FAQ]]
* [[Roles-and-permissions]]
* [[CoPilot-MCP]]
* [[Phone-and-PWA-setup]]
* [[Security-hardening]]
* [[Support-and-escalation]]
