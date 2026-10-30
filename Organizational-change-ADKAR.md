# Organizational change (ADKAR)

**Who this is for:** Sponsors, inventory leads, and warehouse managers rolling out AV Asset Manager.

**What you will achieve:** People-and-process adoption — Awareness through Reinforcement — so inventory stays accurate after day one. Technical go-live alone is not adoption.

Day-to-day click paths: role Quickstarts and playbooks. Success criteria and full RACI: [[RACI-and-success-criteria]]. Combined IT + ops gate: [[Go-live-checklist]].

---

## Prerequisites (IT — not this page)

Point systems team at the Self-host wiki section. This page is **not** a server install manual.

| Need | Wiki page (when published) |
|------|----------------------------|
| LEMP / Nginx / upgrades | [[Deploy-Ubuntu-Nginx]], [[Upgrades-and-updates]] |
| HTTPS for phone camera | [[Self-signed-TLS-and-device-trust]], [[Phone-and-PWA-setup]] |
| Optional Google / Microsoft login | [[SSO-Google-and-Microsoft]] |
| Hardening and backup | [[Security-hardening]], [[Backup-and-storage]] |
| Host sizing | [[Hardware-sizing]] |

**Facts sponsors and IT should share**

- Online-only PWA: installable shortcut; scanning and saving need network ([[Known-limitations]]).
- Mobile camera scan requires **HTTPS**.
- **No self-registration.** Admins create accounts and assign roles.
- Optional SSO signs in **existing** users only — no auto-provisioning.

---

## Why ADKAR here

| Stage | Focus for this product |
|-------|------------------------|
| **Awareness** | Why shared catalogue + scan beats spreadsheet drift |
| **Desire** | WIIFM per role; champions; early win; record of truth |
| **Knowledge** | Role training after data readiness |
| **Ability** | Pilot → soft launch → cutover → hypercare |
| **Reinforcement** | Cadence, metrics, retire shadow sheets, celebrate clean Compares |

Glossary: [[Glossary]] (**asset**, **inventory list**, **event list**, **scan session**, **History**).

---

## 1. Awareness

### Why the change

Without a shared system:

- Kit goes missing between venues, trucks, and stores.
- Spreadsheets diverge within days of a show or hire.
- Stocktakes take too long and still leave inventory-only / scanned-only gaps unexplained.

AV Asset Manager gives one catalogue, barcode-driven stocktakes, and an immutable **History** trail so changes are visible and trusted.

### Copy-ready: all-staff email / Slack

```text
Subject: We’re moving stocktakes and asset locations into AV Asset Manager

From [date], [warehouse / venue / team] will use AV Asset Manager as the shared
record for kit location and stocktakes.

Why: fewer lost items, faster stocktakes, and one place to look instead of
competing spreadsheets.

What you need to do:
- Wait for your account (an admin will create it — there is no self-signup).
- Attend the short training for your role (invite follows).
- After cutover, update location/status in the app when kit moves — not only in chat.

Questions: [champion name] or [inventory lead]. IT issues: [IT contact].
```

### Copy-ready: manager talking points (2-minute standup)

1. Spreadsheet stocktakes and “whoever last touched it” tracking cost time and lost kit.
2. AV Asset Manager is our shared catalogue + barcode stocktake tool. Phone install is fine; you still need network and HTTPS for the camera.
3. Accounts are created by admins. Built-in roles: scanners run sessions; managers own lists, import, and Compare; administrators own users and settings; external repairers only see assigned repairs. Custom roles are allowed ([[Roles-and-permissions]]).
4. After cutover, this app is the record of truth for location and status. Chat is for coordination, not the master list.
5. Champions: [names]. First live stocktake: [date / aisle / case family].

### Awareness FAQ

| Question | Answer |
|----------|--------|
| Does it work offline? | No. Online-only. PWA is an installable shell; scans and saves need connectivity. |
| Why HTTPS on phones? | Browser camera needs a secure context. IT provides TLS (public cert or trusted private CA). |
| Who gets which role? | See [[Roles-and-permissions]]. |
| Can I sign up myself? | No. Admin creates the account. SSO only works after that. |
| Can we edit History? | No. Append-only for trust and compliance. |

