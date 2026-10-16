# Disaster recovery

**Who this is for:** IT owning restore runbooks; sponsors who set RTO/RPO expectations.  
**What you will achieve:** a tested path to restore database + attachments from `app:backup` media, with org-chosen recovery targets and a quarterly drill.

*Verified against:* `php artisan app:restore {backup-path} [--disk=] [--force]` (destructive overwrite).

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

Nightly job runs at **02:15** when `BACKUP_DISK` is set — [[Cron-queue-and-monitoring]]. Improve RPO with more frequent `app:backup` or infra-level DB snapshots if required.

Name an **owner** for the quarterly drill (usually IT lead) — [[RACI-and-success-criteria]].

---

## Prerequisites before a real incident

- [ ] `BACKUP_DISK` configured; last backup visible in Admin → Storage  
- [ ] Backup media reachable from a restore host  
- [ ] Secrets vault has current `.env` values (`APP_KEY`, DB password, OAuth, Graph/QNAP)  
- [ ] Staging host or spare VM sized per [[Hardware-sizing]]  
- [ ] Staff communication template ready — [[Communicating-upgrades]] / [[Support-and-escalation]]  

---

## Restore procedure (IT)

> Destructive: overwrites database data from the backup. Prefer staging first.

1. **Stop writers** — maintenance mode on the broken production host if it is still serving traffic (`php artisan down` or take Nginx offline).  
2. **Provision or repair** the target host (OS + LEMP + app code at a known good revision) — [[Deploy-Ubuntu-Nginx]].  
3. Restore `.env` from the vault; `php artisan key:generate` only if you intentionally invalidate all sessions (normally restore the **same** `APP_KEY` that encrypted data expects).  
4. Ensure `ATTACHMENTS_DISK` / `BACKUP_DISK` credentials work.  
5. Run restore:

```bash
cd /var/www/av-asset-manager
php artisan app:restore backups/YYYY-MM-DD_HHMMSS --disk=BACKUP_DISK_NAME --force
```

Omit `--force` to get an interactive confirmation.

6. `php artisan config:cache` && `route:cache` && `view:cache`  
7. Fix permissions on `storage` / `bootstrap/cache`; reload PHP-FPM.  
8. Start cron + `queue:work`.  
9. Verify: `/up`, admin login, spot-check assets/files, Scan on a trusted phone, last History entries look sane.  
10. Point DNS / staff URL at the recovered host; exit maintenance.  
11. Announce all-clear; schedule a post-incident review.

---

## Quarterly drill checklist

- [ ] Pick a recent backup folder name  
- [ ] Restore to **staging** (not production) with `--force`  
- [ ] Time the restore (wall clock vs RTO)  
- [ ] Verify sample assets, one attachment download, one user login  
- [ ] Record gaps (missing secrets, slow disk, forgotten queue)  
- [ ] Confirm next drill date and owner  

---

## Related

* [[Backup-and-storage]]
* [[Admin-Storage-UI]]
* [[Cron-queue-and-monitoring]]
* [[Deploy-Ubuntu-Nginx]]
* [[Environment-variables]]
* [[Go-live-checklist]]
