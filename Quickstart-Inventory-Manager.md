# Quickstart: Inventory manager

**Who this is for:** People who own the catalogue — locations, item types, lists, imports, and Compare reports.

**What you will achieve:** Set up master data, load or tidy assets, prepare lists for a stocktake, and read a Compare report.

Core terms: [[Glossary]]. Role matrix: [[Roles-and-permissions]].

---

## Before you start

- An **admin** has created your account with the **inventory manager** role.
- You know the pilot scope (which site, aisle, or kit family).
- Identifier rules are agreed (which barcode field is primary) — see [[Barcode-and-scanning-hardware]] and [[Data-standards]] if that page exists in your wiki.

---

## Staff steps

### 1. Build the location tree

1. Open **Data → Locations**.
2. Create sites and rooms the way staff talk about places (Site → Level → Room → Rack). See [[Multi-site-operations]].
3. Avoid one flat dump of every shelf name with no hierarchy.

**Done when:** Scanners can pick the locations you care about during a scan session.

### 2. Define item types and field sets

1. Open **Data → Item types** (and field sets).
2. Create types that match how you buy and store gear (e.g. LX fixture, amp, road case, rack).
3. Attach **custom field sets** only for fields you will actually use (voltage, wattage, etc.).
4. For racks that need elevation drawing later, note the type can support the RU visualiser ([[Module-RU-visualiser]]).

**Done when:** New assets of each type show the right extra fields.

### 3. Load or clean assets

**Option A — import**

1. Clean identifiers in the spreadsheet first ([[Migration-from-spreadsheets]]).
2. Use **Import**: map columns → preview → process ([[Import-export-cookbook]]).
3. Prefer match keys: serial number, FMI AST#, MAC, RIG tag, TP barcode.

**Option B — manual / fix existing**

1. Open **Assets**, search, and fix blank barcodes, wrong parents, and status.
2. Use bulk actions for status or location when many rows share the same fix ([[Find-and-update-assets]]).

**Done when:** Pilot kit has a primary identifier filled and a sensible location/parent.

### 4. Prepare lists for the first stocktake

1. Create an **inventory list** (“what we expect”) for the pilot scope.
2. Create an empty **event list** (“what we scanned”) with a clear name and date.
3. Brief scanners on which lists to use ([[Stocktake-playbook]], [[Hire-and-show-kit-prep]]).

**Done when:** Lists exist before anyone opens Scan — not during the aisle walk.

### 5. Support the scan, then Compare

1. Be available for unknown barcodes and wrong list choices.
2. After the session closes, open **Reports → Compare**.
3. Read the three buckets: **Matched**, **Inventory only**, **Scanned only** ([[Reports-explained]]).
4. Export Excel/CSV/PDF if stakeholders need a copy.
5. Work the **unknown scans** queue the same day.

**Done when:** Compare is reviewed, unknowns have owners, and shadow spreadsheets for that scope have a retirement date.

### 6. Day-to-day hygiene

| Habit | Where |
|-------|--------|
| Find and fix kit | [[Find-and-update-assets]] |
| Faults and service | [[Maintenance-and-faults]] |
| Manuals and photos | [[Files-and-manuals]] |
| Labels / stock / wiring (later) | [[Preview-features]] |

Enable preview modules only after scan → compare is routine.

---

## Related

- [[Start-here]]
- [[Stocktake-playbook]]
- [[Import-export-cookbook]]
- [[Reports-explained]]
- [[Asset-lifecycle-and-status]]
- [[Parent-child-and-racks]]
- [[Migration-from-spreadsheets]]
- [[Roles-and-permissions]]
