# Upgrades and updates

**Who this is for:** IT applying application updates on a production LEMP host.  
**What you will achieve:** pull new code, migrate the database, rebuild assets, and return the site from maintenance mode without skipping steps that break lists or History.

*Verified against:* `scripts/update.sh` (maintenance mode, git pull, composer, npm build, migrate, caches, PHP-FPM reload, queue-unit restart).

**Done when:** the branded maintenance page cleared, `/up` is healthy, staff can sign in, and `php artisan migrate --force` has already run as part of the update.

---

## Before you start

| Check | Why |
|-------|-----|
| Recent successful backup | Restore path if migrate fails — [[Backup-and-storage]] · [[Disaster-recovery]] |
| Maintenance window communicated | Staff see Server maintenance — [[Communicating-upgrades]] |
| Deploy user can `git pull` | Script uses `SUDO_USER` for pull/composer/npm |
| Know PHP-FPM unit name | Default `php8.5-fpm` (override if needed) |

---

## IT steps — recommended one-shot

```bash
sudo bash /var/www/av-asset-manager/scripts/update.sh
```

Override defaults if your host differs:

```bash
sudo WEB_USER=www-data PHP_FPM_SERVICE=php8.5-fpm QUEUE_SERVICE=av-asset-manager-queue bash /var/www/av-asset-manager/scripts/update.sh
```

### What the script does

1. Puts the app in **maintenance mode** (visitors redirected to branded `/` maintenance page)  
2. `git pull --ff-only`  
3. `composer install --no-dev --optimize-autoloader`  
4. `npm ci` and `npm run build`  
5. `php artisan migrate --force`  
6. Rebuilds config / route / view caches  
7. Fixes `storage` / `bootstrap/cache` (and SQLite) permissions  
8. Reloads PHP-FPM  
9. Restarts `av-asset-manager-queue` when `/etc/systemd/system/av-asset-manager-queue.service` exists. Restart waits until the current job finishes, so a backup already in progress can hold the script for up to an hour. If the unit is not installed, the script says Admin → Storage backups stay queued until you add it  
10. Brings the site back up (also on script failure / Ctrl+C via trap)

**Always run migrations after pulling code.** Skipping `migrate` breaks asset list pages once the app expects columns such as `users.preferences`.

---

## Manual equivalent

```bash
cd /var/www/av-asset-manager
php artisan down --redirect=/ --render="errors.503" --retry=60 --refresh=15
git pull
composer install --no-dev --optimize-autoloader
npm ci && npm run build
php artisan migrate --force
php artisan config:cache
php artisan route:cache
php artisan view:cache
sudo chown -R www-data:www-data storage bootstrap/cache
sudo systemctl reload php8.5-fpm
sudo systemctl restart av-asset-manager-queue
php artisan up
```

Restart the queue unit only when it is installed. A restart waits for the job already running.

If artisan fails because of ownership, reset for the deploy user, then re-run the update script (it restores `www-data` on writable paths):

```bash
cd /var/www/av-asset-manager
sudo chown -R $USER:$USER .
chmod -R 755 .
sudo bash scripts/update.sh
```

---

## Schema notes (additive)

| Concern | Effect on existing installs |
|---------|-----------------------------|
| `users.preferences` | Added by migrate; null means default asset table columns |
| Asset **History** tab | Uses existing `audit_logs`; no new tables |
| Frontend columns / History UI | Served after `npm run build` |

Optional: after migrate, re-apply audit_logs privilege revoke if DB grants were reset — [[Security-hardening]].

Do **not** grant `UPDATE`/`DELETE` on `audit_logs` to the app DB user.

---

## After each update (checklist)

- [ ] Site exits maintenance; `/up` OK  
- [ ] `APP_DEBUG` still `false`; `ALLOW_REGISTRATION` still `false`  
- [ ] Spot-check login (password and SSO if used)  
- [ ] Spot-check Scan on a trusted phone  
- [ ] Cron and `queue:work` still running — [[Cron-queue-and-monitoring]]  
- [ ] Announce staff-facing changes — [[Communicating-upgrades]]  
- [ ] If TLS leaf is near expiry, renew before the window closes — [[Self-signed-TLS-and-device-trust]]

---

## Related

* [[Deploy-Ubuntu-Nginx]]
* [[Communicating-upgrades]]
* [[Environment-variables]]
* [[Disaster-recovery]]
* [[Troubleshooting]]
