# Security hardening

**Who this is for:** IT and security owners preparing a production LAN (or VPN) install.  
**What you will achieve:** apply a practical hardening checklist so registration stays closed, roles gate access, TLS works for scanners, and backups/secrets stay confidential.

*Verified against:* current app defaults (`ALLOW_REGISTRATION=false`, role middleware, Sanctum role checks, guest stock kill-switch).

**Done when:** the production checklist below is green for your host, and a phone camera test succeeds on HTTPS.

This is defensive operational guidance — not a penetration-test report.

---

## Threat model (assumed)

| Assumption | Implication |
|------------|-------------|
| Internal LAN or VPN, preferably with TLS | Internet exposure raises severity of every residual risk |
| Trusted staff roles only | Privilege separation fails if users self-enrol into full access |
| Attachments and backups hold manuals and password hashes | Treat disks and restore media as confidential |
| Guest Kanban QR may be printed | Anyone with a live token URL can adjust that asset’s stock |

---

## Already strong in the product

- Public registration defaults **off**  
- Authenticated web access requires a role. Roleless users get **403**. **External repairer** only reaches assigned repairs. Custom roles work when they have permissions ([[Roles-and-permissions]]).  
- API tokens need staff access (a role other than External repairer, with at least one operational permission; Administrator always qualifies).  
- Developer features stay off until an administrator enables them on their own Profile, or on **Admin → Roles** for other people.  
- Connection and RU writes need **Manage interfaces, connections, buses, and rack placements** (Inventory manager and Administrator by default).  
- URL file downloads allow only `http`/`https`  
- Guest stock surface can be disabled with `STOCK_GUEST_ENABLED=false`  
- SSO is existing-users-only with domain allow-list  
- Audit logs designed append-only  

**Email verification is intentionally not used** for access control (isolated LAN often has no mail). Admins create users with a role — no mail required.

---

## Operations hardening (do on every production host)

### 1. Network and TLS

- Prefer VPN / LAN-only; UFW: SSH from admin networks; HTTP/HTTPS from staff subnets — [[Network-and-firewall]]  
- **HTTPS required** for mobile camera and reliable PWA — [[Self-signed-TLS-and-device-trust]] · [[MDM-and-fleet-device-trust]]  
- After HTTPS: `APP_URL=https://…`, `SESSION_SECURE_COOKIE=true`; optional HSTS once all clients trust the cert  
- Add headers beyond the example (`Referrer-Policy`, `Permissions-Policy`, CSP appropriate for Blade + Vite + scanner)  
- Serve attachments only via authenticated `/files/{id}/download` — do not expose raw NAS/Graph URLs  

### 2. Application environment

```env
APP_ENV=production
APP_DEBUG=false
APP_URL=https://your-host.example
SESSION_DRIVER=database
SESSION_SECURE_COOKIE=true
SESSION_SAME_SITE=lax
LOG_LEVEL=warning
ALLOW_REGISTRATION=false
```

- Never commit `.env`. Rotate `APP_KEY` only with planned session/token invalidation.  
- `config:cache` / `route:cache` / `view:cache` after deploy — [[Upgrades-and-updates]]  
- Configure trusted proxies if a load balancer sits in front of PHP-FPM  
- `composer install --no-dev`; schedule `composer audit` / `npm audit`  

Full variable list: [[Environment-variables]].

### 3. Database

- Dedicated `av_app` user (not root); bind `127.0.0.1`  
- After migrate, revoke UPDATE/DELETE on `audit_logs` — [[Deploy-Ubuntu-Nginx]]  
- Prefer MariaDB over SQLite in production  
- Encrypt backup media at rest; test restore on staging — [[Disaster-recovery]]  
- SQL dumps include password hashes. Restore is destructive: CLI `app:restore`, and Admin → Storage **Restore latest backup** (current password). Treat the disk as confidential — [[Backup-and-storage]]  
- Nightly backup needs `www-data` `schedule:run`. **Backup now**, **Restore latest backup**, and attachment migration need `queue:work --timeout=3600` with `DB_QUEUE_RETRY_AFTER=3900` — [[Cron-queue-and-monitoring]]  
- Leave `backup_force_queue` and `migrate_force_queue` on (default). Sync backup/migrate on a shared host is break-glass only:

```bash
sudo -u www-data php artisan app:performance-limits set backup_force_queue false
sudo -u www-data php artisan app:performance-limits set migrate_force_queue false
```  

### 4. Filesystem and process

- Web root remains `…/public`  
- `storage` / `bootstrap/cache` writable by `www-data` only as needed  
- PHP upload limits **25M** to match Nginx  
- Scope QNAP/SharePoint credentials to the attachment prefix  

### 5. Accounts and secrets

