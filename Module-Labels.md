# Module: Labels

**Who this is for:** Inventory managers printing shelf, bag, or case tags from the catalogue.

**What you will achieve:** Enable the label generator, pick a layout, print/PDF from assets or lists, and avoid barcodes that do not match scan fields.

Enablement overview: [[Preview-features]]. Identifier strategy: [[Barcode-and-scanning-hardware]].

---

## Enablement

1. Enable **Label generator** for the people who will print tags ([[Preview-features]]). Viewing and printing needs **View shelf tag layouts and PDFs**. Editing a layout needs **Manage shelf tag layouts**.
2. Confirm **Reports → Labels** (and print actions on Assets/lists) appear.
3. Agree which identifier field is printed as the primary barcode (AST#, TP barcode, etc.).

**Done when:** A test PDF scans back to the correct asset on a phone.

---

## Happy path

1. Create or edit a **layout** (fields, size, barcode content).
2. Select assets on **Assets**, or open a **list**, or use **Reports → Labels**.
3. Generate **PDF** / print.
4. Apply labels to kit **before** the next stocktake.
5. Spot-scan ten random labels on the floor.

**Done when:** Stocktake scan hits exact identifier fields without fuzzy name search.

---

## Paper stock tips

- Prefer matte label stock that does not glare under warehouse lights (camera scanners struggle with gloss).
- Leave quiet zone around barcodes; do not crop the PDF tightly.
- Laminate only if the laminate does not blur the bars.
- For bag tags, use the same field as the asset’s primary scan target — mixed AST# on the bag and serial-only in the database causes unknowns.

---

## Housekeeping

- Retire old layouts that print obsolete fields.
- After import remaps, reprint only the affected cohort — do not leave two barcodes fighting on one case.
- Keep a small “label reprint” inventory list for damaged stickers.

---

## Risks

- Printing the wrong field trains scanners to distrust the app.
- Huge batch prints without a test sheet waste stock and time.

---



![Labels](images/labels-desktop.png)

## Related

- [[Preview-features]]
- [[Barcode-and-scanning-hardware]]
- [[Import-export-cookbook]]
- [[Stocktake-playbook]]
- [[Quickstart-Inventory-Manager]]
