# Disaster recovery

**Who this is for:** IT owning restore runbooks; sponsors who set RTO/RPO expectations.  
**What you will achieve:** a tested path to restore database + attachments from `app:backup` media, with org-chosen recovery targets and a quarterly drill.

*Verified against:* `php artisan app:restore {backup-path} [--disk=] [--force]` and Admin → Storage **Restore latest backup** (both replace the database; the UI also requires the current password).

**Done when:** you have restored a recent backup onto a **staging** host at least once this quarter, timed against your RTO, and documented who owns the next drill.

---

## Scope

| In scope | Out of scope (separate plans) |
|----------|--------------------------------|
| App database contents from backup dump | Full VM/hypervisor rebuild playbooks (use your infra standard) |
| Attachment blobs re-imported to `ATTACHMENTS_DISK` | Recreating IdP apps (keep secret vault) |
| Bringing cron/queue back | Physical warehouse processes |

Backups exclude `.env` — you must restore secrets from your vault. SQL dumps include password hashes — treat media as confidential — [[Backup-and-storage]] · [[Security-hardening]].

---

## Choose targets (sponsor + IT)

Write numbers your organisation can staff:

| Term | Meaning | Example (edit for your org) |
|------|---------|-----------------------------|
| **RPO** | Maximum acceptable data loss | Nightly backup → up to ~24h + since last successful run |
| **RTO** | Maximum acceptable downtime | e.g. 4 hours to staging-validated restore on a warm spare |

Nightly job runs at **02:15 UTC** from `schedule:run` when `BACKUP_DISK` is set. It does not use the queue worker — [[Cron-queue-and-monitoring]]. Improve RPO with more frequent `app:backup` or infra-level DB snapshots if required.

Name an **owner** for the quarterly drill (usually IT lead) — [[RACI-and-success-criteria]].

---

## Prerequisites before a real incident

- [ ] `BACKUP_DISK` configured; last backup visible in Admin → Storage  
- [ ] Backup media reachable from a restore host  
- [ ] MariaDB client installed (`mysql` or `mariadb` on `PATH`, package `mariadb-client`)  
- [ ] Secrets vault has current `.env` values (`APP_KEY`, DB password, OAuth, Graph/QNAP)  
- [ ] Staging host or spare VM sized per [[Hardware-sizing]]  
- [ ] Queue worker running if you will use **Restore latest backup** (the CLI path does not need it)  
- [ ] Staff communication template ready — [[Communicating-upgrades]] / [[Support-and-escalation]]  

---

## Restore procedure (IT)

Restore replaces every dumped table (`DROP TABLE`, `CREATE TABLE`, `INSERT`). It does not merge. Rows created or edited after that backup are gone, and rows deleted after it come back. Restarting Nginx, PHP-FPM, or the queue worker does not undo that. Prefer a staging host for a drill.

The CLI prompt (without `--force`) is: `This overwrites database data from the backup. Continue?` Cancelling prints `Restore cancelled.`

**Restore latest backup** on Admin → Storage uses a different warning, and only the newest manifest folder: “This overwrites the database and attachment files with the newest backup on the selected disk, or on BACKUP_DISK when the disk is left on the default. Enter your password to continue.” Staff steps: [[Admin-Storage-UI]]. Use the CLI below when you must name an older folder.

1. **Stop writers** — maintenance mode on the broken production host if it is still serving traffic (`php artisan down` or take Nginx offline).  
2. **Provision or repair** the target host (OS + LEMP + app code at a known good revision) — [[Deploy-Ubuntu-Nginx]].  
3. Restore `.env` from the vault. Backups do not include `.env`. `php artisan key:generate` only if you intentionally invalidate encrypted payloads (normally restore the **same** `APP_KEY`).  
4. Ensure `ATTACHMENTS_DISK` / `BACKUP_DISK` credentials work and `www-data` can write the attachment disk.  
5. Run restore **as `www-data`**. Attachment files are written under `storage/app/private`, which that user owns. The same command as the deploy user applies the SQL, then fails with `Unable to create a directory at …/storage/app/private/attachments/…`.

```bash
cd /var/www/av-asset-manager
sudo -u www-data php artisan app:restore backups/YYYY-MM-DD_HHMMSS --disk=BACKUP_DISK_NAME --force
```

Success prints `Restore complete from [backups/…] on [disk]; attachments restored=N`.

If an older dump stops with `mysql restore failed` … `ERROR 1044` … `LOCK TABLES`, the named table may already be empty. Current restores strip `LOCK TABLES` / `UNLOCK TABLES`. Deploy the current app and run the restore again as `www-data`.

6. Sign in again. The `sessions` table is part of the dump, so the session you had before the restore is gone.  
7. `php artisan config:cache` && `route:cache` && `view:cache`  
8. Fix permissions on `storage` / `bootstrap/cache`; reload PHP-FPM.  
9. Start `www-data` cron (`schedule:run`) and `av-asset-manager-queue`.  
10. Verify: `/up`, admin login, spot-check assets and one attachment, Scan on a trusted phone. `max(created_at)` on `assets` must be at or before the dump time — a restore that still shows newer assets did not replace the tables.  
11. Point DNS / staff URL at the recovered host; exit maintenance.  
12. Announce all-clear; schedule a post-incident review.

---

## Quarterly drill checklist

- [ ] Pick a recent backup folder name (CLI) or confirm **Restore latest backup** is the folder you mean  
- [ ] Restore to **staging** (not production) with `--force`, as `www-data`  
- [ ] Time the restore (wall clock vs RTO)  
- [ ] Verify sample assets, one attachment download (`attachments restored=N`), one user login after the session wipe  
- [ ] Record gaps (missing secrets, missing `mariadb-client`, slow disk, forgotten queue)  
- [ ] Confirm next drill date and owner  

---

## Related

* [[Backup-and-storage]]
* [[Admin-Storage-UI]]
* [[Cron-queue-and-monitoring]]
* [[Deploy-Ubuntu-Nginx]]
* [[Environment-variables]]
* [[Go-live-checklist]]
