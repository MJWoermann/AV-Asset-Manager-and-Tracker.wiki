# Troubleshooting

**Who this is for:** champions, admins, and IT during hypercare or incidents.  
**What you will achieve:** go from symptom → checks → fix, with deep links into the right wiki page.

*Verified against:* common production failure modes (HTTPS/camera, SSO, roles, import, mail/queue, env).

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
| Notifications never send | Cron `schedule:run`; `queue:work` | [[Cron-queue-and-monitoring]] |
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
| No last backup | `BACKUP_DISK`; cron; queue | [[Backup-and-storage]] · [[Admin-Storage-UI]] |
| Migration queued forever | Worker down | [[Cron-queue-and-monitoring]] |
| Restore needed | Incident | [[Disaster-recovery]] |

---

## Related

* [[FAQ]]
* [[CoPilot-MCP]]
* [[Known-limitations]]
* [[Support-and-escalation]]
* [[Security-hardening]]
* [[Go-live-checklist]]
