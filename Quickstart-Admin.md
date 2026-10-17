# Quickstart: Admin

**Who this is for:** Admins who create users, assign roles, and decide when optional (preview) modules are safe to turn on. Deep server install lives under Self-host pages (Deploy, TLS, SSO, Storage).

**What you will achieve:** Create role-ready accounts, know which Admin screens matter day one, and stage preview features without breaking scanners.

Roles: [[Roles-and-permissions]]. Terms: [[Glossary]].

---

## Staff steps (in the app)

### 1. Create users and assign roles

![Admin users](images/admin-users-desktop.png)



1. Sign in as an admin.
2. Create each person with **exactly one** appropriate role: **admin**, **inventory manager**, or **scanner**.
3. Give a temporary password that meets complexity rules (8+ characters, uppercase, number or symbol), or confirm SSO is configured for existing users only.
4. Tell them the HTTPS URL and who their champion is.

**Done when:** Every active user can sign in without a roleless **403**.

Assign **departments** on the user form when your org uses multi-department isolation (Admin → Departments).

There is **no self-registration** for production orgs. Optional **Google** / **Microsoft** sign-in only works for accounts you already created — SSO does not auto-provision new people.

### 2. Storage and backup awareness

1. Open **Admin → Storage** (or equivalent Storage UI).
2. Confirm where attachments live and that backups are scheduled or runnable.
3. Know who owns restore drills (IT) vs who confirms RTO expectations (sponsor).

Day-to-day ops detail belongs on Self-host pages such as Backup-and-storage and Admin-Storage-UI when those are published. You only need to know Storage exists and that restore is a controlled IT procedure.

**Done when:** You can name where files live and when the last backup ran (or who to ask).

### 3. Export columns (optional day one)

Under Admin export-column settings, choose which fields appear on spreadsheet exports so managers get consistent columns for finance or hire paperwork.

### 4. When to enable preview features

Preview modules are **per user** under **Profile → Developer features** (admins can change others’ flags depending on your process). Until enabled, related menus and asset tabs stay hidden.

| Feature | Enable when… | Risks / notes |
|---------|--------------|---------------|
| Label generator | Core catalogue is clean; you need shelf/bag tags | Print layout maintenance |
| Stock / consumables | You will count consumables weekly | **Guest QR** is like a physical key — see [[Module-Stock-consumables]] |
| Asset connections | You will maintain port/cable docs | Stale wiring diagrams mislead techs |
| RU visualiser | Touring racks need elevations | Needs parent/child + RU data |
| Email integration | Helpdesk → asset workflow is designed | Needs mail/cron health |
| Rigging | You run structural/rig events | Do **not** enable on warehouse-only installs — [[Module-Rigging]] |

Policy overview: [[Preview-features]]. Prefer staging one module after scan → compare is a habit.

**Done when:** Only named users have the flags they need; scanners are not flooded with unused tabs.

### 5. Unblock go-live for phones

Scanners need HTTPS and trusted certificates for the camera. Point IT at Self-host TLS / MDM pages; give staff [[Phone-and-PWA-setup]].

**Done when:** One real phone can open Scan and use the camera on warehouse Wi‑Fi.

---

## IT steps (separate — do not mix with floor training)

- Deploy host, TLS, firewall, cron/queue, SSO, email, hardening — Self-host section of this wiki.
- Create accounts before SSO testing.
- Offboard leavers by deleting accounts when policy requires (there is no soft-disable today); admins cannot be deleted — see Account-lifecycle when published.

---

## Related

- [[Roles-and-permissions]]
- [[Phone-and-PWA-setup]]
- [[Preview-features]]
- [[Start-here]]
- [[FAQ]]
- [[Known-limitations]]
