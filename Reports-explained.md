# Reports explained

**Who this is for:** Inventory managers and champions judging stocktakes; scanners who need to understand unknown scans.

**What you will achieve:** Read Compare buckets, clean unknown scans, and know which optional reports appear when preview features are on.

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

**Done when:** Every surprising row has an owner and a next action (relabel, status change, list fix, or investigate missing kit).

### Interpreting gaps

| Pattern | Likely cause |
|---------|----------------|
| Many inventory only in one bay | Not scanned yet, or wrong event list |
| Many scanned only | Inventory list incomplete, or kit from another site |
| One serial always inventory only | Bad/missing barcode on the physical item |
| Parent matched, children inventory only | Children not linked — fix [[Parent-child-and-racks]] |

---

## Unknown scans

Codes that did not match any asset during Scan are parked as **unknown scans**.

### Staff / manager steps

1. Open the unknown-scans report.
2. For each code: fix the asset barcode, create the missing asset (managers), or mark as junk/test.
3. Add notes so the next person knows what you decided.
4. Export if you need to work offline with a label printer house.
5. Admins can clear or dedupe in bulk when the queue is full of noise.

**Done when:** The backlog is empty or every remaining row has a dated note and owner.

Scanners: never invent assets on the floor to clear an unknown — leave it for the inventory lead ([[Quickstart-Scanner]]).

---

## Optional reports (preview)

| Report | Needs feature | Use when |
|--------|---------------|----------|
| **Connection map** | Asset connections | Visualising how devices are wired ([[Module-Connections]]) |
| **Labels** | Label generator | Printing from Reports → Labels ([[Module-Labels]]) |

Until the feature is enabled on your user, those menus stay hidden ([[Preview-features]]).

---



![Compare lists](images/reports-compare-desktop.png)

## Related

- [[Stocktake-playbook]]
- [[Quickstart-Inventory-Manager]]
- [[Hire-and-show-kit-prep]]
- [[Find-and-update-assets]]
- [[Parent-child-and-racks]]
- [[Module-Connections]]
- [[Module-Labels]]
