# Admin → Storage UI

**Who this is for:** administrators operating attachment disks, on-demand backups, and the latest-backup restore from the web UI.  
**What you will achieve:** read current disk settings, dry-run attachment migration, test the backup location, queue a backup, and restore the newest backup after a password check.

*Verified against:* Admin → Storage (`StorageController` and `admin/storage/edit`): current disks, job log, migrate form, **Backup now**, **Test backup location**, **Restore latest backup**.

**Done when:** you can explain what each disk shows, complete a dry-run migration safely, see **Done** after **Test backup location**, and see a last-backup path after a successful backup.

---

## Who can open it

**Admin** or a custom role with **Export columns, storage, SSO, and email settings**. Inventory manager and Scanner do not get this screen by default — [[Roles-and-permissions]].

IT still owns `.env` disk credentials, the queue worker, and CLI restore of a **chosen** backup folder. **Restore latest backup** on this page restores only the newest manifest folder — [[Backup-and-storage]] · [[Disaster-recovery]].

![Admin Storage page: current disks, migrate attachments, and Backup now](images/admin-storage.png)

---

## What you see — Current disks

| Field | Meaning |
|-------|---------|
| `ATTACHMENTS_DISK` | Where new uploads go (`local`, `qnap`, or `sharepoint`) |
| `BACKUP_DISK` | Target for scheduled/manual backups — or **— not set —** |
| QNAP driver | `mount`, `sftp`, or `s3` when QNAP is configured |
| Last backup | `Last backup:` path, disk, and finished time from the last successful backup. If none: **No backup recorded yet.** |

Changing which disk is active for **new** uploads requires IT to edit `.env` (`ATTACHMENTS_DISK` / `BACKUP_DISK`) and `php artisan config:cache`. The UI reflects config; it does not rewrite secrets.

---

## Job log

**Job log** lists backups, restores, attachment migrations, and backup-location tests. Columns are **When**, **Command**, and **Status**. Status is **Queued**, **Running**, **Done**, or **Failed**. The name under the time is the signed-in user, or **System** when there is no user (nightly `app:backup` and a CLI backup). An empty log says **No storage jobs yet.**

Queued jobs update when the worker finishes. Refresh this page to see the latest status.

---

## Migrate attachments

Stream-copies upload blobs from one allowed disk to another and updates `files.disk` in the database.

### Staff (Admin) steps

1. Open **Admin → Storage**.  
2. Under **Migrate attachments**, choose **From** and **To** (must differ).  
3. Leave **Dry-run** checked for the first pass.  
4. By default the form hides **Run on queue** and says **Runs on the queue (required by performance limits).** (`migrate_force_queue`). The row stays **Queued** until `queue:work` is running.  
5. Click **Migrate**. A queued run flashes **Attachment migration queued.** A finished run reports `Migration dry-run` or `Migration complete` with `migrated=` / `failed=` counts. Refresh the job log.  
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

Writes a dated folder with database dump (or table JSON), config packs, file index, and attachment blobs. Does **not** include `.env` or Graph/QNAP secrets. The page also says: “Restore latest replaces the database and attachment files with the newest backup on the selected disk.”

### Staff (Admin) — test, then backup

1. Open **Admin → Storage**.  
2. Under **Backup now**, leave **Backup disk** on **Use BACKUP_DISK** or pick `local`, `qnap`, or `sharepoint`.  
3. **Keep newest** is required (1–100). It starts at the performance limit `backup_default_keep` (default 7).  
4. By default the form says **Runs on the queue (required by performance limits).** (`backup_force_queue`). You will not see **Run on queue** unless IT turns that limit off.  
5. Click **Test backup location**. It writes `backups/_write-test.txt` in this request (no queue). Success flashes `Write test succeeded on [disk]. File: backups/_write-test.txt.` The job log status is **Done**.  
6. Click **Backup now**. The flash is **Backup queued.**  
7. Refresh until the job log is **Done**. **Last backup** then shows the new path. A missing worker leaves the row **Queued** and the NAS may only have the write-test file — [[Troubleshooting]].

**Done when:** the job log is **Done**, last-run path updates, and IT can see the folder on the backup disk.

CLI: `php artisan app:backup [--disk=…] [--keep=…]`. `--keep` defaults to `backup_default_keep` when omitted.

Nightly schedule (when `BACKUP_DISK` is set): `app:backup` at **02:15 UTC** from `schedule:run`, not from this queue — [[Cron-queue-and-monitoring]].

---

## Restore latest backup (destructive)

This restores only the newest folder under `backups/` that contains `manifest.json` on the disk selected in **Backup disk**, or on `BACKUP_DISK` when that dropdown is left on **Use BACKUP_DISK**. It does not let you pick an older folder. Older folders are a CLI restore — [[Disaster-recovery]].

> This overwrites the database and attachment files with the newest backup on the selected disk, or on BACKUP_DISK when the disk is left on the default. Enter your password to continue.

Restore replaces every dumped table. It does not merge. Rows created or edited after that backup are gone. Sign in again afterwards: the `sessions` table is part of the dump.

### Staff (Admin) steps

1. Tell IT and prefer a staging host for a drill. On production this replaces live data.  
2. Under **Backup now**, set **Backup disk** to the disk that holds the backup (or leave the default).  
3. Click **Restore latest backup**.  
4. In **Restore the latest backup?**, read the warning, enter **Password** (your current admin password), then click **Restore latest backup**. **Cancel** closes the dialog.  
5. A queued run flashes `Restore of backups/… on [disk] queued.` Refresh the job log until **Done**. If there is no backup, the status is **Failed** and the page reports `No backup found to restore.`  
6. Sign in again and spot-check assets and one file download.

**Done when:** the job log is **Done** and the catalogue matches that backup, not edits made after it.

The queue worker runs as `www-data`. IT restore of a named folder must also run as `www-data` — [[Disaster-recovery]].

---

## What this UI does **not** do

| Action | Where it lives |
|--------|----------------|
| Restore an older folder than the newest manifest | CLI `sudo -u www-data php artisan app:restore …` — [[Disaster-recovery]] |
| Edit `.env` secrets / disk credentials | SSH / secrets manager — [[Environment-variables]] |
| Mount NFS/SMB or grant Graph consent | IT — [[Backup-and-storage]] |
| Run the nightly 02:15 UTC backup | `schedule:run` when `BACKUP_DISK` is set — [[Cron-queue-and-monitoring]] |

---



![Storage settings](images/admin-storage-desktop.png)

## Related

* [[Backup-and-storage]]
* [[Disaster-recovery]]
* [[Cron-queue-and-monitoring]]
* [[Quickstart-Admin]]
* [[Security-hardening]]
