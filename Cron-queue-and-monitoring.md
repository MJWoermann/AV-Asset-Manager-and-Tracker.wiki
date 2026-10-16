# Cron, queue, and monitoring

**Who this is for:** IT keeping background jobs healthy on production.  
**What you will achieve:** minute scheduler, a long-lived queue worker, and a simple “healthy” checklist for backups, email poll, and Admin → Storage jobs.

*Verified against:* `routes/console.php` schedule (`app:backup` daily when `BACKUP_DISK` set; `email:poll-inbound` every minute when email enabled).

**Done when:** `schedule:run` fires every minute, `queue:work` is supervised, nightly backup last-run updates, and failed jobs are empty or triaged.

---

## What must run

| Process | How | Why |
|---------|-----|-----|
| **Scheduler** | Cron every minute: `php artisan schedule:run` | Triggers scheduled commands |
| **Queue worker** | Long-lived `php artisan queue:work` (systemd/supervisor) | Queued backups, disk migration, optional mailables |

Default `QUEUE_CONNECTION=database` — see [[Environment-variables]].

### Cron entry (IT)

```bash
* * * * * cd /var/www/av-asset-manager && php artisan schedule:run >> /dev/null 2>&1
```

Run as a user that can read the app and write `storage` (often the deploy user or `www-data` with correct permissions).

### Queue worker (IT)

```bash
cd /var/www/av-asset-manager
php artisan queue:work --sleep=3 --tries=3
```

Use systemd with `Restart=always` (or supervisor). After `scripts/update.sh`, restart the worker so it loads new code.

---

## Scheduled commands

| Command | When | Condition |
|---------|------|-----------|
| `app:backup` | Daily **02:15** | `BACKUP_DISK` is set; withoutOverlapping(180); onOneServer |
| `email:poll-inbound` | Every minute (gated) | Email integration enabled; only when `now()->minute % poll_interval === 0` |

Poll interval is configured in Admin → Email — [[Email-notifications]]. Backup disk setup — [[Backup-and-storage]].

Admin → Storage “Run on queue” dispatches `BackupApplicationJob` / `MigrateAttachmentDiskJob` — they need the worker, not only cron.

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
| Inbound email processing | Admin → Inbound email (if email feature on) |
| Staff cannot send test mail | Often cron/worker missing — [[Email-notifications]] |

### Log and alert ideas

- Ship `storage/logs/laravel.log` and Nginx error/access logs off-box  
- Alert on: backup missed > 36h when `BACKUP_DISK` set; growing `failed_jobs`; spikes of 401/403; disk full on attachment/backup volumes  
- Retain `audit_logs`; never grant app UPDATE/DELETE — [[Security-hardening]]  

---

## Common failures

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Nightly backup never appears | No cron, or `BACKUP_DISK` unset | Set disk + cron; check `schedule:list` |
| “Backup queued” but nothing happens | No `queue:work` | Start/restart worker |
| Email replies never land | Cron missing or poll interval / feature off | Enable email; verify poll; check logs |
| Stuck after deploy | Old worker process | Restart queue worker post-update |
| Permission errors writing storage | Wrong user for cron/worker | Align ownership with [[Deploy-Ubuntu-Nginx]] |

---

## Minimal systemd sketch (queue)

Create a unit that runs `queue:work` as `www-data` (or your pool user), `WorkingDirectory=/var/www/av-asset-manager`, restart on failure. Enable and start it; include restart in the post-update runbook — [[Upgrades-and-updates]].

---

## Related

* [[Backup-and-storage]]
* [[Admin-Storage-UI]]
* [[Email-notifications]]
* [[Deploy-Ubuntu-Nginx]]
* [[Upgrades-and-updates]]
* [[Troubleshooting]]
* [[Disaster-recovery]]
