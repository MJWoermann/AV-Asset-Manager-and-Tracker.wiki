# Support and escalation

**Who this is for:** scanners, champions, inventory leads, and IT when something blocks work.  
**What you will achieve:** know who to ask first, what to put in a ticket, and when to use GitHub versus your internal helpdesk.

This wiki is the staff knowledge base. It is not a live support queue.

---

## Escalation path

| Level | Who | Handles |
|-------|-----|---------|
| **L1 — Champion** | Named peer coach per site/shift | Scan session setup, “which list?”, duplicate warnings, finding assets, basic Maintenance, pointing at the right wiki page |
| **L2 — Inventory lead** | Catalogue owner | Unknown-scan backlog, import/Compare interpretation, locations/types/lists, bulk cleanup |
| **L2 — Admin / IT** | App admin + systems team | Accounts/roles/SSO, HTTPS/camera trust, Storage/backup, cron/queue, upgrades, 403/login failures |
| **L3 — Product tracker** | GitHub issues (if your org uses the public repo) | Suspected product bugs, feature requests — after L1/L2 ruled out config and process |

**Rule of thumb:** floor process → champion → inventory lead. Access or “page loads but camera dead” → admin/IT. Product defect with repro → GitHub (or your internal engineering channel).

Fill champion and IT names into your local launch note (see [[Organizational-change-ADKAR]] / [[Go-live-checklist]]).

---

## What to capture in a ticket

Include as many of these as you can — missing fields cause bounce-backs.

| Field | Example |
|-------|---------|
| **Who** | Name, role (scanner / inventory manager / admin) |
| **When** | Date/time and timezone |
| **URL** | Exact address in the browser (http vs https matters) |
| **Device** | Phone/tablet/desktop; OS and browser (or PWA) |
| **What you expected** | e.g. “camera opens to scan” |
| **What happened** | e.g. “black box / permission denied / 403” |
| **Barcode tried** | Value on the label and which field it should match (AST#, serial, …) |
| **List / session** | Inventory list name, event list name |
| **Screenshot** | Full screen including address bar if possible |
| **Recent change** | New phone, cert renewal, import, role change |

**Staff:** never paste passwords, SSO secrets, or full `.env` contents into tickets or chat.

---

## Common handoffs (so you escalate once)

| Symptom | First stop | Deep page |
|---------|------------|-----------|
| Camera blank | IT (HTTPS / device trust) | [[Phone-and-PWA-setup]] · [[Self-signed-TLS-and-device-trust]] |
| 403 after login | Admin (assign role) | [[Roles-and-permissions]] |
| SSO button missing / fails | Admin + IT | [[SSO-Google-and-Microsoft]] |
| Duplicate scan warning | Champion (expected behaviour) | [[FAQ]] · [[Stocktake-playbook]] |
| Unknown codes after stocktake | Inventory lead | [[Reports-explained]] |
| Import match failures | Inventory lead | [[Import-export-cookbook]] |
| Backup / restore | IT only | [[Backup-and-storage]] · [[Disaster-recovery]] |

More answers: [[FAQ]] · [[Troubleshooting]] · [[Known-limitations]].

---

## Internal helpdesk vs GitHub

| Use your **internal** path when… | Use **GitHub issues** when… |
|----------------------------------|-----------------------------|
| Accounts, roles, certs, Wi‑Fi, “how do we do stocktake here” | Behaviour looks wrong after config is correct |
| Policy (guest QR, who may delete assets) | You have a minimal repro on a current version |
| Urgency for a live show/warehouse | You can share non-secret screenshots and steps |

Public repository and issues: [AV-Asset-Manager-and-Tracker](https://github.com/MJWoermann/AV-Asset-Manager-and-Tracker).

If your organisation forks privately, use **your** issue tracker instead of the public one.

---

## Related

* [[FAQ]]
* [[Known-limitations]]
* [[Troubleshooting]]
* [[Champions-and-training]]
* [[Wiki-maintenance]]
