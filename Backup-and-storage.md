# Backup and storage

**Who this is for:** IT configuring where attachments and backups live; admins who trigger on-demand backups and the latest-backup restore.  
**What you will achieve:** attachments on local, QNAP, or SharePoint disks; a nightly backup from the scheduler; on-demand backup and restore from Admin → Storage; a clear path to restore drills.

*Verified against:* `ATTACHMENTS_DISK` / `BACKUP_DISK`, `app:backup` / `app:restore`, Admin → Storage (`Backup now`, `Test backup location`, `Restore latest backup`).

**Done when:** `BACKUP_DISK` is set, **Test backup location** shows **Done**, a successful backup path appears under Admin → Storage, and you have completed one restore drill on staging — [[Disaster-recovery]].

---

## Concepts

| Disk | Purpose |
|------|---------|
| `ATTACHMENTS_DISK` | Where new upload blobs go (`local` \| `qnap` \| `sharepoint`) |
| `BACKUP_DISK` | Where `php artisan app:backup` writes dated folders (same allow-list) |
| App download proxy | Browsers always use authenticated `/files/{id}/download` — never raw NAS/Graph URLs |

Backup archives **exclude** `.env` and Graph/QNAP secrets. SQL dumps **include** user password hashes — treat restore media as confidential.

Operator UI details: [[Admin-Storage-UI]]. Env names: [[Environment-variables]]. Workers: [[Cron-queue-and-monitoring]].

---

## IT — local attachments (default)

```env
ATTACHMENTS_DISK=local
FILESYSTEM_DISK=local
```

Files live under the app `storage` tree. Ensure `www-data` can write; `php artisan storage:link` after install.

---

## IT — QNAP / NAS

Pick one mode with `QNAP_DRIVER`:

| Mode | When | Key env |
|------|------|---------|
| `mount` (default) | NFS/SMB mounted on the LEMP host | `QNAP_MOUNT_PATH=/mnt/qnap/av-assets` |
| `sftp` | No OS mount | `QNAP_SFTP_HOST`, user/password or key, `QNAP_SFTP_ROOT` |
| `s3` | QuObjects / S3-compatible | endpoint, key/secret, bucket; path-style usually `true` |

Mount example (NFS). `chown` and `chmod` apply on an NFS or local mount:

```bash
sudo mkdir -p /mnt/qnap/av-assets
# add fstab, then:
sudo mount -a
sudo chown -R www-data:www-data /mnt/qnap/av-assets
sudo chmod 775 /mnt/qnap/av-assets
sudo -u www-data touch /mnt/qnap/av-assets/.write-test && rm /mnt/qnap/av-assets/.write-test
```

### SMB / CIFS (IT)

A QNAP share mounted with `mount.cifs` does not honour `chown` or `chmod`. If the client shows `755 root root`, `www-data` cannot create `backups`, and Admin → Storage reports `Unable to create a directory at /mnt/qnap/av-assets/backups`. `mount -o remount` does not change `uid`, `gid`, `file_mode`, or `dir_mode`. Unmount and mount again.

1. Look up the web user (`id -u www-data` and `id -g www-data`; 33 on Ubuntu).  
2. Store the NAS password in a root-only file. Do not put it on the fstab line:

```bash
sudo mkdir -p /etc/cifs /mnt/qnap/av-assets
sudo tee /etc/cifs/qnap-av-assets.cred >/dev/null <<'EOF'
username=STORAGE_USER
password=STORAGE_PASSWORD
EOF
sudo chmod 600 /etc/cifs/qnap-av-assets.cred
```

3. `/etc/fstab` (replace `33` if `id` printed a different uid or gid):

```fstab
//nas.example/ShareName  /mnt/qnap/av-assets  cifs  credentials=/etc/cifs/qnap-av-assets.cred,uid=33,gid=33,forceuid,forcegid,file_mode=0664,dir_mode=0775,vers=3.1.1,cache=strict,_netdev  0  0
```

4. Remount and confirm:

```bash
sudo umount /mnt/qnap/av-assets
sudo mount /mnt/qnap/av-assets
stat -c '%a %U %G' /mnt/qnap/av-assets
sudo -u www-data touch /mnt/qnap/av-assets/.write-test && rm /mnt/qnap/av-assets/.write-test
```

`stat` should show `775 www-data www-data`. `mkdir -p` on a folder that already exists succeeds even when that user cannot create new files. Admin → Storage → **Test backup location** should then write `backups/_write-test.txt` and record **Done** in the job log. If it still fails: [[Troubleshooting]].

Set `QNAP_THROW=true` in production so storage failures surface clearly.

### Cut over existing uploads

```bash
# Preview
php artisan attachments:migrate-disk local qnap --dry-run
# Copy + update files.disk (optionally --delete-source)
php artisan attachments:migrate-disk local qnap
```

Then set `ATTACHMENTS_DISK=qnap` and `php artisan config:cache`. Prefer dry-run and queue for large libraries — [[Admin-Storage-UI]].

---

## IT — SharePoint (Microsoft Graph, app-only)

1. Entra app registration → tenant ID, client ID, client secret.  
2. Application permissions: `Files.ReadWrite.All` and/or `Sites.ReadWrite.All` → **Grant admin consent**.  
3. Resolve document library drive ID (Graph Explorer).  
4. Env:

