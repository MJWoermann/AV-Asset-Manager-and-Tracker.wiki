# Email notifications

**Who this is for:** IT wiring mail credentials; admins enabling the email feature and templates.  
**What you will achieve:** outbound maintenance / MAC onboarding notifications and inbound helpdesk reply polling that appends Notes to asset Maintenance.

*Verified against:* Gmail app password, Outlook Graph app-only mail, and manual SMTP drivers; `email:poll-inbound` on the scheduler.

**Done when:** Admin → Email **Send test email** succeeds, and (if inbound is used) a reply to a MAC/onboarding thread appears as a Maintenance Note after the next poll.

---

## Scope

| Surface | Needs email feature? |
|---------|----------------------|
| Asset **Maintenance** tab | **No** — always available |
| Admin Email / recipients / templates / inbound | Yes — per-user developer flag `email_integration` |
| MAC onboarding checkbox on asset create | Yes — feature on + mail enabled + MAC value present |
| Outbound dispatch | Yes — feature on + mail enabled |

Secrets stay in **`.env`**. Never paste passwords or client secrets into the admin UI.

---

## Shared prerequisites

### Staff / Admin

1. Enable **Email integration** for the people who will use mail ([[Preview-features]]). Email settings need **Export columns, storage, SSO, and email settings**. Applying inbound mail needs **Apply or reject inbound email actions**.  
2. Admin → **Email**: enable integration, choose driver (`gmail` | `outlook` | `smtp`), set from overrides / mailbox / poll interval.  

![Admin Email settings: SMTP status, driver, and inbound IMAP options](images/admin-email.png)

3. Configure recipients and templates (seeded defaults exist after install/seed).  
4. Align From-address with SPF/DKIM for your domain.

### IT

1. Set `APP_URL` to the public/LAN site URL (used in `{{asset.url}}` placeholders).  
2. Put mail secrets in `.env` — [[Environment-variables]].  
3. Ensure cron runs every minute and a queue worker is available:

```bash
* * * * * cd /var/www/av-asset-manager && php artisan schedule:run >> /dev/null 2>&1
php artisan queue:work
```

Poll cadence is **Poll interval (minutes)** in Admin → Email; command is `email:poll-inbound`. Details: [[Cron-queue-and-monitoring]]. Outbound ports: [[Network-and-firewall]].

---

## A. Gmail (IT + Admin)

1. Enable 2-Step Verification on the Google/Workspace account.  
2. Create an **App Password** (not the account password).  
3. `.env` pattern:

```env
MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_SCHEME=null
MAIL_USERNAME=you@example.com
MAIL_PASSWORD=xxxx-xxxx-xxxx-xxxx
MAIL_FROM_ADDRESS="you@example.com"
MAIL_FROM_NAME="${APP_NAME}"
```

4. Admin → Email driver **Gmail**. IMAP presets: `imap.gmail.com:993` SSL; IMAP password is always `MAIL_PASSWORD`.

Watch daily send quotas and Workspace SMTP policy. “Less secure apps” messages are outdated for app-password setups.

---

## B. Outlook / Microsoft 365 Graph (IT + Admin)

Use a **dedicated** Entra app for mail when possible (separate from SSO). Mail needs **application** Graph permissions; SSO uses delegated OpenID scopes.

1. Register app → application permissions `Mail.Send` and `Mail.Read` (or least privilege for the mailbox) → **Grant admin consent**.  
2. Client secret + tenant ID + client ID into:

```env
MICROSOFT_GRAPH_CLIENT_ID=
MICROSOFT_GRAPH_CLIENT_SECRET=
MICROSOFT_GRAPH_TENANT_ID=
MAIL_FROM_ADDRESS="noreply@example.com"
MAIL_FROM_NAME="${APP_NAME}"
```

3. Admin → Email driver **Outlook**; set **Outlook mailbox UPN** and inbound folder (usually `Inbox`).

Prefer `MICROSOFT_GRAPH_*` over reusing `AZURE_*` SSO credentials.

---

## C. Manual SMTP (IT + Admin)

Use for on-prem relays, SendGrid/Mailgun SMTP, SES SMTP, etc.

| Variable | Typical |
|----------|---------|
| `MAIL_MAILER` | `smtp` |
| `MAIL_HOST` / `MAIL_PORT` | Provider host; `587` STARTTLS, `465` SMTPS, or `25` relay |
| `MAIL_USERNAME` / `MAIL_PASSWORD` | As required |
| `MAIL_FROM_ADDRESS` | Aligned with SPF/DKIM |

Admin → Email driver **SMTP**; configure IMAP host/port/encryption for inbound (password = `MAIL_PASSWORD`). Allow outbound TCP 587/465 on the host firewall.

---

## Recipients, templates, MAC onboarding (Admin)

1. **Recipients** — add IT helpdesk (role tag `it_helpdesk` is conventional).  
2. **Templates** — one active template per event key; bind recipients and required fields.  
3. **MAC onboarding** (`asset_mac_onboarding`) — on **create** only (v1), when feature + mail enabled and a MAC value is present; successful send stores an outbound thread and a short Maintenance Note.

Other event keys include maintenance log created, fault status changed, and inbound match pending/applied/rejected.

Inbound Notes with `source=email` do **not** re-trigger outbound notifications (loop guard).

---

## Inbound polling and review

1. Scheduler runs `email:poll-inbound` per poll interval.  
2. **Thread replies** (In-Reply-To / References / Graph conversation id) → auto-append Note (`auto_applied`).  
3. **Other rules** → pending in **Inbound email**; admin or inventory manager applies or rejects.  
4. Deduplication via `source_message_id`.

Non-thread asset resolution fallbacks: exact match on `fmi_ast`, `tp_barcode`, `rig_tag`, `serial_number`, `mac_address`.

---

## Troubleshooting

| Symptom | Checks |
|---------|--------|
| Email admin links 404 | Profile → enable **Email integration** |
| MAC checkbox missing | Feature on, mail enabled, MAC value typed |
| Send skipped | Recipient required fields empty |
| SMTP auth failures | App password, full email username, port/encryption |
| Graph 401/403 | Admin consent, tenant, mailbox UPN, permissions |
| Replies not logging | Cron, poll interval, helpdesk preserves Message-ID |
| Spam | SPF/DKIM; warm new senders |

---



![Email settings](images/admin-email-desktop.png)

## Related

* [[Cron-queue-and-monitoring]]
* [[Environment-variables]]
* [[Network-and-firewall]]
* [[Maintenance-and-faults]]
* [[Integrations-overview]]
* [[Troubleshooting]]
