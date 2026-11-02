# Deploy on Ubuntu + Nginx

**Who this is for:** commercial IT installing AV Asset Manager on a dedicated LAN host.  
**What you will achieve:** a production LEMP stack (Nginx, PHP-FPM, MariaDB) with the app reachable over HTTPS, first admin created, and cron/queue ready for backups and optional email.

*Verified against:* current LEMP deploy path (Ubuntu 26.04 LTS / PHP 8.5-FPM in the source guide). Adjust package names if your image uses a different PHP minor.

**Done when:** staff can open `https://YOUR_HOSTNAME`, sign in as the first admin, and a test phone can start the Scan camera (after TLS trust — see [[Self-signed-TLS-and-device-trust]]).

---

## Prerequisites

| Need | Notes |
|------|--------|
| Dedicated Ubuntu host/VM | Prefer specs in [[Hardware-sizing]] |
| Hostname / DNS | Stable name staff will type (not a raw IP if you can avoid it) |
| Deploy user with sudo | Owns the app tree; `www-data` runs PHP-FPM |
| Outbound HTTPS (optional) | Needed for SSO IdPs, Graph mail, `composer`/`npm` installs |

---

## 1. System packages (IT)

```bash
sudo apt update
sudo apt install -y nginx mariadb-server composer git unzip curl \
  php8.5-fpm php8.5-cli php8.5-mysql php8.5-xml php8.5-mbstring \
  php8.5-curl php8.5-zip php8.5-gd php8.5-bcmath php8.5-intl

# Node 20 LTS (frontend build)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

---

## 2. MariaDB (IT)

```bash
sudo mysql -e "CREATE DATABASE av_assets CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
sudo mysql -e "CREATE USER 'av_app'@'localhost' IDENTIFIED BY 'STRONG_PASSWORD_HERE';"
sudo mysql -e "GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, INDEX, ALTER, REFERENCES ON av_assets.* TO 'av_app'@'localhost';"
sudo mysql -e "FLUSH PRIVILEGES;"
```

Bind MariaDB to localhost only (`bind-address = 127.0.0.1` in `/etc/mysql/mariadb.conf.d/50-server.cnf`).

**Optional — immutable audit:** after the first migrate, revoke UPDATE/DELETE on `audit_logs`:

```sql
REVOKE UPDATE, DELETE ON av_assets.audit_logs FROM 'av_app'@'localhost';
GRANT SELECT, INSERT ON av_assets.audit_logs TO 'av_app'@'localhost';
FLUSH PRIVILEGES;
```

---

## 3. Application code (IT)

```bash
sudo mkdir -p /var/www/av-asset-manager
sudo chown $USER:www-data /var/www/av-asset-manager
cd /var/www/av-asset-manager
git clone <YOUR_REPO_URL> .
composer install --no-dev --optimize-autoloader
cp .env.example .env
php artisan key:generate
```

Edit `.env` for production (never paste real secrets into tickets or the wiki):

```env
APP_NAME="AV Asset Manager"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://YOUR_HOSTNAME

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=av_assets
DB_USERNAME=av_app
DB_PASSWORD=STRONG_PASSWORD_HERE

SESSION_SECURE_COOKIE=true
FILESYSTEM_DISK=local
ALLOW_REGISTRATION=false
```

If you briefly bootstrap on HTTP before certificates exist, use `APP_URL=http://…` and `SESSION_SECURE_COOKIE=false`, then switch both when TLS is live and run `php artisan config:cache`. Full variable reference: [[Environment-variables]].

```bash
npm ci
npm run build
# Password ≥8 chars, one uppercase, and one number or symbol
php artisan app:install --email=admin@your.org --password='ChooseAStrongPassword1!'
# If install fails mid-way: php artisan db:wipe --force then retry
php artisan storage:link
sudo chown -R www-data:www-data storage bootstrap/cache
sudo chmod -R ug+rwx storage bootstrap/cache
```

Rotate the install password after first login. Password policy details: [[Roles-and-permissions]].

### Optional integrations (configure after core works)

| Feature | Where | Guide |
|---------|--------|-------|
| Google / Microsoft SSO | `.env` secrets + Admin → SSO | [[SSO-Google-and-Microsoft]] |
| Email notifications | `.env` + Admin → Email + feature flag | [[Email-notifications]] |
| Remote attachments / backups | `ATTACHMENTS_DISK` / `BACKUP_DISK` | [[Backup-and-storage]] |

