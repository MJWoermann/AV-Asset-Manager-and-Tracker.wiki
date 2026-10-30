# Stocktake playbook

**Who this is for:** Inventory managers, champions, and scanners running a real stocktake (warehouse, venue, or show return).

**What you will achieve:** Name lists correctly, open and close sessions cleanly, handle duplicates/racks/unknowns, and know when to export Compare.

Background: [[Quickstart-Scanner]], [[Reports-explained]], [[Parent-child-and-racks]].

---

## Roles on the day

| Role | Owns |
|------|------|
| Inventory manager / champion | Inventory + event list names, Compare, unknown-scan cleanup |
| Scanner | Scan session, honest unknowns, faults found on the floor |
| Admin / IT | Only if camera/HTTPS/login breaks |

---

## Before the walk (managers)

1. Confirm barcodes on kit match the identifier fields scanners will hit ([[Barcode-and-scanning-hardware]]).
2. Create or refresh the **inventory list** (expected kit for this scope).
3. Create an empty **event list** with a clear name.
4. Brief scanners: which lists, default location/status (if any), and who to call for unknowns.

### Naming lists

Use names people can read in six months:

- Inventory: `WH-A Bay 3 expected 2026-03`
- Event: `WH-A Bay 3 scanned 2026-03-15 am`

Avoid `test`, `list1`, or reusing last year’s event list without clearing it.

**Done when:** Both lists exist and scanners know the names before they open Scan.

![Lists page with Event and Inventory list types used for stocktakes](images/lists-overview.png)

Opening an inventory list shows the expected kit for that scope:

![Inventory list detail with searchable assets for a named stocktake](images/inventory-list-detail.png)

---

## During the session (scanners)

1. Open **Scan** → start session → choose **event list** (± **inventory list** for live feedback).
2. Optionally set **Location for next items** or **Status for next items** only if the manager briefed it. **— No change** leaves status alone.
3. Scan (or type) codes. Work stays online and saves as you go.
4. **Duplicate scan:** warning only — asset is already on the event list. Do not keep re-scanning “to be sure.”
5. **Rack / case (parent):** scanning the parent adds its **direct** children to the event list. In **Added this session** those rows are marked **Child**, and the message is **Added** the parent name **with** N **child asset(s).** Grandchildren stay off until you scan the asset that holds them. Spot-check the children; fix **Parent asset** later ([[Parent-child-and-racks]]).
6. **Unknown scan:** leave it. Photograph the label if useful and tell the champion. Do not create assets from memory on the floor.
7. Log obvious damage as a **Fault** on Maintenance when you find it ([[Maintenance-and-faults]]).
8. **Close the session** when the area is finished.

![Scan to event session: list selection, barcode entry, and missing-asset rows from the current session](images/scan-to-event.png)

**Done when:** Event list reflects what was seen; session closed; unknowns flagged to the lead.

---

## After the walk (managers)

1. Open **Reports → Compare** for the event list vs inventory list.
2. Triage buckets:

   | Bucket | Meaning | Typical action |
   |--------|---------|----------------|
   | Matched | Expected and scanned | Confirm location/status if session defaults applied |
   | Inventory only | Expected, not seen | Still out? Wrong aisle? Missing barcode? Lost? |
   | Scanned only | Seen, not on inventory list | Wrong inventory list? New kit? Mis-labelled? |

3. Export Compare (Excel, CSV, or PDF) when stakeholders need a record.
4. Clear or resolve **unknown scans** the same day ([[Reports-explained]]).
5. Update [[Asset-lifecycle-and-status]] values for kit that is damaged, on event, or lost — do not rely on chat alone.

**Done when:** Compare reviewed, unknowns owned, and any status/location fixes saved (History will show important changes).

---

## Special cases

### Partial / multi-day stocktakes

- Prefer one event list per day or shift, or a clearly named continuation list.
- Do not mix two unrelated warehouses into one event list.

### Consumable bins (kanban tags)

A kanban QR is not an asset barcode. Leave **Scan** for serialised kit. Scanning the tag on a tape bin or connector pack opens **Kanban stock update** and changes **On hand** for that stock item. It does not join the event list and it does not show up in **Reports → Compare**. Steps for the person counting, and for the manager afterwards: [[Module-Stock-consumables]].

### Hire / show returns

Use the show-specific flow in [[Hire-and-show-kit-prep]] (load-out scan, return Compare, faults on return).

### Multi-site

Keep lists and champions per site where possible ([[Multi-site-operations]]).

---

## Related

- [[Quickstart-Scanner]]
- [[Quickstart-Inventory-Manager]]
- [[Reports-explained]]
- [[Find-and-update-assets]]
- [[Parent-child-and-racks]]
- [[Module-Stock-consumables]]
- [[Hire-and-show-kit-prep]]
- [[Barcode-and-scanning-hardware]]
