# Import / export cookbook

**Who this is for:** Inventory managers loading or syncing assets from spreadsheets; admins configuring export columns.

**What you will achieve:** Map columns, choose match keys, preview safely, and re-map after schema changes.

First-time spreadsheet cutover (clean IDs, dual-run, retire sheets): [[Migration-from-spreadsheets]].

---

## Roles

| Action | Who |
|--------|-----|
| Import Excel/CSV | **Run spreadsheet imports** (Inventory manager, Administrator) |
| Export assets, a list, or checkout holdings | **Export assets, lists, and checkout holdings** (Inventory manager, Administrator) |
| Configure export columns | **Export columns, storage, SSO, and email settings** (Administrator) |

![Import assets page for uploading a CSV or Excel workbook](images/import-assets.png)

---

## Recommended column map

Map your sheet headers to these app fields where possible:

| Spreadsheet column (example) | App field | Notes |
|------------------------------|-----------|--------|
| Name / Description | Name | Required for usable catalogue rows |
| Serial | Serial Number | Strong match key |
| AST / FMI | FMI AST# | Common scan target |
| Barcode / TP | TP Barcode | Common scan target |
| RIG | RIG Tag # | Rigging / flown kit |
| MAC | MAC Address | Network devices |
| Status | Status | Use app vocabulary ([[Asset-lifecycle-and-status]]) |
| Location path | Location | Prefer full path matching your tree |
| Type | Item type | Must exist (or be creatable per your process) |
| Parent AST/Serial | Parent | For racks/cases ([[Parent-child-and-racks]]) |

Your mapping can be **remembered** for the next import — re-check it after you add custom fields or rename columns.

---

## Match keys (how updates find existing assets)

Import prefers matching existing assets on identifier fields such as:

1. Serial number  
2. FMI AST#  
3. MAC address  
4. RIG tag  
5. TP barcode  

**Rules of thumb**

- Blank IDs create duplicates or weak matches — clean the sheet first.
- Two different assets must not share the same primary barcode.
- Preview the matched rows before processing; use “false match → create new” behaviour carefully when the UI offers it.

---

## Staff steps — import

1. Export a small sample from the app (or use a template sheet) so column names stay aligned.
2. Clean the spreadsheet ([[Migration-from-spreadsheets]]).
3. Open **Import**.
4. Upload Excel or CSV.
5. Map columns → save mapping if prompted.
6. **Preview** — check create vs update counts and sample matched_on keys.
7. Process only when preview looks right.
8. Spot-check Assets; fix orphans and wrong parents.
9. Run a small [[Stocktake-playbook]] / Compare on a pilot list.

**Done when:** Pilot assets match on scan, and you are not surprised by create/update counts.

---

## Export

1. Export **all assets** or a **specific list** to Excel/CSV.
2. Admins configure which columns appear under **Export columns**.
3. Use list export for hire packs and show folders ([[Hire-and-show-kit-prep]]).

![Admin Export columns: choose fields for asset exports and list exports](images/admin-export-columns.png)

---

## Remapping after schema changes

When you add item types, custom fields, or change location names:

1. Re-open Import and refresh the column map.
2. Update remembered mappings — old maps silently send data to the wrong fields.
3. Re-preview before a large sync.
4. Communicate column changes to anyone who still feeds you spreadsheets.

---



![Import wizard](images/import-desktop.png)

## Related

- [[Migration-from-spreadsheets]]
- [[Quickstart-Inventory-Manager]]
- [[Asset-lifecycle-and-status]]
- [[Barcode-and-scanning-hardware]]
- [[Reports-explained]]
- [[Parent-child-and-racks]]
