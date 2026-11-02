# Environment variables

**Who this is for:** IT editing production `.env` on the LEMP host.  
**What you will achieve:** a single reference for production-critical variables — **names and purpose only**, never real secret values.

*Verified against:* project `.env.example` and production notes in deploy/SSO/email/storage docs.

**Done when:** production `.env` matches this table for your chosen features, `APP_DEBUG=false`, and `php artisan config:cache` has been run after the last change.

---

## Rules

1. Copy from `.env.example`; fill secrets from your vault — **do not paste secrets into the wiki, tickets, or chat**.  
2. After changes on a cached production host: `php artisan config:cache` (or `scripts/update.sh`).  
3. UI toggles (SSO domains, email driver, etc.) live in the database — credentials stay in `.env`.

---

## Core application

| Variable | Production guidance |
|----------|---------------------|
| `APP_NAME` | Display name |
| `APP_ENV` | `production` |
| `APP_KEY` | Generated once (`php artisan key:generate`); rotate only with planned session invalidation |
| `APP_DEBUG` | **`false`** |
| `APP_URL` | Exact URL staff use (`https://hostname`) — PWA, API, SSO callbacks, guest QR, email links |
| `APP_VERSION` | Optional UI commit label |
| `ALLOW_REGISTRATION` | **`false`** (default). Create users via Admin or `app:install` |
| `STOCK_GUEST_ENABLED` | `true`/`false` — set **`false`** to 404 guest Kanban QR routes |
| `LOG_LEVEL` | Prefer `warning` in production |

---

## Database and session

| Variable | Production guidance |
|----------|---------------------|
| `DB_CONNECTION` | `mysql` (prefer MariaDB over SQLite) |
| `DB_HOST` / `DB_PORT` / `DB_DATABASE` / `DB_USERNAME` / `DB_PASSWORD` | Localhost MariaDB; dedicated `av_app` user |
| `SESSION_DRIVER` | `database` |
| `SESSION_LIFETIME` | Minutes (default 120) |
| `SESSION_SECURE_COOKIE` | **`true`** after HTTPS |
| `SESSION_ENCRYPT` | Optional extra layer |
| `SESSION_SAME_SITE` | Typically `lax` |

---

## Files, attachments, backups

| Variable | Purpose |
|----------|---------|
| `FILESYSTEM_DISK` | Default Laravel disk (often `local`) |
| `ATTACHMENTS_DISK` | `local` \| `qnap` \| `sharepoint` |
| `BACKUP_DISK` | Optional. When set, `schedule:run` runs nightly `app:backup` at 02:15 UTC |
| `QNAP_DRIVER` | `mount` \| `sftp` \| `s3` |
| `QNAP_MOUNT_PATH` | Host path for mount mode |
| `QNAP_THROW` | Prefer `true` in production |
| `QNAP_SFTP_*` / `QNAP_S3_*` | Credentials for SFTP/S3 modes |
| `GRAPH_CLIENT_ID` / `GRAPH_CLIENT_SECRET` / `GRAPH_TENANT_ID` | SharePoint app-only |
| `SHAREPOINT_DRIVE_ID` / `SHAREPOINT_PREFIX` / `SHAREPOINT_ROOT_ITEM_ID` | Library targeting |
| `SHAREPOINT_THROW` | Prefer `true` in production |

Details: [[Backup-and-storage]].

---

## Queue and cache

| Variable | Production guidance |
|----------|---------------------|
| `QUEUE_CONNECTION` | `database` (typical) |
| `DB_QUEUE_RETRY_AFTER` | **3900**. Must stay above the worker `--timeout=3600` so a long backup, restore, or migrate job is not reserved twice |
| `PERF_BACKUP_DEFAULT_KEEP` | Default **7**. Used when CLI `--keep` or Admin → Storage **Keep newest** is left at the default |
| `PERF_BACKUP_FORCE_QUEUE` | Default **true**. Hides the queue checkbox so **Backup now** and **Restore latest backup** queue |
| `PERF_MIGRATE_FORCE_QUEUE` | Default **true**. Admin → Storage attachment migration always queues |
| `PERF_THROTTLE_BACKUP` | Default **3** per minute for the `backup` rate limiter (backup and migrate) |
| `CACHE_STORE` | `database` (typical) |

Workers: [[Cron-queue-and-monitoring]]. Disk setup: [[Backup-and-storage]]. Runtime overrides of the `PERF_*` backup keys (without editing `.env`) use `php artisan app:performance-limits`. Turning `backup_force_queue` or `migrate_force_queue` off is break-glass on a shared host — [[Security-hardening]].

---

## Mail (Laravel + email integration)

| Variable | Purpose |
|----------|---------|
| `MAIL_MAILER` / `MAIL_HOST` / `MAIL_PORT` / `MAIL_SCHEME` | Transport |
| `MAIL_USERNAME` / `MAIL_PASSWORD` | SMTP / Gmail app password |
| `MAIL_FROM_ADDRESS` / `MAIL_FROM_NAME` | From header |
| `MICROSOFT_GRAPH_CLIENT_ID` / `SECRET` / `TENANT_ID` | Outlook Graph mail (prefer over reusing SSO `AZURE_*`) |

Feature flag and Admin UI: [[Email-notifications]].

---

## SSO (OAuth credentials only)

| Variable | Purpose |
|----------|---------|
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` / `GOOGLE_REDIRECT_URI` | Google OAuth |
| `AZURE_CLIENT_ID` / `AZURE_CLIENT_SECRET` / `AZURE_REDIRECT_URI` / `AZURE_TENANT_ID` | Entra single-tenant |

Toggles and allowed domains are **not** in `.env` — Admin → SSO. Guide: [[SSO-Google-and-Microsoft]].

---

## CoPilot MCP (Passport)

| Variable | Purpose |
|----------|---------|
| `MCP_REDIRECT_DOMAINS` | Comma-separated redirect origins Copilot Studio may register. Leave empty until you connect Copilot. An empty list refuses every dynamic client. Do not set `*` |

Also required, already listed above: HTTPS `APP_URL`. Generate Passport keys once with `php artisan passport:keys` (files under `storage/`, not `.env`). Guide: [[CoPilot-MCP]].

---

## Optional / usually unused in LAN LEMP

`AWS_*`, Redis, Memcached, broadcast — leave defaults unless you intentionally wire them.

---

## Bootstrap vs HTTPS cutover

| Phase | `APP_URL` | `SESSION_SECURE_COOKIE` |
|-------|-----------|-------------------------|
| Temporary HTTP bootstrap | `http://…` | `false` |
| Production with TLS | `https://…` | `true` |

Then `config:cache`. TLS: [[Self-signed-TLS-and-device-trust]].

---

## Related

* [[Deploy-Ubuntu-Nginx]]
* [[Security-hardening]]
* [[SSO-Google-and-Microsoft]]
* [[CoPilot-MCP]]
* [[Email-notifications]]
* [[Backup-and-storage]]
* [[Troubleshooting]]
