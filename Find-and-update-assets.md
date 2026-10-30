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

![Assets list with global search and column filters for identifiers and status](images/assets-list.png)

**Done when:** You open the correct asset record (check serial/AST# before editing).

---

## Update a single asset

Open the asset and use the tabs:

| Tab | Use for |
|-----|---------|
| **Details** | Name, identifiers, status, location, parent, item type, custom fields |
| **Files** | Manuals, photos, PDFs, links ([[Files-and-manuals]]) |
| **Checkout** | Who has this unit, purpose, expected return, and past checkouts |
| **Maintenance** | Faults, service, notes ([[Maintenance-and-faults]]) |
| **Spares** | Spare movements tied to this asset ([[Repairs-and-spares]]) |
| **History** | Read-only audit of important changes — cannot edit or delete |
| **Connections** / **Rack** / **Stock** | Only if preview features are enabled ([[Preview-features]]) |

![Asset Details tab showing identifiers, type, status, and location fields](images/asset-details.png)

Save after edits. Important changes appear on **History** and may show on the Dashboard recent activity.

![Asset History tab with a read-only audit of important changes](images/asset-history.png)

### Parent / child rules (short)

The **Details** tab shows **Parent** when one is set. To change it, open **Edit** (**Edit asset**) and use **Parent asset**, then **Save**. Full steps, bulk clear, and scan behaviour: [[Parent-child-and-racks]].

- A child has one parent (rack, case, or kit).
- While a parent is set, the child uses the parent’s location. Move the parent when the whole case moves.
- Scanning that parent during a stocktake adds its direct children to the event list.

**Done when:** Details match reality, and History shows the change if it was significant.

---

## Check out and return

Use **Checkout** when a person or guest takes a unit, separate from a stocktake list.

1. Open the asset → **Checkout**.
2. If nothing is open, set **Purpose**. **Hire** and **Repair** are always in the list. Other options come from **Reports → Checkout holdings → Checkout options**.
3. Choose **User** or **Guest**. **Checked out to (user)** lists people on **Administrator**, **Inventory manager**, **Scanner**, or **External repairer**. For anyone else, use **Guest** and fill **Guest name**, **Guest email**, and **Company**.
4. Set **Expected return** and **Notes** if you have them. **Check out**.
5. When it comes back, enter **Return notes** and **Return**.

**Purpose** **Repair** can **Link existing repair** or **Create new repair with this checkout** ([[Repairs-and-spares]]).

Checking out and returning needs **Create and update assets** (Scanner, Inventory manager, and Administrator by default). The holdings report needs **Export assets, lists, and checkout holdings** ([[Reports-explained]]).

**Checkout history** lists **Checked out**, **Returned**, **Assignee**, **Purpose**, **By**, and **Notes**. An open row shows **Open**.

**Done when:** The open checkout names the holder, or **Checkout history** shows **Returned**.

---

## Bulk actions

On **Assets** or a **list**, tick rows, then **Bulk edit**. For the parent link, tick **Update parent** and choose **Parent asset**, or tick **Clear parent**, then **Apply bulk update**. The same panel can change status, location, or list membership. Details: [[Parent-child-and-racks]].

### Etiquette

1. Filter first so the selection is intentional.
2. Prefer bulk **status** / **location** for real world moves (e.g. whole bay to Maintenance).
3. Prefer **Disposed** / **Lost** over mass delete when kit is gone for audit reasons ([[Asset-lifecycle-and-status]]).
4. **Delete** needs **Delete assets, maintenance logs, and duplicate tools** (Inventory manager and Administrator by default) — use only for duplicates/mistakes, not for “missing on the day.” The same permission covers duplicate tools under Assets.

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
- [[Repairs-and-spares]]
- [[Reports-explained]]
- [[Stocktake-playbook]]
- [[Import-export-cookbook]]
- [[Quickstart-Inventory-Manager]]
