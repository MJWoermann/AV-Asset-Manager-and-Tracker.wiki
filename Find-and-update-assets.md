# Find and update assets

**Who this is for:** Any role that needs to locate kit and correct details; managers who run bulk updates.

**What you will achieve:** Search effectively, edit the right tabs, use bulk actions safely, and respect parent/child rules.

Terms: [[Glossary]]. Status meanings: [[Asset-lifecycle-and-status]].

---

## Find an asset

1. Open **Assets**, or open a **list** if you are working inside a job/warehouse set.
2. Search by barcode-style identifiers first: FMI AST#, TP barcode, RIG tag, serial number, MAC — exact matches are fastest.
3. Fall back to name or other fields if the label is damaged.
4. Use filters (status, location, type) to narrow large catalogues.
5. Use **Columns** to show the fields you care about; your choice is saved for your user and shared between Assets and list browse screens.

**Done when:** You open the correct asset record (check serial/AST# before editing).

---

## Update a single asset

Open the asset and use the tabs:

| Tab | Use for |
|-----|---------|
| **Details** | Name, identifiers, status, location, parent, item type, custom fields |
| **Files** | Manuals, photos, PDFs, links ([[Files-and-manuals]]) |
| **Maintenance** | Faults, service, notes ([[Maintenance-and-faults]]) |
| **History** | Read-only audit of important changes — cannot edit or delete |
| **Connections** / **Rack** / **Stock** | Only if preview features are enabled ([[Preview-features]]) |

Save after edits. Important changes appear on **History** and may show on the Dashboard recent activity.

### Parent / child rules (short)

- Children belong to one parent (rack, case, kit).
- Children usually inherit the parent’s location; prefer moving the **parent** when the whole case moves.
- Scanning a parent during stocktake can pull children onto the event list — keep the tree accurate ([[Parent-child-and-racks]]).

**Done when:** Details match reality, and History shows the change if it was significant.

---

## Bulk actions

On **Assets** or a **list**, select multiple rows and apply a shared change (status, location, parent, or list membership — depending on the screen).

### Etiquette

1. Filter first so the selection is intentional.
2. Prefer bulk **status** / **location** for real world moves (e.g. whole bay to Maintenance).
3. Prefer **Disposed** / **Lost** over mass delete when kit is gone for audit reasons ([[Asset-lifecycle-and-status]]).
4. **Delete** is limited to inventory managers and admins — use only for duplicates/mistakes, not for “missing on the day.”

**Done when:** Spot-check a few rows after the bulk update; History/dashboard look sane.

---

## Who can delete

| Action | Scanner | Inventory manager | Admin |
|--------|:-------:|:-----------------:|:-----:|
| Edit asset details | ✓ | ✓ | ✓ |
| Delete assets | | ✓ | ✓ |
| Bulk list membership / common updates | ✓ (where offered) | ✓ | ✓ |

---



**Assets catalogue**

![Assets](images/assets-desktop.png)

**Asset details**

![Asset details](images/asset-show-desktop.png)

## Related

- [[Asset-lifecycle-and-status]]
- [[Parent-child-and-racks]]
- [[Maintenance-and-faults]]
- [[Stocktake-playbook]]
- [[Import-export-cookbook]]
- [[Quickstart-Inventory-Manager]]
