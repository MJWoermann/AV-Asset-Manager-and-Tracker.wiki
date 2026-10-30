# Files and manuals

**Who this is for:** Anyone attaching manuals, photos, or PDFs; managers who tidy the central Files library.

**What you will achieve:** Know what to attach where, respect size/type limits, and keep the library searchable.

---

## What to attach

| Good attachments | Usually skip |
|------------------|--------------|
| User/service manuals (PDF) | Entire ISO disc images |
| Fault photos, label photos | Huge unedited video |
| Wiring diagrams, rack elevations | Personal unrelated files |
| Hire paperwork linked to an asset | Duplicate copies of the same manual on every unit — prefer one shared file where the app allows linking |

You can attach **uploads** or **external URLs** on an asset (and on related records such as maintenance logs). Optional modules may also attach files to stock movements or rig events.

Suggested categories in the product include things like manuals and **rigging plans** — pick the closest fit.

---

## Limits

- Typical allowed types: **jpg, png, webp, pdf, docx, xlsx, csv** (and similar office/image types your instance accepts).
- Maximum about **25 MB** per file (server `client_max_body_size` is commonly aligned to this).
- There are **no per-file access control lists** — anyone who can open the asset can generally open its attachments. Do not store secrets in the file library.

Where files physically live (local disk vs other storage) is an admin **Storage** setting.

---

## Staff steps — attach on an asset

1. Open the asset → **Files** tab.
2. Upload a file or add a URL.
3. Give a clear title (“QSC PLD manual”, “Fault photo 2026-03-15”).
4. Save.

On **Maintenance**, attach evidence on the log entry when the photo belongs to that fault/service visit ([[Maintenance-and-faults]]).

**Done when:** The next person can find the file without asking you.

---

## Central Files library (managers)

Inventory managers and admins have a central **Files** index under **Data** for search and housekeeping.

![File library under Data: search by title or filename and browse uploaded files](images/file-library.png)

Housekeeping tips:

1. Delete obvious duplicates and orphaned uploads.
2. Rename cryptic filenames (`IMG_4022.pdf` → meaningful titles).
3. After major imports or show seasons, skim for junk from phone cameras.
4. Do not use the library as a general company file share.

**Done when:** Search finds manuals by product name, not by phone dump dates.

---

## Related

- [[Maintenance-and-faults]]
- [[Find-and-update-assets]]
- [[Module-Rigging]]
- [[Quickstart-Inventory-Manager]]
- [[Known-limitations]]
