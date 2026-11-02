# Cron, queue, and monitoring

**Who this is for:** IT keeping background jobs healthy on production.  
**What you will achieve:** minute scheduler, a long-lived queue worker, and a simple “healthy” checklist for backups, email poll, and Admin → Storage jobs.

*Verified against:* `routes/console.php` (`app:backup` daily at 02:15 UTC when `BACKUP_DISK` is set; `email:poll-inbound` every minute when email is enabled; `email:send-digests` daily when email is enabled) and `av-asset-manager-queue.service` (`queue:work --sleep=3 --timeout=3600`).

**Done when:** `schedule:run` fires every minute, `queue:work` is supervised, nightly backup last-run updates, and failed jobs are empty or triaged.

---

## What must run

| Process | How | Why |
|---------|-----|-----|
| **Scheduler** | `www-data` cron every minute: `php artisan schedule:run` | Nightly `app:backup` (02:15 UTC), inbound email poll, daily digests |
| **Queue worker** | Long-lived `php artisan queue:work --sleep=3 --timeout=3600` as `www-data` | **Backup now**, **Restore latest backup**, and attachment migration |

Default `QUEUE_CONNECTION=database` — see [[Environment-variables]].

### Cron entry (IT)

```bash
sudo crontab -u www-data -e
```

```bash
* * * * * cd /var/www/av-asset-manager && php artisan schedule:run >> /dev/null 2>&1
```

Leave `queue:work` out of cron. A new process every minute overlaps the worker that is already running. `schedule:run` is not a resident process; `pgrep` will usually show nothing for it.

### Queue worker (IT)

`queue:work` loads the application once and keeps that code until the process exits. `--timeout=3600` must stay below `DB_QUEUE_RETRY_AFTER` (3900 in `.env.example`). Run it as `www-data` so it can write the same disks as the site.

```bash
sudo tee /etc/systemd/system/av-asset-manager-queue.service >/dev/null <<'EOF'
[Unit]
Description=AV Asset Manager queue worker
After=network.target

[Service]
User=www-data
Group=www-data
Restart=always
RestartSec=3
WorkingDirectory=/var/www/av-asset-manager
ExecStart=/usr/bin/php artisan queue:work --sleep=3 --timeout=3600

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now av-asset-manager-queue
systemctl status av-asset-manager-queue --no-pager
pgrep -af "artisan queue:work"
```

If `/usr/bin/php` does not exist, set `ExecStart` to the path from `command -v php`. On a host that already has `queue:work` in an SSH session, stop that process before `enable --now`, or two workers run. A `queue:work` started in SSH stops when you disconnect.

`scripts/update.sh` restarts `av-asset-manager-queue` when that unit file exists. Restart waits until the current job finishes, so a backup already in progress can hold the update script for up to an hour. Set `QUEUE_SERVICE` if the unit name differs — [[Upgrades-and-updates]].

---

## Scheduled commands

| Command | When | Condition |
|---------|------|-----------|
| `app:backup` | Daily **02:15 UTC** | `BACKUP_DISK` is set; `withoutOverlapping(180)`; `onOneServer`. Runs inside `schedule:run`, not on the queue |
| `email:poll-inbound` | Every minute (gated) | Email integration enabled; only when `now()->minute % poll_interval === 0` |
| `email:send-digests` | Daily | Email integration enabled; `withoutOverlapping(60)` |

Poll interval is configured in Admin → Email — [[Email-notifications]]. Backup disk setup — [[Backup-and-storage]].

Mail is not a queue job. Inbound polling and digests run from cron, then exit. Outgoing mail is sent in that same process.

**Backup now**, **Restore latest backup**, and attachment migration on Admin → Storage queue by default (`backup_force_queue` and `migrate_force_queue`). With no worker those rows stay **Queued**. **Test backup location** does not use the queue. The nightly backup does not use it either.

---

## What “healthy” looks like

### Quick checks

```bash
# Scheduler can run without error
cd /var/www/av-asset-manager && php artisan schedule:list

# Queue depth (database driver)
php artisan queue:failed
# Inspect jobs table if using database queue

# Liveness (non-sensitive)
curl -fsS https://YOUR_HOSTNAME/up
```

### UI signals

| Signal | Where |
|--------|-------|
| Last backup path/time | Admin → Storage — [[Admin-Storage-UI]] |
| Job log **Queued** / **Running** / **Done** / **Failed** | Admin → Storage — refresh after the worker finishes |
| Inbound email processing | Admin → Inbound email (if email feature on) |
| Inbound poll and daily digests | `www-data` cron via `schedule:run`, not the queue worker — [[Email-notifications]] |

### Log and alert ideas

- Ship `storage/logs/laravel.log` and Nginx error/access logs off-box  
- Alert on: backup missed > 36h when `BACKUP_DISK` set; growing `failed_jobs`; spikes of 401/403; disk full on attachment/backup volumes  
- Retain `audit_logs`; never grant app UPDATE/DELETE — [[Security-hardening]]  

---

## Common failures

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Nightly backup never appears | No `www-data` crontab, or `BACKUP_DISK` unset | `sudo crontab -u www-data -l`; `sudo -u www-data php artisan schedule:list` should list `app:backup`. The queue worker is not this job |
| **Backup now** or **Restore latest backup** stays **Queued** | No `av-asset-manager-queue`, or a worker only in an SSH session | `systemctl status av-asset-manager-queue`; `pgrep -af "artisan queue:work"` |
| Email replies or digests never land | Cron missing, or email integration off | Enable email; the poll and digest tasks are not the queue worker |
| Stuck after deploy | Old worker process | `scripts/update.sh` restarts the unit when it is installed; otherwise `sudo systemctl restart av-asset-manager-queue` |
| Permission errors writing storage or the NAS | Cron or worker not `www-data`; SMB mount owned by root | [[Backup-and-storage]] · [[Troubleshooting]] |

---

## Related

* [[Backup-and-storage]]
* [[Admin-Storage-UI]]
* [[Email-notifications]]
* [[Deploy-Ubuntu-Nginx]]
* [[Upgrades-and-updates]]
* [[Troubleshooting]]
* [[Disaster-recovery]]
