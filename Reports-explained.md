# Reports explained

**Who this is for:** Inventory managers and champions judging stocktakes and who still holds kit; scanners who need to understand unknown scans.

**What you will achieve:** Read Compare buckets, see checkout holdings, clean unknown scans, and know which optional reports appear when preview features are on.

Playbook context: [[Stocktake-playbook]].

---

## Compare (core)

**Reports → Compare** produces the formal outcome of a stocktake:

| Bucket | Meaning |
|--------|---------|
| **Matched** | On both the scanned **event list** and the **inventory list** |
| **Inventory only** | Expected on inventory, not found on the event list |
| **Scanned only** | Found on the event list, not on the inventory list |

### When to run it

- End of a warehouse or venue stocktake  
- After show/hire return ([[Hire-and-show-kit-prep]])  
- Monthly spot-checks on critical lists  

### Staff steps

1. Close the scan session first.
2. Open **Reports → Compare**.
3. Choose the event list and inventory list for this job.
4. Review each bucket with the champion present if it is the first live stocktake.
5. Export Excel, CSV, or PDF when you need a stakeholder copy.

![Compare lists report: select scanned event list and inventory list, then Run comparison](images/reports-compare-lists.png)

**Done when:** Every surprising row has an owner and a next action (relabel, status change, list fix, or investigate missing kit).

### Interpreting gaps

| Pattern | Likely cause |
|---------|----------------|
| Many inventory only in one bay | Not scanned yet, or wrong event list |
| Many scanned only | Inventory list incomplete, or kit from another site |
| One serial always inventory only | Bad/missing barcode on the physical item |
| Parent matched, children inventory only | Children not linked — fix [[Parent-child-and-racks]] |

A kanban count does not appear in these buckets. It changes **On hand** on the asset **Stock** tab ([[Module-Stock-consumables]]).

---

## Checkout holdings

**Reports → Checkout holdings** (also a card on the **Reports** page) shows what is out and who has it. It is not a stocktake Compare. Checking a unit out happens on the asset **Checkout** tab ([[Find-and-update-assets]]).

The menu item needs **Export assets, lists, and checkout holdings**. Inventory manager and Administrator have that by default. Scanner does not, so the item stays hidden.

The page says: “See how many of each model are checked out or available, or list every item a person currently holds.”

### By model

1. Open **Reports → Checkout holdings**. **By model** is the default view.
2. Filter if you need a slice: **Asset search**, **Purpose**, **Manufacturer**, **Model**, **Item type**, **Location**, **Checked out to user**, **Guest name, company, or email**, **Checked out from**, **Checked out to**, and **Overdue only**.
3. Tick **Only models with items checked out** when you do not want idle models.
4. **Search**. Use **Expand all** / **Collapse all** to open manufacturers.
5. Each manufacturer row shows models, checked out, and available. Each model shows checked out, available, and in register.

Available and in register ignore purpose, holder, dates, and overdue. Those filters change the checked-out count. Disposed and lost assets are left out. Manufacturers with nothing checked out are hidden when **Only models with items checked out** is on.

### By holder

1. Choose **By holder**.
2. Set **Checkout status** to **Open**, **Returned**, or **All**.
3. Use the same filters. **Overdue only** keeps rows whose expected return is in the past and that are not returned.
4. Each holder group lists **Asset**, **Identifiers**, **Model**, **Purpose**, **Checked out**, **Expected return**, **Location**, and **Notes**. An overdue expected return is shown in red. A returned row notes when it came back.

### Export and checkout options

**Export** offers **XLSX**, **CSV**, and **PDF** for the current view and filters.

**Checkout options** on the same page add purposes that check equipment out the same way as **Hire**. **Hire** and **Repair** stay in the list (**Always available**). **Add option** creates one. **Active** hides an option from the asset checkout form when you clear it. **Delete** removes an option the product allows you to remove.

**Done when:** Overdue and still-out rows have a named holder, and anything that came home is **Return**ed on the asset ([[Hire-and-show-kit-prep]]).

---

## Unknown scans

Codes that did not match any asset during Scan are parked as **unknown scans**.

### Staff / manager steps

1. Open the unknown-scans report.
2. For each code: fix the asset barcode, create the missing asset (managers), or mark as junk/test.
3. Add notes so the next person knows what you decided.
4. Export if you need to work offline with a label printer house.
5. Clearing or deduping the queue in bulk needs **Purge and dedupe unknown scans** (Administrator by default).

![Unknown barcode scans report listing codes not found in the asset register](images/reports-unknown-scans.png)

**Done when:** The backlog is empty or every remaining row has a dated note and owner.

Scanners: never invent assets on the floor to clear an unknown — leave it for the inventory lead ([[Quickstart-Scanner]]). A kanban URL that was typed into **Scan** is one of these rows. Clear it as junk; the quantity lives on **Stock**, not on a new asset ([[Module-Stock-consumables]]).

---

## Optional reports (preview)

| Report | Needs feature | Use when |
|--------|---------------|----------|
| **Connection map** | Asset connections | Visualising how devices are wired ([[Module-Connections]]) |
| **Labels** | Label generator, plus **View shelf tag layouts and PDFs** | Printing from Reports → Labels ([[Module-Labels]]) |

Until the feature is enabled on your user, those menus stay hidden ([[Preview-features]]).

---



![Compare lists](images/reports-compare-desktop.png)

## Related

- [[Stocktake-playbook]]
- [[Quickstart-Inventory-Manager]]
- [[Hire-and-show-kit-prep]]
- [[Find-and-update-assets]]
- [[Repairs-and-spares]]
- [[Parent-child-and-racks]]
- [[Module-Stock-consumables]]
- [[Module-Connections]]
- [[Module-Labels]]
