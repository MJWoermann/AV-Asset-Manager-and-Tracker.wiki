# REST API

**Who this is for:** integrators and IT connecting scripts or systems to the app.  
**What you will achieve:** obtain a Sanctum Bearer token and call the supported JSON endpoints with the correct role expectations.

*Verified against:* `/api` Sanctum routes. Calls are gated by the signed-in user’s permission (see [[Roles-and-permissions]]), not by a fixed list of three role names.

**Done when:** `POST /api/auth/token` returns a token for a user with staff access, and a sample `GET /api/assets` succeeds with `Authorization: Bearer …`.

Prefer spreadsheet import for one-off catalogue loads — [[Integrations-overview]] · [[Import-export-cookbook]].

Microsoft Copilot uses a different endpoint: Passport OAuth at `/mcp/av-assets`, scope `mcp:use`. A Sanctum token from this page does not authenticate that route — [[CoPilot-MCP]].

---

## Base URL and auth

- Base path: `{APP_URL}/api`  
- Header: `Authorization: Bearer {token}`  
- Token issuance and staff API routes require **staff access**: a role other than **External repairer**, with at least one operational permission. **Administrator** always qualifies. Roleless accounts and external repairers receive **403**.  
- A custom role can call only the routes its permissions allow.  
- Optional `abilities` on the token narrows the token further. Omit `abilities` for full token access (`*`). The route still checks the user’s permission.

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

| Method | Path | Needs | Description |
|--------|------|-------|-------------|
| GET | `/api/user` | Staff access | Current user + roles |
| GET | `/api/assets` | List and view assets | Paginated assets (`?q=&per_page=`) |
| GET | `/api/assets/{id}` | List and view assets | Asset detail |
| POST | `/api/assets` | Create and update assets | Create asset |
| PUT | `/api/assets/{id}` | Create and update assets | Update asset |
| GET | `/api/lists` | List and view inventory/event lists | All lists |
| GET | `/api/lists/{id}` | List and view inventory/event lists | List with items |
| POST | `/api/lists/compare` | Compare scanned and inventory lists | Body: `scanned_list_id`, `inventory_list_id` |
| POST | `/api/scan` | Record scans into a scan session | Body: `scan_session_id`, `code`, `quantity?` |

The same API also covers scan sessions, asset history, checkouts, locations, catalogue, spares, repairs, files, import, users, departments, inbound email actions, and the preview modules (connections, stock, labels, rigging) when that feature is on. Each route uses the permission name from **Admin → Roles**. This table is the stocktake core, not the full catalogue.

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

## Not on this API

| Feature | Where |
|---------|--------|
| Per-user asset table columns | Web UI preferences. API asset payloads include the stored fields. |
| Admin Storage, SSO, and email **settings** screens | Web admin. Applying or rejecting an inbound email action is on the API when email is enabled. |
| Checkout holdings report page | Web **Reports → Checkout holdings**. Creating and returning a checkout is on the API. |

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
* [[CoPilot-MCP]]
* [[Account-lifecycle]]
* [[Roles-and-permissions]]
* [[Environment-variables]]
* [[Troubleshooting]]
