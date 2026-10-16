# Champions and training

**Who this is for:** Sponsors and inventory leads building a peer-coach network and short role drills.

**What you will achieve:** Named champions, 15-minute drills, new-hire handoff, and “teach by doing one rack” practice — without a second product manual.

---

## Champion role

A **champion** is a peer coach others already ask for help — not necessarily an admin.

| They unblock… | They escalate… |
|---------------|----------------|
| Scan session start/continue | Camera / HTTPS → IT ([[Phone-and-PWA-setup]]) |
| Duplicate warnings, parent/child expand | Accounts / passwords / SSO → Admin |
| “Which list?” and Compare basics | Unknown-scan backlog ownership → Inventory lead |
| Where to log Maintenance | Server / backup issues → IT |

Name champions **before** training at scale. At least one per site or shift ([[RACI-and-success-criteria]]).

**Done when:** Every scanner on the pilot can name a champion without opening email.

---

## Early win (Desire)

Pick a **small, visible win** before org-wide training:

- One warehouse aisle, **or**
- One road-case family, **or**
- One hire package with clean barcodes

Leaders remove blockers: paid time for training, barcode cleanup, device trust, and permission to stop the old sheet after cutover ([[Organizational-change-ADKAR]]).

---

## Teach by doing one rack

Best drill for scanners (15–20 minutes on the floor):

1. Champion and trainee stand at one **rack or road case** with known children ([[Parent-child-and-racks]]).
2. Open **Scan** — event list ready; inventory list optional ([[Stocktake-playbook]]).
3. Scan the parent — confirm children come along when expected.
4. Deliberately re-scan once — heed the **duplicate** warning (no double-insert).
5. If a bad/unknown code appears — leave it as [[Glossary|unknown scan]]; do **not** invent an asset on the floor.
6. Same day: inventory lead (or champion with manager) opens [[Reports-explained|Compare]] and walks matched / inventory-only / scanned-only.

Prefer [[Training-sandbox]] for Dispose/delete and messy experiments — never train destructive actions on live production kit.

---

## 15-minute role drills

### Scanners

| Mins | Focus |
|------|--------|
| 0–3 | Why we’re here; online-only; who to ask |
| 3–6 | Find an asset; open Details |
| 6–12 | Guided scan (duplicate, parent/child, unknown) |
| 12–15 | When to add Maintenance; next live stocktake date |

Full 30-minute agenda: [[Organizational-change-ADKAR]].

Day-one path: [[Quickstart-Scanner]], [[Phone-and-PWA-setup]].

### Inventory managers (condensed)

| Mins | Focus |
|------|--------|
| 0–5 | Record of truth; data gates ([[Data-standards]]) |
| 5–10 | Locations, types, identifier strategy |
| 10–13 | Inventory vs event lists; prepare both |
| 13–15 | Compare + unknown-scan follow-up pointer |

Deeper 60-minute agenda: [[Organizational-change-ADKAR]]. Quickstart: [[Quickstart-Inventory-Manager]].

### Admins (pointer drill)

- Create user + assign role; password rules ([[Roles-and-permissions]]).
- When to point staff at Storage / SSO / TLS pages (self-host section).
- Guest stock QR policy **if** stock preview is enabled — treat tokens like physical keys ([[Preview-features]]).

Quickstart: [[Quickstart-Admin]].

---

## New-hire checklist (hand to champion)

Copy into your LMS / SharePoint if needed. Detail: [[Onboarding-checklist]].

- [ ] Account created (no self-signup); role assigned
- [ ] Sign-in works (password or SSO after account exists)
- [ ] Optional: Add to Home Screen / PWA ([[Phone-and-PWA-setup]])
- [ ] Find one asset by barcode / AST# / serial
- [ ] Role drill completed (scanner **or** manager **or** admin)
- [ ] Knows champion name and unknown-scan rule
- [ ] First supervised live task scheduled (scan aisle **or** tidy unknowns **or** create a list)

---

## Training sequence (org scale)

1. **Demo** — sponsor or inventory lead: catalogue → scan → Compare on a projector.
2. **Guided practice** — non-critical or sandbox data; champion present ([[Training-sandbox]]).
3. **Supervised first live stocktake** — real aisle/case family; Compare reviewed the same day.

Gate Knowledge sessions on dirty data — see data readiness in [[Organizational-change-ADKAR]].

---

## Related

- [[Onboarding-checklist]]
- [[Training-sandbox]]
- [[Organizational-change-ADKAR]]
- [[Quickstart-Scanner]]
- [[Quickstart-Inventory-Manager]]
- [[Stocktake-playbook]]
- [[Freshness-cadence]]
- [[RACI-and-success-criteria]]