SSO signs in **existing** users only. Email needs `schedule:run`. Mail is not a queue job — [[Cron-queue-and-monitoring]].

---

## 4. Nginx site (IT)

```bash
cd /var/www/av-asset-manager/
sudo cp nginx.example /etc/nginx/sites-available/av-asset-manager
# edit server_name; keep root pointing at …/public
```

Key points in the site:

- Docroot is **`public/`** only  
- `client_max_body_size 25M` (match PHP upload limits)  
- PHP via `unix:/run/php/php8.5-fpm.sock`  
- Dotfiles denied except `.well-known`

```bash
sudo ln -s /etc/nginx/sites-available/av-asset-manager /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl enable nginx php8.5-fpm mariadb
```

### 4a. HTTPS (required for mobile scanning)

Phone/tablet cameras need a **secure context**. HTTP to a LAN IP is not enough even if the page loads.

| Situation | Approach |
|-----------|----------|
| No public DNS (typical LAN) | Private CA + server cert + device trust — [[Self-signed-TLS-and-device-trust]] |
| Public DNS for ACME | Certbot: `sudo apt install certbot python3-certbot-nginx` then `sudo certbot --nginx` |
| Corporate CA / MDM | Issue server cert from IT; push CA via MDM — [[MDM-and-fleet-device-trust]] |

Repo helper: `nginx-ssl.example`

```bash
sudo cp /var/www/av-asset-manager/nginx-ssl.example /etc/nginx/sites-available/av-asset-manager
# edit server_name + ssl_certificate paths
sudo nginx -t && sudo systemctl reload nginx
cd /var/www/av-asset-manager && php artisan config:cache
```

Firewall and staff Wi‑Fi reachability: [[Network-and-firewall]].

---

## 5. PHP-FPM tuning (~20 concurrent users)

See [[Hardware-sizing]] for host CPU/RAM. In `/etc/php/8.5/fpm/pool.d/www.conf`:

```ini
pm = dynamic
pm.max_children = 40
pm.start_servers = 8
pm.min_spare_servers = 4
pm.max_spare_servers = 16
```

```bash
sudo systemctl restart php8.5-fpm
```

---

## 6. Firewall (minimal first boot)

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

For production, restrict sources to staff subnets and admin SSH only — [[Network-and-firewall]] · [[Security-hardening]].

---

## 7. Cron and queue (IT — do not skip)

Nightly `app:backup` is `schedule:run` at **02:15 UTC** as `www-data` when `BACKUP_DISK` is set. It does not use the queue.

```bash
sudo crontab -u www-data -e
```

```bash
* * * * * cd /var/www/av-asset-manager && php artisan schedule:run >> /dev/null 2>&1
```

On-demand backup, restore, and attachment migration use the queue. Mail is not a queue job. Run a long-lived worker:

```bash
php artisan queue:work
```

(Use systemd or supervisor in production.) Details: [[Cron-queue-and-monitoring]].

---

## 8. Updates later

Prefer the one-shot script — [[Upgrades-and-updates]]:

```bash
sudo bash /var/www/av-asset-manager/scripts/update.sh
```

Always run migrations after pulling code.

---

## Security checklist (go-live)

- [ ] `APP_DEBUG=false`, `ALLOW_REGISTRATION=false`
- [ ] Every user has an app role (built-in or custom). Roleless accounts get **403** ([[Roles-and-permissions]])
- [ ] Strong DB password; MariaDB on localhost; dedicated DB user
- [ ] HTTPS live; `APP_URL` is `https://…`; `SESSION_SECURE_COOKIE=true`
- [ ] Test phone trusts CA and camera starts
- [ ] Firewall: HTTP(S) from staff subnets; SSH from admin only; no MariaDB on Wi‑Fi
- [ ] Upload limits 25MB in Nginx and PHP
- [ ] Install admin password rotated
- [ ] Backup disk / restore path known — [[Backup-and-storage]] · [[Disaster-recovery]]
- [ ] Full hardening: [[Security-hardening]]

---

## Related

* [[Hardware-sizing]]
* [[Self-signed-TLS-and-device-trust]]
* [[Network-and-firewall]]
* [[Upgrades-and-updates]]
* [[Environment-variables]]
* [[Cron-queue-and-monitoring]]
* [[Security-hardening]]
* [[Go-live-checklist]]
