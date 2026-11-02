# Hardware sizing

**Who this is for:** IT sizing a dedicated LEMP VM or bare-metal host.  
**What you will achieve:** pick CPU, RAM, and disk that support about **10,000 assets** and **~20 concurrent users** without confusing server size with handheld scanners.

*Verified against:* production LAN deploy assumptions (Nginx + PHP-FPM + MariaDB on one host).

**Done when:** the host meets the recommended row (or you have documented why the minimum is enough for a lighter pilot).

---

## What drives load

**10,000 assets is not a hard limit.** Indexed scan lookups and paginated indexes work well at that size. Peak load usually comes from:

- Concurrent scanners (stocktake sessions)
- Full-list Compare / export / PDF
- Large Excel imports
- Attachment volume and backup retention
- Growth of append-only `audit_logs` over years

Handheld barcode guns and phone cameras are **client devices** — see [[Barcode-and-scanning-hardware]]. This page is only the **server**.

---

## Assumptions

- Single dedicated host; MariaDB on the same machine (typical LAN deploy)
- ~20 concurrent interactive users (matches PHP-FPM `pm.max_children = 40` in [[Deploy-Ubuntu-Nginx]])
- Workload: scanning, asset CRUD, Compare/export, occasional full import, nightly backup from `schedule:run` only (on-demand backup and restore still need `queue:work`)
- Attachments may be local or on QNAP/SharePoint; backups often keep about seven copies when `BACKUP_DISK` is set

---

## Recommended specifications

### Recommended (production LAN VM)

| Resource | Spec |
|----------|------|
| vCPU | 4 |
| RAM | 16 GB |
| System disk | 80–100 GB SSD (OS, app, logs, MariaDB) |
| Attachments | 100–250 GB local or NAS |
| Backup volume | ≈ 7 × (DB dump + attachment set) when keep=7 |
| Network | Gigabit LAN |

### Minimum viable (small team, light attachments)

| Resource | Spec |
|----------|------|
| vCPU | 2 |
| RAM | 8 GB |
| System SSD | 60 GB |
| Attachments | 50+ GB or offload to QNAP |

Acceptable if concurrent users stay well under ~20, event lists are split (not one 10k-item scan page), and heavy import/Compare/backup run off-peak.

### Comfortable / growth headroom

| Resource | Spec |
|----------|------|
| vCPU | 8 |
| RAM | 32 GB |
| System SSD | 100+ GB |
| Attachments + backups | Sized to manuals × retention (often NAS) |

Use for frequent full-warehouse compares/exports, larger scanner spikes, or large local attachment libraries.

---

## Soft configuration targets

Pair hardware with deploy PHP-FPM settings:

| Setting | Guidance |
|---------|----------|
| PHP-FPM `pm.max_children` | 40 for the ~20-user baseline; RAM must cover workers + MariaDB + ~2 GB OS slack |
| PHP `memory_limit` | **256M** baseline; **512M** if full-list Compare/PDF or large imports are routine |
| MariaDB `innodb_buffer_pool_size` | About **2–4 GB** on a 16 GB host |
| Workers | Keep `queue:work` and `schedule:run` so backups/storage jobs do not rely only on interactive FPM |
| Disks | Prefer remote attachment/backup disk (QNAP) so the VM disk stays mostly OS + database |

Core DB size for ~10k assets is typically well under 1–2 GB unless `audit_logs` grows very large. Disk capacity is driven by manuals (max **25 MB** per file) and backup retention — [[Backup-and-storage]].

---

## Operational caveats

- Prefer multiple event lists (or smaller stocktake batches) so the scan UI does not render ~10k rows every refresh
- Run large Excel import, comparison PDF, and disk migration off-peak
- Size backup disk from attachment library × retention, not from “10,000 assets”
- Monitor `audit_logs` growth over years (immutable; can dominate DB size long-term) — [[Data-privacy-and-retention]]

---

## Summary

For a typical warehouse/LAN deploy supporting **~10,000 assets and ~20 concurrent users**: **4 vCPU, 16 GB RAM, ~100 GB SSD** system disk, plus **100–250 GB** (or NAS) for attachments and a backup volume sized for about seven copies of that dataset.

---

## Related

* [[Deploy-Ubuntu-Nginx]]
* [[Backup-and-storage]]
* [[Cron-queue-and-monitoring]]
* [[Network-and-firewall]]
* [[Barcode-and-scanning-hardware]]