---

## 2. Desire

### What’s in it for each role (WIIFM)

| Role | Benefit |
|------|---------|
| **Scanner** | Faster aisle walks; duplicate-scan warnings; rack scans can expand children; less “is this on the list?” guesswork |
| **Inventory manager** | Import/export, Compare (matched / inventory-only / scanned-only), bulk updates, clear unknown-scan follow-up |
| **Admin** | Controlled access, optional SSO for existing users, storage/backup hooks, export column policy |

### Champion network and early wins

- Name **champions** before training at scale ([[Champions-and-training]]).
- Pick a **small, visible win**: one aisle, one road-case family, or one hire package with clean barcodes.
- Leaders remove blockers: paid training time, barcode cleanup, device HTTPS trust, permission to stop the old sheet after cutover.

### Record of truth

After cutover for the pilot scope, **AV Asset Manager is the system of record** for location and status. Parallel spreadsheets for that scope are temporary crutches during soft launch only — then retire them (Reinforcement).

---

## 3. Data readiness (before training at scale)

Training on dirty data burns trust. Gate large Knowledge sessions until this is green for pilot scope.

| Gate | Ready when… |
|------|-------------|
| **Location tree** | Sites / rooms / stores exist and match how staff talk about places |
| **Item types & field sets** | Types cover pilot kit; custom fields only where you will use them |
| **Identifier strategy** | Primary scan targets filled and consistent ([[Data-standards]]) |
| **Import / cutover** | Columns mapped; test import succeeded; duplicates and blank IDs cleaned ([[Migration-from-spreadsheets]]) |
| **Lists for first stocktake** | One inventory list (expected) and one empty event list prepared |
| **Optional modules** | Labels, stock, connections, RU, rigging **off** until core scan → Compare habit sticks |

---

## 4. Knowledge (train)

Use Quickstarts as the curriculum; this section is sequencing, not a second manual.

### Role-based curricula

**All users:** Sign-in → Dashboard → Find an asset → optional PWA ([[Onboarding-checklist]]).

**Scanners:** Scan session, duplicate warn, parent/child, unknown scans, Maintenance ([[Quickstart-Scanner]], [[Stocktake-playbook]]).

**Inventory managers:** Locations/types/fields, lists, import/export, Compare, bulk updates, unknown follow-up ([[Quickstart-Inventory-Manager]]).

**Admins:** Users/roles/offboarding; Storage/SSO pointers; guest stock QR policy if enabled ([[Quickstart-Admin]]).

### Suggested training sequence

1. **Demo** — catalogue → scan → Compare on a projector.
2. **Guided practice** — sandbox or non-critical data; champion present ([[Training-sandbox]]).
3. **Supervised first live stocktake** — real aisle/case family; Compare reviewed the same day.

### Agenda — scanners (30 minutes)

| Mins | Topic |
|------|--------|
| 0–5 | Why we’re here; HTTPS / online-only; who to ask |
| 5–10 | Find an asset; open Details |
| 10–20 | Guided scan session (duplicate, parent/child, unknown) |
| 20–25 | When to add Maintenance |
| 25–30 | Practice + Q&A; next live stocktake date |

### Agenda — inventory managers (60 minutes)

| Mins | Topic |
|------|--------|
| 0–10 | Record of truth; data gates |
| 10–25 | Locations, types, field sets; identifier strategy |
| 25–40 | Lists, import/export; prepare inventory + event lists |
| 40–50 | Compare report; unknown-scan follow-up |
| 50–55 | Bulk updates; what scanners do on the floor |
| 55–60 | Cadence; Q&A |

---

## 5. Ability (roll out)

Align with [[Start-here]] / day-one path.

| Phase | Goal | Exit gate |
|-------|------|-----------|
| **1. Pilot** | One site/team; clean IDs; champions trained | Successful scan + Compare on pilot kit; unknowns triaged |
| **2. Soft launch** | Parallel with old process briefly if needed | Scanners prefer the app; inventory lead trusts Compare |
| **3. Cutover** | Stocktakes and day-to-day edits live in the app | Shadow spreadsheet for that scope **retired**; owners named |
| **4. Hypercare** | Champions on-call for first events / shows | FAQ and blockers logged; unknown backlog under control |

