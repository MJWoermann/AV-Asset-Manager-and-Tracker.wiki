# Troubleshooting

**Who this is for:** champions, admins, and IT during hypercare or incidents.  
**What you will achieve:** go from symptom → checks → fix, with deep links into the right wiki page.

*Verified against:* common production failure modes (HTTPS/camera, SSO, roles, import, mail/queue, storage/backup, env).

**Done when:** the symptom is resolved or you have enough evidence for [[Support-and-escalation]].

---

## Auth / login

| Symptom | Checks | Fix |
|---------|--------|-----|
| Cannot sign in with password | Caps lock; account exists; role assigned | Admin creates/resets under Users. Password must meet complexity — [[Account-lifecycle]] |
| SSO button missing / errors | Provider enabled; redirect URI; `.env` secrets; domain list | [[SSO-Google-and-Microsoft]] — SSO is existing users only |
| 403 after login | User has no app role, or an **External repairer** opened a staff page | Assign a role — [[Roles-and-permissions]]. External repairers use **Repairs** only. |
| Locked out / too many attempts | Login throttle | Wait, then retry; admin resets password |

---

## Scan / camera

| Symptom | Checks | Fix |
|---------|--------|-----|
| Camera will not start on phone/tablet | URL is **HTTPS**; CA trusted | [[Self-signed-TLS-and-device-trust]] · [[MDM-and-fleet-device-trust]] · [[Phone-and-PWA-setup]] |
| Camera works on desktop, not phone | Mixed content; HTTP bookmark | Open HTTPS origin; reinstall PWA shortcut |
| Barcode not found | Identifier fields filled | Check Unknown scans; create/link asset — [[Reports-explained]] · [[Barcode-and-scanning-hardware]] |
| Duplicate scan warning | Same code already on list | Expected — does not double-insert — [[Stocktake-playbook]] |

---

## Uploads / import

| Symptom | Checks | Fix |
|---------|--------|-----|
| Upload rejected | Type and size | Allow-list xlsx/csv/jpg/png/pdf/docx; max **25MB** |
| Import mapping wrong | Remembered mappings; headers | Override on map step — [[Import-export-cookbook]] |
| Old type/manufacturer name fails | Renamed/merged entity | Aliases may still resolve; see import cookbook / champions |

---

## Mail / queue / cron

| Symptom | Checks | Fix |
|---------|--------|-----|
| Test email fails | Admin → Email; `.env`; outbound network | [[Email-notifications]] · [[Network-and-firewall]] |
| Notifications, digests, or inbound replies never run | `www-data` cron `schedule:run`. Mail is not a queue job | [[Cron-queue-and-monitoring]] · [[Email-notifications]] |
| Replies not becoming Notes | Poll interval; Message-ID preserved | Email inbound section |
| Queue stuck | `failed_jobs`; worker process | Restart worker; fix env; retry |

---

## Assets / UI

| Symptom | Checks | Fix |
|---------|--------|-----|
| Columns / dashboard modules reset | Signed-in user | Preferences are per-user — save again |
| “Unable to locate file in Vite manifest” | Frontend not built | `npm run build` or run [[Upgrades-and-updates]] |
| Site stuck on maintenance | Update interrupted | `php artisan up`; remove `storage/framework/down` if needed |

---

## Common env / host misconfigs

| Symptom | Checks | Fix |
|---------|--------|-----|
| Blank page / 500 after deploy | `APP_KEY`; `APP_DEBUG=false`; storage permissions | [[Deploy-Ubuntu-Nginx]] · [[Environment-variables]] |
| CSS/JS 404 | `public/build`; Nginx root is `public/` | Rebuild assets; fix docroot |
| Database connection refused | `DB_*`; MariaDB on localhost | Match install guide |
| Cookies / instant logout | Mixed HTTP/HTTPS; `SESSION_SECURE_COOKIE` | Align `APP_URL` with HTTPS |
| Guest QR 404 | Kill-switch | `STOCK_GUEST_ENABLED` — intentional if false |

---

## CoPilot MCP

| Symptom | Checks | Fix |
|---------|--------|-----|
| Copilot wizard or **Authorize** fails | Redirect domain, Passport keys, HTTPS reachability | [[CoPilot-MCP]] |
| Agent is forbidden or unauthenticated | Role, permission, Passport connection vs Sanctum token | [[CoPilot-MCP]] · [[Roles-and-permissions]] |

---

## Network

| Symptom | Checks | Fix |
|---------|--------|-----|
| Works on laptop Ethernet, not warehouse Wi‑Fi | Firewall source CIDRs; DNS | [[Network-and-firewall]] |
| SSO redirect then fail on LAN | Callback host vs split DNS | Register exact `APP_URL` callbacks |

---

## Backup / storage

| Symptom | Checks | Fix |
|---------|--------|-----|
| No last backup / **No backup recorded yet.** | `BACKUP_DISK`; `sudo crontab -u www-data -l` | Nightly `app:backup` is `schedule:run` at 02:15 UTC, not the queue. [[Backup-and-storage]] · [[Cron-queue-and-monitoring]] |
| Admin → Storage test or backup: `Unable to create a directory at /mnt/qnap/av-assets/backups` (job log **Failed**) | `findmnt` shows `cifs` and `uid=0`. `stat` shows `755 root root`. `sudo -u www-data touch` on the mount returns `Permission denied` | SMB/CIFS ignores `chown`. Remount with `uid`/`gid` of `www-data`, `forceuid,forcegid`, `file_mode=0664`, `dir_mode=0775`. [[Backup-and-storage]] |
| **Backup now** stays **Queued**. The NAS only has `backups/_write-test.txt` | `pgrep -af "artisan queue:work"` prints nothing. `systemctl status av-asset-manager-queue` is inactive or missing | **Backup now** only inserts a database job. **Test backup location** writes its file in the web request and does not prove a worker is running. Install the worker. An SSH `queue:work` stops when you disconnect. [[Cron-queue-and-monitoring]] |
| `app:restore` prints `Restore complete` but assets created after the backup are still there | The command never printed `Restore complete`, or it was an older build | Restore replaces each table. It does not merge. `max(created_at)` on `assets` must be at or before the dump time. [[Disaster-recovery]] |
| `mysql restore failed` … `ERROR 1044` … `LOCK TABLES` | The client started, then MariaDB rejected `LOCK TABLES`. The named table may already be empty | Current restores strip `LOCK TABLES` / `UNLOCK TABLES`. Run the restore again as `www-data` |
| `app:restore` prints `Unable to create a directory at …/storage/app/private/attachments/…` | The shell user is not `www-data`. `ls -ld storage/app/private` shows `www-data` | The SQL portion has already been applied. Re-run `sudo -u www-data php artisan app:restore <backup-path> --disk=… --force`. Success includes `attachments restored=N` |
| `The mysql client is not installed, so the SQL dump cannot be restored` | `mysql` / `mariadb` not on `PATH` | Install package `mariadb-client` |
| **Restore latest backup** reports `No backup found to restore.` | No `manifest.json` under `backups/` on the selected disk | Run **Backup now** or point **Backup disk** at the disk that holds the folders |
| Migration or restore stays **Queued** | Worker down | [[Cron-queue-and-monitoring]] |
| Restore of a named older folder | UI only restores the newest manifest | CLI as `www-data` — [[Disaster-recovery]] |

---

## Related

* [[FAQ]]
* [[CoPilot-MCP]]
* [[Known-limitations]]
* [[Support-and-escalation]]
* [[Security-hardening]]
* [[Go-live-checklist]]
