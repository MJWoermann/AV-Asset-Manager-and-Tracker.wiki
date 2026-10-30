# Admin → Storage UI

**Who this is for:** administrators operating attachment disks and on-demand backups from the web UI.  
**What you will achieve:** read current disk settings, dry-run attachment migration, and trigger a backup without SSHing for routine ops.

*Verified against:* Admin → Storage (`StorageController`): current disks, migrate form, backup form, last-run display.

**Done when:** you can explain what each disk shows, complete a dry-run migration safely, and see a last-backup path after a successful run.

---

## Who can open it

**Admin** or a custom role with **Export columns, storage, SSO, and email settings**. Inventory manager and Scanner do not get this screen by default — [[Roles-and-permissions]].

IT still owns `.env` disk credentials and CLI restore — [[Backup-and-storage]] · [[Disaster-recovery]].

![Admin Storage page: current disks, migrate attachments, and Backup now](images/admin-storage.png)

---

## What you see — Current disks

| Field | Meaning |
|-------|---------|
| `ATTACHMENTS_DISK` | Where new uploads go (`local`, `qnap`, or `sharepoint`) |
| `BACKUP_DISK` | Target for scheduled/manual backups — or “not set” |
| QNAP driver | `mount`, `sftp`, or `s3` when QNAP is configured |
| Last backup | Path, disk, and finished time from the last successful backup (if any) |

Changing which disk is active for **new** uploads requires IT to edit `.env` (`ATTACHMENTS_DISK` / `BACKUP_DISK`) and `php artisan config:cache`. The UI reflects config; it does not rewrite secrets.

---

## Migrate attachments

Stream-copies upload blobs from one allowed disk to another and updates `files.disk` in the database.

### Staff (Admin) steps

1. Open **Admin → Storage**.  
2. Under **Migrate attachments**, choose **From** and **To** (must differ).  
3. Leave **Dry-run** checked for the first pass.  
4. Prefer **Run on queue** for large libraries (requires `queue:work`).  
5. Click **Migrate**. Read the status flash (`migrated=` / `failed=` counts).  
6. Only after a clean dry-run: uncheck dry-run; optionally **Delete source after copy** if policy allows.  
7. After a real migration, ask IT to set `ATTACHMENTS_DISK` to the destination and cache config.

**Done when:** dry-run shows expected counts with zero unexpected failures; live run completes; spot-check a few file downloads.

### Cautions

- Delete source is irreversible for those blobs on the source disk.  
- Queued jobs need a healthy worker — [[Cron-queue-and-monitoring]].  
- Run large migrations off-peak — [[Hardware-sizing]].

CLI equivalent: `php artisan attachments:migrate-disk {from} {to} [--dry-run] [--delete-source]`.

---

## Backup now

Writes a dated folder with database dump (or table JSON), config packs, file index, and attachment blobs. Does **not** include `.env` or Graph/QNAP secrets.

### Staff (Admin) steps

1. Confirm `BACKUP_DISK` is set (or pick a disk in the form).  
2. Optionally set **Keep newest** (1–100) to prune older backup folders on that disk.  
3. Prefer **Run on queue** for large attachment sets.  
4. Click **Backup now**.  
5. Refresh — **Last backup** should show the new path.

**Done when:** last-run path updates and IT can see the folder on the backup disk.

CLI: `php artisan app:backup [--disk=…] [--keep=…]`.

Nightly schedule (when `BACKUP_DISK` is set): `app:backup` at 02:15 — [[Cron-queue-and-monitoring]].

---

## What this UI does **not** do

| Action | Where it lives |
|--------|----------------|
| Restore from backup | CLI `php artisan app:restore …` only (destructive) — [[Disaster-recovery]] |
| Edit `.env` secrets / disk credentials | SSH / secrets manager — [[Environment-variables]] |
| Mount NFS or grant Graph consent | IT infrastructure |

---



![Storage settings](images/admin-storage-desktop.png)

## Related

* [[Backup-and-storage]]
* [[Disaster-recovery]]
* [[Cron-queue-and-monitoring]]
* [[Quickstart-Admin]]
* [[Security-hardening]]
