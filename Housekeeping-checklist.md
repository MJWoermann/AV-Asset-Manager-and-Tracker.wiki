# Housekeeping checklist

**Who this is for:** Inventory leads and managers running weekly/monthly tidy rituals.

**What you will achieve:** A printable checklist for unknowns, orphans, wrong parents, dead locations, unused lists, and file clutter — so Compare stays usable.

Copy into Confluence/SharePoint or print for the ops desk. Cadence owners: [[Freshness-cadence]]. RACI: [[RACI-and-success-criteria]].

---

## Before you start

- [ ] You have **inventory manager** or **admin** access for list/location/file cleanup
- [ ] Weekly or monthly slot is on the calendar (don’t wait for “when we have time”)
- [ ] Unknown-scan and tidy **owners** are named

---

## 1. Unknown scans

- [ ] Open **Reports → Unknown scans**
- [ ] Triage each aged item: match to existing asset (fix label/ID) **or** create asset properly **or** discard junk codes with a note
- [ ] Do **not** invent assets on the floor during the next stocktake — park unknowns, clear here
- [ ] Export or note blockers (bad printer batch, wrong field strategy) for [[Data-standards]]

**Done when:** Backlog age is under your org’s threshold (e.g. nothing older than one week without an owner comment).

---

## 2. Orphans and wrong parents

- [ ] Find children with missing/wrong parents after moves ([[Parent-child-and-racks]])
- [ ] Fix rack/case membership so a parent scan still means the right kit
- [ ] Confirm location inheritance still matches how gear is stored
- [ ] Spot-check one touring rack: front/rear children make sense if RU is enabled

**Done when:** No known “ghost children” on critical racks used in stocktakes.

---

## 3. Locations

- [ ] Walk the location tree for **dead** nodes (no assets, no future use) — archive/remove per your process
- [ ] Merge duplicates that confuse scanners (“Store A” vs “Store-A”)
- [ ] Confirm names still match aisle/bay language staff use
- [ ] Assets in “wrong room” from the weekly tidy get corrected in **Details**

**Done when:** Active sites have a clean tree scanners recognize.

---

## 4. Lists

- [ ] Inventory lists still represent **expected** kit for their scope
- [ ] Stale event lists from old stocktakes aren’t reused as expected by mistake
- [ ] Unused or abandoned lists are archived/stopped so people don’t pick the wrong one in Scan
- [ ] Next stocktake has inventory + empty event lists prepared in advance ([[Stocktake-playbook]])

**Done when:** Scanners can pick the right lists without a Slack thread.

---

## 5. Status and identifiers

- [ ] Assets missing primary identifier (per [[Data-standards]]) are queued for labeling/import fix
- [ ] Disposed/Lost kit isn’t still “Available” in active bays
- [ ] Long-open Maintenance items have an owner or status that matches reality ([[Maintenance-and-faults]])
- [ ] Prefer Disposed/Lost + History over delete unless true duplicate ([[Asset-lifecycle-and-status]])

---

## 6. Files and manuals

- [ ] Central **Files** library: remove obvious clutter and broken links ([[Files-and-manuals]])
- [ ] Huge one-off dumps from import projects aren’t left as the only “docs”
- [ ] Sensitive PDFs: remember there are **no per-file ACLs** — don’t attach what shouldn’t be broadly visible ([[Known-limitations]])

---

## 7. Optional modules (if enabled)

- [ ] Guest stock QR tokens still appropriate — revoke/rotate if labels walked out of the store ([[Module-Stock-consumables]])
- [ ] Connection/RU/label experiments aren’t blocking core scan → Compare habit
- [ ] Preview features still match sponsor staging decisions ([[Preview-features]])

---

## Manager sign-off (monthly)

| Check | Owner | Date |
|-------|-------|------|
| Unknown backlog reviewed | | |
| Spot Compare on critical list done | | |
| Orphans / parents spot-check | | |
| Location tree tidy | | |
| Shadow spreadsheet still retired for scope | | |

Sponsor reviews health signals with other ops KPIs ([[Why-daily-use-matters]]).

---

## Related

- [[Freshness-cadence]]
- [[Reports-explained]]
- [[Data-standards]]
- [[Parent-child-and-racks]]
- [[Files-and-manuals]]
- [[Stocktake-playbook]]
- [[RACI-and-success-criteria]]
