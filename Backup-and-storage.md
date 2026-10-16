# Backup and storage

**Who this is for:** IT configuring where attachments and backups live; admins who trigger on-demand backups.  
**What you will achieve:** attachments on local, QNAP, or SharePoint disks; nightly (and manual) backups to a private disk; a clear path to restore drills.

*Verified against:* `ATTACHMENTS_DISK` / `BACKUP_DISK`, `app:backup` / `app:restore`, Admin → Storage UI.

**Done when:** `BACKUP_DISK` is set, a successful backup path appears under Admin → Storage (or CLI), and you have completed one restore drill on staging — [[Disaster-recovery]].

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

Mount example (NFS):

```bash
sudo mkdir -p /mnt/qnap/av-assets
# add fstab, then:
sudo mount -a
sudo chown -R www-data:www-data /mnt/qnap/av-assets
sudo chmod 775 /mnt/qnap/av-assets
```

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

### Enable nightly backup

```env
BACKUP_DISK=qnap   # or local / sharepoint
```

When `BACKUP_DISK` is set, the scheduler runs `app:backup` daily at **02:15** (without overlapping). Cron must call `schedule:run` every minute.

### Manual / CLI

```bash
php artisan app:backup --disk=qnap --keep=7
```

Admin → Storage can also **Backup now** (optionally queued).

### Restore (destructive — CLI)

```bash
php artisan app:restore backups/2026-10-14_021500 --disk=qnap --force
```

Restores SQL/JSON dump and re-imports attachment blobs onto `ATTACHMENTS_DISK`. Confirm on staging first — [[Disaster-recovery]].

Ensure `queue:work` and `schedule:run` are running for queued Admin → Storage actions, nightly backup, and optional `email:poll-inbound`.

---

## Retention and sizing

- Default mental model: keep ≈ **7** newest backups when `--keep=7`  
- Size backup volume from **attachment library × retention**, not asset row count — [[Hardware-sizing]]  
- Encrypt backup media at rest; restrict who can read the backup disk  

---

## Checklist

- [ ] `ATTACHMENTS_DISK` chosen and writable by the app  
- [ ] `BACKUP_DISK` set for production  
- [ ] Last backup visible in Admin → Storage or confirmed via CLI  
- [ ] Queue worker running if migrations/backups are queued  
- [ ] Restore drill scheduled quarterly  
- [ ] Secrets not stored inside backup folders (`.env` excluded by design — keep a separate secret vault)  

---

## Related

* [[Admin-Storage-UI]]
* [[Disaster-recovery]]
* [[Cron-queue-and-monitoring]]
* [[Environment-variables]]
* [[Security-hardening]]
* [[Files-and-manuals]]
