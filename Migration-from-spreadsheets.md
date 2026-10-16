# Migration from spreadsheets

**Who this is for:** Inventory leads cutting over from Excel/Sheets into AV Asset Manager.

**What you will achieve:** Clean identifiers, map columns, preview/import safely, reconcile with Compare, run a dual-run period, and retire shadow sheets.

Technical import clicks: [[Import-export-cookbook]]. Org change context belongs with Freshness / ADKAR pages when published.

---

## Success looks like

Not “the file uploaded.” Success is:

1. Clean primary IDs on pilot kit  
2. One real stocktake + Compare  
3. Named owners for ongoing updates  
4. Shadow spreadsheet for that scope **retired** on a dated sunset  

---

## Phase 1 — Pre-clean the sheet

1. Pick a **pilot scope** (one bay, one case family, one hire pack) — not the whole company.  
2. Deduplicate rows that are the same physical item.  
3. Fill primary identifiers (AST#, TP barcode, serial, RIG, MAC) — blank IDs create chaos.  
4. Normalise status text to app values ([[Asset-lifecycle-and-status]]).  
5. Build location paths that match the tree you will create ([[Multi-site-operations]]).  
6. Mark parents for cases/racks before import ([[Parent-child-and-racks]]).  
7. Archive columns you will not maintain (old comments nobody trusts).

**Done when:** A human can scan ten random labels and find those values in the sheet.

---

## Phase 2 — Map and preview

1. Create locations, item types, and field sets in the app first ([[Quickstart-Inventory-Manager]]).  
2. Open **Import** → upload → map columns ([[Import-export-cookbook]]).  
3. Save the mapping.  
4. **Preview** create vs update counts and `matched_on` keys.  
5. Fix false matches in the sheet or mapping before processing.  
6. Process the pilot only.

**Done when:** Preview surprises are explained, and pilot assets exist with scannable IDs.

---

## Phase 3 — Reconcile with Compare

1. Build inventory + event lists for the pilot.  
2. Run a real scan session ([[Stocktake-playbook]]).  
3. **Reports → Compare** and triage gaps ([[Reports-explained]]).  
4. Fix barcodes, parents, and list membership until the Compare is explainable.  
5. Clear unknown scans.

**Done when:** Champions trust the Compare enough to stop “just checking the old sheet” for that scope.

---

## Phase 4 — Dual-run, then retire shadow sheets

| Period | Rule |
|--------|------|
| Soft launch | App is primary; sheet is read-only backup for a short, dated window |
| Cutover | Location/status updates happen **only** in the app for that scope |
| After cutover | Archive the sheet (read-only share); do not keep editing both forever |

Sponsor talking point: competing spreadsheets are how inventory goes stale within days of a show.

**Done when:** The pilot scope sheet is archived with a sunset date, and weekly tidy uses the app ([[Reports-explained]] unknowns + location checks).

---

## Expanding after the pilot

1. Next scope only when the previous Compare habit sticks.  
2. Re-check column maps after schema changes.  
3. Stage preview modules later ([[Preview-features]]) — not during the first import weekend.

---

## Related

- [[Import-export-cookbook]]
- [[Quickstart-Inventory-Manager]]
- [[Stocktake-playbook]]
- [[Reports-explained]]
- [[Barcode-and-scanning-hardware]]
- [[Asset-lifecycle-and-status]]
- [[Multi-site-operations]]
- [[Start-here]]
