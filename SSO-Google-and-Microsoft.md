# SSO — Google and Microsoft

**Who this is for:** IT configuring OAuth; admins enabling providers and domains in the app.  
**What you will achieve:** “Continue with Google / Microsoft” on the login page for **existing** users whose email matches, without turning on public registration.

*Verified against:* Socialite Google + Microsoft Entra (single-tenant) flow; Admin → SSO settings.

**Done when:** an existing user with an allowed domain signs in via SSO in a private window and still has password login as break-glass.

---

## Important facts

- SSO does **not** create accounts (no JIT). Create users first — [[Account-lifecycle]].  
- Credentials live in **`.env` only**. Toggles and allowed email domains live in **Admin → SSO**.  
- Password login remains available.  
- A provider button appears only when: admin enabled it, `.env` credentials exist, **and** at least one allowed email domain is configured.

---

## Redirect URIs

`APP_URL` must match what staff type in the browser (scheme, host, port).

| Provider | Callback | Example |
|----------|----------|---------|
| Google | `{APP_URL}/auth/google/callback` | `https://assets.example.com/auth/google/callback` |
| Microsoft Entra | `{APP_URL}/auth/azure/callback` | `https://assets.example.com/auth/azure/callback` |

OAuth redirect/callback routes are rate-limited (10 requests/minute/IP).

---

## Environment variables (IT)

Never commit secrets. Names only:

```env
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI="${APP_URL}/auth/google/callback"

AZURE_CLIENT_ID=
AZURE_CLIENT_SECRET=
AZURE_REDIRECT_URI="${APP_URL}/auth/azure/callback"
AZURE_TENANT_ID=
```

| Variable | Notes |
|----------|--------|
| `GOOGLE_*` | Web application OAuth client; redirect URI must match character-for-character |
| `AZURE_CLIENT_ID` / `SECRET` | Application (client) ID and **secret value** (not secret ID) |
| `AZURE_TENANT_ID` | Directory (tenant) ID for a **single-tenant** app — do **not** use `common` or `organizations` |

After changing `.env`:

```bash
php artisan config:clear
# production after verifying:
php artisan config:cache
```

Admin → SSO shows whether credentials are detected. Full table: [[Environment-variables]].

SharePoint / Graph **application** permissions (`GRAPH_*`) are for file storage/backups — separate from interactive SSO.

---

## Google Cloud (IT)

1. Open Google Cloud Console → create/select a project.  
2. **APIs & Services → OAuth consent screen** — Internal for Workspace-only; External only if required.  
3. Scopes: standard OpenID (`openid`, `profile`, `email`) via Socialite — no custom Google API scopes for login.  
4. **Credentials → OAuth client ID → Web application** — add Authorized redirect URI `{APP_URL}/auth/google/callback`.  
5. Copy Client ID and secret into `.env`.

App behaviour:

- Email domain must be in **Allowed email domains** (suffix match on `@domain`).  
- Google must return a **verified** email.  
- If exactly one domain is whitelisted, the app sends Google’s `hd` hint (hint only; whitelist still enforced).

---

## Microsoft Entra (IT)

1. Entra admin center → **App registrations → New registration**.  
2. **Accounts in this organizational directory only (Single tenant)**.  
3. Redirect URI: platform **Web**, `{APP_URL}/auth/azure/callback`.  
4. Note Application (client) ID and Directory (tenant) ID.  
5. **Certificates & secrets → New client secret** — copy Value immediately into `AZURE_CLIENT_SECRET`.  
6. API permissions (delegated): `openid`, `profile`, `email`, `User.Read` as needed → **Grant admin consent**.

Personal Microsoft accounts are not the target; keep single-tenant + your `AZURE_TENANT_ID`.

---

## Application setup (Admin)

1. Complete host install / migrate — [[Deploy-Ubuntu-Nginx]].  
2. Set `.env` as above; reload config.  
3. Sign in as **admin** → **SSO**:  
   - Enter **Allowed email domains** (one per line, without `@`). SSO stays off while empty.  
   - Enable **Show Google** and/or **Show Microsoft**.  
   - Save; confirm credential status cards.  
4. For each person: **Admin → Users** — create user whose **email** exactly matches the IdP (case-insensitive). Assign a role.  
5. Verify in a private window: buttons appear → IdP sign-in → dashboard; password login still works.

![Admin SSO settings: credential status, provider toggles, and allowed email domains](images/admin-sso.png)

On first successful SSO login, if `email_verified_at` was empty, the app sets it.

---

## Troubleshooting

| Symptom | Check |
|---------|--------|
| No SSO buttons | Provider toggle, `.env` credentials, non-empty domain list |
| `redirect_uri_mismatch` / AADSTS50011 | IdP URI must match `APP_URL` + callback path exactly |
| “Email domain is not allowed” | Add domain part after `@` in Allowed email domains |
| “No account exists for this email” | Create user first (link-only SSO) |
| “Email must be verified” (Google) | Use verified Workspace account |
| Works locally, not production | `APP_URL=https://…`; `config:cache` after `.env` |

Do not paste client secrets into tickets. Logs: `storage/logs/laravel.log`. More: [[Troubleshooting]].

Outbound from host + split DNS: [[Network-and-firewall]].

---



![SSO settings](images/admin-sso-desktop.png)

## Related

* [[Account-lifecycle]]
* [[Roles-and-permissions]]
* [[Environment-variables]]
* [[Deploy-Ubuntu-Nginx]]
* [[Security-hardening]]
* [[Network-and-firewall]]
