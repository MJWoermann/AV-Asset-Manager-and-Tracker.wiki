# REST API

**Who this is for:** integrators and IT connecting scripts or systems to the app.  
**What you will achieve:** obtain a Sanctum Bearer token and call the supported JSON endpoints with the correct role expectations.

*Verified against:* `/api` Sanctum routes (token, user, assets, lists, compare, scan).

**Done when:** `POST /api/auth/token` returns a token for a **roled** user, and a sample `GET /api/assets` succeeds with `Authorization: Bearer …`.

Prefer spreadsheet import for one-off catalogue loads — [[Integrations-overview]] · [[Import-export-cookbook]].

---

## Base URL and auth

- Base path: `{APP_URL}/api`  
- Header: `Authorization: Bearer {token}`  
- Token issuance and all authenticated routes require one of: `admin`, `inventory_manager`, `scanner`. Roleless accounts receive **403**.

`APP_URL` must be reachable from the client (same HTTPS host staff use) — [[Network-and-firewall]] · [[Environment-variables]].

---

## Obtain and revoke token

`POST /api/auth/token`  
Rate limit: **10/min**.

```json
{
  "email": "user@your.org",
  "password": "YourPassword1!",
  "device_name": "integration"
}
```

Response includes `token`. Treat it like a password.

Revoke: `DELETE /api/auth/token` (authenticated). Also revoke on offboarding — [[Account-lifecycle]].

---

## Endpoints

| Method | Path | Roles | Description |
|--------|------|-------|-------------|
| GET | `/api/user` | admin, inventory_manager, scanner | Current user + roles |
| GET | `/api/assets` | admin, inventory_manager, scanner | Paginated assets (`?q=&per_page=`) |
| GET | `/api/assets/{id}` | admin, inventory_manager, scanner | Asset detail |
| POST | `/api/assets` | admin, inventory_manager, scanner | Create asset |
| PUT | `/api/assets/{id}` | admin, inventory_manager, scanner | Update asset |
| GET | `/api/lists` | admin, inventory_manager, scanner | All lists |
| GET | `/api/lists/{id}` | admin, inventory_manager, scanner | List with items |
| POST | `/api/lists/compare` | admin, inventory_manager, scanner | Body: `scanned_list_id`, `inventory_list_id` |
| POST | `/api/scan` | admin, inventory_manager, scanner | Body: `scan_session_id`, `code`, `quantity?` |

Scan rate limit: **60/min**.

### Example — list assets

```bash
curl -sS -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Accept: application/json" \
  "https://YOUR_HOSTNAME/api/assets?q=mixer&per_page=25"
```

### Example — scan into a session

```bash
curl -sS -X POST -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"scan_session_id":1,"code":"AST-12345"}' \
  "https://YOUR_HOSTNAME/api/scan"
```

---

## Web-only features (not on this API)

| Feature | Where |
|---------|--------|
| Per-user asset table columns | Web UI preferences (`users.preferences`) — API payloads include full model fields |
| Asset **History** tab | Web UI only; audit logs append-only; not exposed for mutation via API |
| Admin Storage / SSO / Email settings | Web admin |
| Preview modules (labels, RU, connections, rigging, guest QR) | Web / feature flags |

---

## Security notes

- Prefer a dedicated integration user with the least role that works.  
- Use HTTPS only.  
- Do not embed tokens in mobile apps you cannot revoke.  
- Guest stock QR is **not** the REST API — separate bearer URLs — [[Module-Stock-consumables]].  

Broader hardening: [[Security-hardening]].

---

## Related

* [[Integrations-overview]]
* [[Account-lifecycle]]
* [[Roles-and-permissions]]
* [[Environment-variables]]
* [[Troubleshooting]]