- Create users only via Admin → Users or `app:install` — [[Account-lifecycle]]  
- Password policy: ≥8 chars, one uppercase, one number **or** symbol (all set/change paths)  
- Prefer SSO with strict domain allow-list; keep password for break-glass admins — [[SSO-Google-and-Microsoft]]  
- Rotate OAuth/Graph/QNAP secrets on staff change  
- Treat Sanctum tokens like passwords; revoke on device loss  

#### Tightening password complexity further

Policy lives in `AppServiceProvider` (`Password::defaults`). No Admin UI toggle — change via deploy. Existing users keep current passwords until they next change them. On air-gapped hosts, skip `uncompromised()` (needs outbound HTTPS).

### 6. Guest Kanban / stock QR

- Treat printed QR URLs as bearer credentials  
- Rotate/revoke when labels are lost  
- Disable with `STOCK_GUEST_ENABLED=false` when unused — [[Module-Stock-consumables]]  

### 7. Logging and monitoring

- Ship Nginx + Laravel logs off-box  
- Alert on spikes of register attempts, token issuance, guest stock posts, 401/403 rates  
- Retain `audit_logs`; never grant app UPDATE/DELETE on that table — [[Cron-queue-and-monitoring]]  

---

## Corporate LAN quick checklist

- [ ] Staff Wi‑Fi opens `APP_URL` for UI, PWA, API, files (and guest QR if enabled)  
- [ ] Firewall: HTTP(S) staff subnets; SSH admin only; MariaDB localhost  
- [ ] Hostname/DNS matches `APP_URL`; config cached  
- [ ] SSO callbacks + outbound IdP; email outbound only  
- [ ] `ALLOW_REGISTRATION=false`; optional `STOCK_GUEST_ENABLED=false`  
- [ ] Mobile CA trust verified for scanning  

Deep networking: [[Network-and-firewall]].

---

## Production checklist

### Before go-live

- [ ] Registration off; only known users with correct roles  
- [ ] First admin password meets policy and is rotated  
- [ ] `APP_ENV=production`, `APP_DEBUG=false`, correct `APP_URL`  
- [ ] HTTPS + secure cookies; camera proven on a phone  
- [ ] MariaDB least privilege; audit_logs immutability revoke  
- [ ] Nginx docroot `public/`; 25M body limits  
- [ ] Secrets only in `.env`; SSO domains set if SSO on  
- [ ] Backup disk private; restore tested on staging; `www-data` cron for the 02:15 UTC backup; queue worker for Admin → Storage backup, restore, and migration  
- [ ] `composer audit` clean or findings accepted  

### After each update

- [ ] `scripts/update.sh` (or equivalent migrate + caches + build)  
- [ ] Re-apply audit_logs revoke if grants were reset  
- [ ] Confirm registration still disabled and debug still false  

---

## Role expectation

Staff defaults are on [[Roles-and-permissions]]. Summary for hardening:

| Capability | Administrator | Inventory manager | Scanner | External repairer | No role |
|------------|:-------------:|:-----------------:|:-------:|:-----------------:|:-------:|
| View assets / lists | ✓ | ✓ | ✓ | Assigned repair assets only | ✗ |
| Create / update assets | ✓ | ✓ | ✓ | ✗ | ✗ |
| Delete assets | ✓ | ✓ | ✗ | ✗ | ✗ |
| Manage users, roles, departments, SSO, storage | ✓ | ✗ | ✗ | ✗ | ✗ |
| Import / export / checkout holdings | ✓ | ✓ | ✗ | ✗ | ✗ |
| Scan into event lists | ✓ | ✓ | ✓ | ✗ | ✗ |
| API Bearer token | ✓ | ✓ | ✓ | ✗ | ✗ |
| Guest stock QR | token | token | token | token‡ | token‡ |

A custom role follows the permissions you tick. It can call the API when it has staff access (at least one operational permission). External repairer cannot, even if extra boxes are ticked.

‡ Valid token only; control via revoke + network + kill-switch. Guest stock QR is not an app login.

---

## Ongoing practices

1. Least privilege — prefer Scanner over Inventory manager over Administrator, and External repairer only for assigned bench work  
2. Dependency hygiene on a cadence  
3. Secret rotation on offboarding  
4. Quarterly restore drills — [[Disaster-recovery]]  
5. New routes must declare auth + role/policy  
6. Do not weaken audit immutability  

---

## Related

* [[Deploy-Ubuntu-Nginx]]
* [[Network-and-firewall]]
* [[Self-signed-TLS-and-device-trust]]
* [[Account-lifecycle]]
* [[Backup-and-storage]]
* [[Data-privacy-and-retention]]
* [[Known-limitations]]