```env
GRAPH_CLIENT_ID=
GRAPH_CLIENT_SECRET=
GRAPH_TENANT_ID=
SHAREPOINT_DRIVE_ID=
SHAREPOINT_PREFIX=AV-Asset-Manager/attachments
ATTACHMENTS_DISK=sharepoint
# or BACKUP_DISK=sharepoint for backups only
```

Optional `SHAREPOINT_ROOT_ITEM_ID` mounts a single folder as the disk root. Interactive SSO is separate — [[SSO-Google-and-Microsoft]].

---

## Backups

### Host tools (IT)

The host needs the MariaDB client (`mysql` or `mariadb` on `PATH`, package `mariadb-client`). Backups call `mysqldump`. Restores stream `database.sql.gz` into that client one statement at a time. If the client is missing, restore stops with `The mysql client is not installed, so the SQL dump cannot be restored. Install the MariaDB client package.`

### Enable nightly backup

```env
BACKUP_DISK=qnap   # or local / sharepoint
```

When `BACKUP_DISK` is set, `schedule:run` runs `app:backup` daily at **02:15 UTC** (`withoutOverlapping(180)`, `onOneServer`). The nightly job does **not** use the queue worker. Install the scheduler as the `www-data` crontab so it can write the same disks as the site — [[Cron-queue-and-monitoring]].

### Manual backup

```bash
cd /var/www/av-asset-manager
php artisan app:backup --disk=qnap --keep=7
```

`--keep` defaults to the performance limit `backup_default_keep` (7) when omitted.

**Staff (Admin):** Admin → Storage → **Backup now**. With the default `backup_force_queue`, the form says **Runs on the queue (required by performance limits).** and the job stays **Queued** until `queue:work` finishes. **Test backup location** writes `backups/_write-test.txt` in the web request and does not use the queue. UI steps: [[Admin-Storage-UI]].

### Restore (destructive)

Restore replaces every dumped table (`DROP TABLE`, `CREATE TABLE`, `INSERT`). It does not merge. Rows created or edited after that backup are gone, and rows deleted after it come back. Restarting Nginx, PHP-FPM, or the queue worker does not change that. Sign in again afterwards: the `sessions` table is part of the dump.

A finished restore prints `Restore complete from [backups/…] on [disk]; attachments restored=N`. `N` is the number of attachment files copied back onto `ATTACHMENTS_DISK`.

**Staff (Admin) — newest folder only.** Admin → Storage → **Restore latest backup**. The dialog says: “This overwrites the database and attachment files with the newest backup on the selected disk, or on BACKUP_DISK when the disk is left on the default. Enter your password to continue.” It asks for the signed-in admin’s password, then queues when `backup_force_queue` is on. The worker already runs as `www-data`. If there is no manifest folder, the job log shows **Failed** and the page reports `No backup found to restore.`

**IT — a chosen folder.** Run as `www-data`. Attachment files are written under `storage/app/private`, which that user owns.

```bash
cd /var/www/av-asset-manager
sudo -u www-data php artisan app:restore backups/2026-10-14_021500 --disk=qnap --force
```

Omit `--force` to get the prompt `This overwrites database data from the backup. Continue?` Cancelling prints `Restore cancelled.`

The same command as the deploy user fails with `Unable to create a directory at …/storage/app/private/attachments/…` after the SQL has already been applied. Re-run as `www-data`.

`mysqldump` writes `LOCK TABLES` around each table. The application database user is not granted `LOCK TABLES`, and MariaDB reports that as `ERROR 1044` … `Access denied` on the `LOCK TABLES` line. Restore strips those lines before the client runs. New dumps are taken with `--skip-add-locks`. If an older command stops on that error, the named table was already dropped and recreated empty; run the current restore to completion to load it again.

Confirm on staging first — [[Disaster-recovery]].

**Backup now**, **Restore latest backup**, and attachment migration need the queue worker. The nightly backup and `email:poll-inbound` need `schedule:run`. Set `DB_QUEUE_RETRY_AFTER=3900` so a long backup or migrate job is not reserved twice. Worker timeout is `--timeout=3600` — [[Cron-queue-and-monitoring]].

---

## Retention and sizing

- Default keep count is **7** (`backup_default_keep`, and **Keep newest** on Admin → Storage). `--keep` / **Keep newest** accept 1–100.  
- Size backup volume from **attachment library × retention**, not asset row count — [[Hardware-sizing]]  
- Encrypt backup media at rest; restrict who can read the backup disk  

---

## Checklist

- [ ] `ATTACHMENTS_DISK` chosen and writable by `www-data` (NFS via `chown`; SMB/CIFS via mount `uid`/`gid`)  
- [ ] `mariadb-client` installed (`mysql` or `mariadb` on `PATH`)  
- [ ] `BACKUP_DISK` set for production  
- [ ] **Test backup location** is **Done** and `backups/_write-test.txt` exists on that disk  
- [ ] Last backup visible in Admin → Storage or confirmed via CLI  
- [ ] `www-data` cron runs `schedule:run` (nightly backup)  
- [ ] `av-asset-manager-queue` running (Admin → Storage backup, restore, and migration)  
- [ ] `DB_QUEUE_RETRY_AFTER=3900` with worker `--timeout=3600`  
- [ ] Restore drill scheduled quarterly  
- [ ] Secrets not stored inside backup folders (`.env` excluded by design — keep a separate secret vault)  

---

## Related

* [[Admin-Storage-UI]]
* [[Disaster-recovery]]
* [[Cron-queue-and-monitoring]]
* [[Environment-variables]]
* [[Security-hardening]]
* [[Troubleshooting]]
* [[Files-and-manuals]]
