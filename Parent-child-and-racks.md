# Parent / child and racks

**Who this is for:** Inventory managers modelling kits, road cases, and racks; scanners who see “added with N children” on Scan.

**What you will achieve:** Know when to use parents, how scanning expands children, what happens to location/status, and how to find orphans after moves.

Related: [[Module-RU-visualiser]], [[Stocktake-playbook]], [[Find-and-update-assets]].

---

## When to use a parent

Use a **parent** asset when gear travels or stores as a unit:

| Good parents | Usually leave flat |
|--------------|--------------------|
| Touring rack frames | Individual shelf items that never travel together |
| Road cases with fixed contents | Loose cables counted as consumables ([[Module-Stock-consumables]]) |
| Kit bundles that always ship together | One-off temporary piles on a trolley |

Children belong to **one** parent. Prefer deep enough structure to match scanning habits — not a 10-level tree nobody maintains.

---

## Location expectations

- Children **usually inherit** the parent’s location for day-to-day truth.
- When the whole case/rack moves, update the **parent** (or use a scan session default location on the parent).
- Session location updates apply to scanned assets that are **not** already children (`parent_id` empty) — children follow the parent model rather than getting independent session location writes.
- Session **status**, when set, can apply to the scanned asset **and its children**.

**Done when:** Opening any child does not show a contradictory abandoned location from last year.

---

## Scanning behaviour

On Scan, when a code matches a container/parent (or an asset that has children):

1. The parent is added to the event list.  
2. **Children are expanded** onto the same event list (marked as child expand in the session).  
3. Re-scanning warns on duplicates — it does not double-insert.  
4. Message text confirms when child assets were included.

**Done when:** Spot-check that the children on the list match what is physically in the case.

If children are wrong, fix the parent links **before** the next stocktake — Compare cannot invent hierarchy.

---

## Modelling racks

1. Create the rack as the parent (item type that supports rack workflows if you use RU).  
2. Assign devices as children.  
3. Optionally place RU front/rear ([[Module-RU-visualiser]]).  
4. Put a barcode on the rack that maps to the parent’s primary identifier ([[Barcode-and-scanning-hardware]]).  
5. Teach scanners: “scan the rack, then spot-check — don’t only scan one amp inside.”

---

## Finding orphans after moves

Orphans = children whose parent was cleared, deleted, or never set after an import.

### Manager checklist

1. Filter/search for assets that should be in cases but have no parent.  
2. After imports, run a “parents missing” pass ([[Import-export-cookbook]], [[Migration-from-spreadsheets]]).  
3. After a rack rebuild, re-link children the same day.  
4. Use bulk parent assignment when a whole shelf of cards belongs to one frame.  
5. Include orphan review in housekeeping (see Freshness pages when published).

**Done when:** Every touring case either has complete children or is documented as an empty shell.

---

## Related

- [[Stocktake-playbook]]
- [[Module-RU-visualiser]]
- [[Find-and-update-assets]]
- [[Asset-lifecycle-and-status]]
- [[Hire-and-show-kit-prep]]
- [[Reports-explained]]
