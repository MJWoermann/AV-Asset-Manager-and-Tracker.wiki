# Maintenance and faults

**Who this is for:** Scanners logging problems on the floor; managers reviewing and cleaning maintenance history.

**What you will achieve:** Choose Fault vs Service vs Note, attach evidence, set status when needed, and know who can delete entries.

Related: [[Asset-lifecycle-and-status]], [[Files-and-manuals]], [[Find-and-update-assets]].

---

## Where maintenance lives

Every asset has a **Maintenance** tab. This is the day-to-day place for “what’s wrong with this unit?” — do not bury faults only in free-text notes or chat.

Important status/location changes also appear on the read-only **History** tab. History cannot be edited or deleted.

---

## Choose the log type

| Type | Use when |
|------|----------|
| **Fault** | Something is broken, intermittent, unsafe, or fails checkout |
| **Service** | Planned or completed service, inspection, firmware, cleaning, calibration |
| **Note** | Context that is not a fault or service visit (e.g. “loaned PSU with case”) |

If a fault takes the unit out of circulation, also set asset **status** (e.g. **Damaged** or **Maintenance**) so stocktakes and hire prep stay honest.

To turn a fault into a work order, tick **Start repair now** or use **Start repair** on the fault, and set **Assignee (optional)**. Procedures, the spares register, and what an external repairer can open: [[Repairs-and-spares]].

---

## Staff steps — add a log

1. Open the asset (search, scan result, or list).
2. Open **Maintenance**.
3. Add an entry: pick **Fault**, **Service**, or **Note**.
4. Write what you saw, when, and any serial/port that failed.
5. Attach a photo or PDF if it helps the next tech ([[Files-and-manuals]] — jpg/png/webp/pdf and similar, up to **25 MB** per file).
6. Save. Update **status** on Details if the unit should not go back on a show.

![Asset Maintenance tab: log entry form and history filters](images/asset-maintenance.png)

**Done when:** The new line appears under Maintenance, and status reflects availability.

---

## Who can delete

| Action | Scanner | Inventory manager | Admin |
|--------|:-------:|:-----------------:|:-----:|
| Add maintenance logs | ✓ | ✓ | ✓ |
| Attach files on maintenance | ✓ | ✓ | ✓ |
| Delete maintenance logs | | ✓ | ✓ |

Deleting a log uses **Delete assets, maintenance logs, and duplicate tools**. A custom role follows the boxes on **Admin → Roles** ([[Roles-and-permissions]]).

Managers should delete only duplicates, spam, or clearly wrong entries — not to hide a fault trail. Prefer a new **Service** entry that closes out the work.

---

## History expectation

- Logging maintenance and changing status creates a durable trail.
- **History** is append-only for trust and compliance.
- If email notifications are enabled in your org, fault/status events may notify watchers — ask your admin.

---

## Related

- [[Quickstart-Scanner]]
- [[Repairs-and-spares]]
- [[Asset-lifecycle-and-status]]
- [[Files-and-manuals]]
- [[Find-and-update-assets]]
- [[Hire-and-show-kit-prep]]
- [[Reports-explained]]