### Practical Ability gates

- Phones/tablets use HTTPS and can open the camera scanner.
- Barcode values match identifier fields the scan path targets.
- Inventory + event lists prepared **before** the first real session.
- At least one admin available for accounts during hypercare.

Use [[Go-live-checklist]] as the single gate document.

---

## 6. Reinforcement (prevent stale data)

Adoption fails quietly when locations drift and nobody owns tidy-up. See [[Freshness-cadence]] and [[Why-daily-use-matters]].

### Ownership

| Trigger | Who updates |
|---------|-------------|
| Kit moved between sites / stores | Scanner or location owner — Details |
| Repair / service | Person logging work — Maintenance |
| Hire-out / return | Inventory lead or hire owner |
| Unknown scan after stocktake | Inventory lead clears or creates the asset |

### Cadence (summary)

- **Weekly:** location/status tidy; skim unknown-scan backlog.
- **Monthly:** spot-check stocktake on a critical list; review Compare gaps.
- **Post-show / post-event:** Compare before kit is declared “home.”

### Recognition and accountability

- Celebrate **clean Compares** and closed unknown-scan queues.
- After cutover, shut down spreadsheet shadow systems for that scope (archive — don’t “keep both forever”).
- Sponsor reviews metrics with other ops KPIs.

### Admin hygiene

- Offboard leavers promptly; review roles quarterly.
- Backup awareness: IT owns mechanism; sponsor confirms recovery expectations exist.

### 30 / 60 / 90 day checklist

**By day 30**

- [ ] Pilot stocktake completed with Compare reviewed
- [ ] Champions active; FAQ from hypercare documented
- [ ] Weekly tidy owner named
- [ ] Unknown-scan queue assigned

**By day 60**

- [ ] Soft launch complete for agreed scope; cutover date set or done
- [ ] Shadow spreadsheet retired or dated sunset
- [ ] Monthly spot-check on calendar
- [ ] Optional modules still deferred unless deliberately staged

**By day 90**

- [ ] Cutover reinforced; metrics reviewed with sponsor
- [ ] Role review and offboarding check done
- [ ] Next expansion scope agreed with data-readiness gate
- [ ] Decision recorded on labels / stock / other preview features

---

## 7. Communication appendix

### Launch email

```text
Subject: AV Asset Manager — go-live for [scope]

We are live for [warehouse aisle / team / venue] from [date].

Your role: [scanner / inventory manager / admin]
Sign-in: [URL]
Help on the floor: [champion]
How-to: wiki Quickstart for your role, or ask your champion.

Remember: update location and status in the app when kit moves.
```

### Reminder (soft launch → cutover)

```text
Subject: Reminder — [scope] cutover [date]

From [date], AV Asset Manager is the record of truth for location and status
for [scope]. Please stop updating the old spreadsheet for that kit.

Still blocked? Tell [champion] today so we can fix barcodes, access, or lists
before cutover.
```

### Hypercare Slack / Teams snippet

```text
Hypercare this week for AV Asset Manager ([scope]).
Camera/HTTPS issues → [IT]
Scan / list / Compare questions → [champion]
Account access → [admin]
Unknown codes after a session → don’t invent assets; leave as unknown scan
and flag [inventory lead].
```

### One-pager: “How we use AV Asset Manager here”

| We… | By… |
|-----|-----|
| Create accounts | Admins only (no self-signup; SSO only for existing users) |
| Run stocktakes | Scanners via Scan → event list; managers prepare inventory lists |
| Judge the stocktake | Reports → Compare (matched / inventory-only / scanned-only) |
| Update after moves | Details (location/status) in the app the same day |
| Log faults | Maintenance on the asset |
| Trust the past | History is read-only |
| Add fancy modules later | Only when core habit is solid |

Staff-facing upgrade notes later: [[Communicating-upgrades]].

---

## Related

- [[RACI-and-success-criteria]]
- [[Go-live-checklist]]
- [[Champions-and-training]]
- [[Freshness-cadence]]
- [[Data-standards]]
- [[Training-sandbox]]
- [[Why-daily-use-matters]]
- [[Start-here]]
