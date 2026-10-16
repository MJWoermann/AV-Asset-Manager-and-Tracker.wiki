# Training sandbox

**Who this is for:** Inventory leads, champions, and IT who need a safe place to drill without damaging production catalogue or audit trust.

**What you will achieve:** A clear recommendation for a non-prod instance, what seed data to copy, and hard rules — especially never training Dispose/delete on live production.

---

## Why a sandbox

Production holds the record of truth after cutover. Training on live kit risks:

- Accidental **Dispose** / **delete** of real assets
- Polluting lists used for real Compares
- Confusing History with practice edits
- Burning trust when “training” data looks like missing kit

Prefer a **separate non-production instance** (same app, different database/URL) for drills. If you only have one server, restrict training to a clearly named **practice location + practice lists** and forbid destructive actions — still weaker than a true sandbox.

---

## IT steps — stand up non-prod

1. Deploy a second instance (or restore a backup into a non-prod host) using your normal deploy path ([[Deploy-Ubuntu-Nginx]]).
2. Use a distinct URL (e.g. `assets-training.example.com`) and make it obvious in the browser title/bookmark name.
3. Apply the same HTTPS rules if you will practice **camera** scan ([[Self-signed-TLS-and-device-trust]]).
4. Create training users with the same roles you use in prod ([[Roles-and-permissions]]).
5. Do **not** point production backups’ only copy at training in a way that overwrites prod — restore drills belong in [[Disaster-recovery]].

**Done when:** Trainees can sign in to training without touching the production URL by habit.

---

## Ops steps — seed data

Copy or recreate a **small, realistic** slice — not the entire warehouse unless you need scale testing.

| Include | Why |
|---------|-----|
| One site → room → bay branch | Location picker practice |
| A few item types + field sets | Forms look real |
| 20–50 assets with clean primary IDs | Scan practice that hits indexes |
| One parent rack/case with children | Parent/child expand drill ([[Parent-child-and-racks]]) |
| One inventory list + empty event list | Stocktake → Compare path |
| A couple of deliberate “bad” barcodes | Unknown-scan practice |

| Avoid / strip | Why |
|---------------|-----|
| Real guest stock QR tokens | Tokens are like keys ([[Module-Stock-consumables]]) |
| Production-only secrets in `.env` pasted into wiki or chat | Security |
| Full hire history you don’t want practiced on | Noise and privacy |
| Enabling every preview module on day one | Core habit first ([[Preview-features]]) |

After refresh from prod backup: change obvious labels (“TRAINING”) on the Dashboard message or location names if you can, so nobody mistakes it for live.

---

## Hard rules for trainers

1. **Never** run Dispose / hard-delete drills on **production**.
2. Unknown scan rule is the same everywhere: park unknowns — don’t invent assets on the floor.
3. After sandbox Compare practice, don’t export sandbox reports into production decision-making without re-running on live data.
4. When hypercare starts, switch supervised **first live stocktake** to production with champion on the floor ([[Champions-and-training]]).
5. Reset sandbox periodically so abandoned training lists don’t become folklore.

---

## Suggested drill script (sandbox)

1. Sign in → find asset by barcode ([[Onboarding-checklist]]).
2. Scan session: duplicate warning, parent scan, one unknown ([[Stocktake-playbook]]).
3. Manager: Compare three buckets ([[Reports-explained]]).
4. Optional **only in sandbox:** Dispose a training asset / delete a duplicate — show History vs delete consequences ([[Asset-lifecycle-and-status]]).
5. Log Maintenance + attach a small file ([[Maintenance-and-faults]]).

**Done when:** Every pilot scanner completed the script in sandbox (or practice lists) before the first live stocktake.

---

## Staff vs IT reminder

| Staff / champions | IT |
|-------------------|----|
| Run drills; keep production sacred | Provide URL, TLS, refresh cadence |
| Escalate if someone bookmarked prod by mistake | Separate DB/backups; no shared “practice deletes” on prod |

---

## Related

- [[Champions-and-training]]
- [[Onboarding-checklist]]
- [[Go-live-checklist]]
- [[Organizational-change-ADKAR]]
- [[Asset-lifecycle-and-status]]
- [[Stocktake-playbook]]
- [[Disaster-recovery]]
