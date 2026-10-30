# CoPilot MCP

**Who this is for:** IT connecting Microsoft Copilot Studio to AV Asset Manager, and staff who ask that agent about kit.  
**What you will achieve:** a Copilot agent that looks up assets, runs a stocktake, and updates repairs, spares, and checkouts as the signed-in person — with the same permissions as the web app.

*Verified against:* MCP server `AV Asset Manager` at `/mcp/av-assets`, Passport OAuth (`auth:api`, scope `mcp:use`), and the tool permission checks.

**Done when:** a staff user (not **External repairer**) completes **Authorize**, and the agent can find an asset that person can already see in the web app.

There is no feature flag and no Admin toggle. The server is registered with the app. Copilot Studio still needs the host setup below before its wizard can register a client.

Spreadsheet import and the Sanctum REST API stay separate — [[Integrations-overview]] · [[REST-API]].

---

## What the agent can reach

The agent calls tools on this app. Each tool checks the same operational permission as the matching web and REST action. **Administrator** passes every operational check. A custom role passes when that permission is ticked on **Admin → Roles**.

Actions run as the person who clicked **Authorize**. Department membership still applies: a non-admin only sees departments ticked on their user. Creates use their active department.

| Staff ask | What it does | Permission |
|-----------|----------------|------------|
| Who am I, and which department is active? | Returns name, email, roles, departments | Staff access |
| Switch the active department | Saves it on the user for later creates | **Read current user** |
| Dashboard counts | Asset counts, open repairs, unknown scans | **Unknown scans, dashboard stats** |
| Find gear by FMI AST, TP barcode, rig tag, serial, or MAC | One exact match, or a search (max 50) | **List and view assets** |
| What changed on this asset? | Read-only history | **Read asset audit history** |
| Which lists do we have? | Inventory and event lists with counts | **List and view inventory/event lists** |
| Compare the stocktake | **Matched**, **Inventory only**, **Scanned only** | **Compare scanned and inventory lists** |
| Start, resume, or close a scan session | One active session for that user | **Start, update, and close scan sessions** |
| Record this barcode | Scan into that session (quantity allowed) | **Record scans into a scan session** |
| What barcodes did not match? | Open unknown scans | **Unknown scans, dashboard stats** |
| Link this unknown code to an asset | Optional: add it to the event list, or copy the code onto an empty identifier | **Update and link unknown scans** |
| Create or update an asset | Name and item type required to create | **Create and update assets** |
| Check kit out, or return it | Hire, repair, or other; guest name or a user | **Create and update assets** |
| List or open a repair | Status, steps, linked asset | **View repairs** |
| Log a fault, or change repair status | Create, or set **in progress**, **completed**, or **cancelled** | **Create and update repairs** |
| Look up a spare, or record a movement | Use, replace, restock, adjustment, or count | **List and view spares and groups** / **Record spare movements** |

A duplicate scan warns and does not add a second row, same as the web scanner. Starting a new scan session closes that user’s other **active** session, including one left open in the browser.

---

## Prerequisites

| Requirement | Why |
|-------------|-----|
| **HTTPS `APP_URL`** | Copilot Studio calls HTTPS only. Scheme, host, and port must match the origin staff and Power Platform use. |
| **Passport encryption keys** | This app is the OAuth authorization server. Keys live in `storage/oauth-private.key` and `storage/oauth-public.key`. |
| **`MCP_REDIRECT_DOMAINS`** | Comma-separated redirect origins Copilot may register. Empty refuses every dynamic client. Do not set this to `*`. |
| **Inbound HTTPS from Power Platform** | The host must accept Microsoft’s connector calls (public HTTPS, or approved private connectivity). A LAN-only box with no path from Microsoft cannot finish the wizard. |
| **Staff account** | The person who connects must already exist, hold a role other than **External repairer**, and have the permissions for the tools they will use. |
| **OAuth tables** | Shipped migrations create the `oauth_*` tables. A current `php artisan migrate` is enough. |

Optional **Continue with Microsoft** / **Continue with Google** on the login page signs the person into the app. Passport still issues the Copilot token. Do not paste `AZURE_*`, `GOOGLE_*`, or `MICROSOFT_GRAPH_*` into Copilot as the authorization server. Those are SSO and mail — [[SSO-Google-and-Microsoft]] · [[Email-notifications]].

There is no separate OAuth client to create in Admin. Copilot registers one with dynamic client registration.

---

## IT setup

### 1. Confirm the public URL

1. Set `APP_URL` to the HTTPS origin (for example `https://assets.example.com`).  
2. Trust a certificate Copilot Studio’s connector will accept. Staff-browser trust for a private CA is a different problem — [[Self-signed-TLS-and-device-trust]].  
3. Allow inbound HTTPS from Microsoft’s connector egress — [[Network-and-firewall]].

**Done when:** `APP_URL` opens over HTTPS from outside the warehouse LAN, or over the private path your Power Platform environment is allowed to use.

### 2. Passport keys

On the app host, from the application directory:

```bash
php artisan passport:keys
```

The command prints **Encryption keys generated successfully.** If it prints **Encryption keys already exist. Use the --force option to overwrite them.**, leave the existing keys. `--force` replaces them and breaks tokens already issued.

Keep both key files on the server. Do not commit them or paste them into the agent instructions.

**Done when:** `storage/oauth-private.key` and `storage/oauth-public.key` exist.

### 3. Allow Copilot’s redirect origin

In `.env`:

```env
MCP_REDIRECT_DOMAINS=https://origin-copilot-registers.example
```

Use the scheme and host Copilot Studio sends on `POST /oauth/register`, with no secret in the value. Several origins are comma-separated. The app does not ship a fixed Microsoft host list — copy the origin from the registration error or from the connection Copilot is trying to save.

After the edit, on a cached production host:

```bash
php artisan config:cache
```

Names and purpose: [[Environment-variables]].

**Done when:** dynamic registration is not refused with `redirect_uris.0 is not a permitted redirect domain.`

### 4. Add the server in Copilot Studio

In your agent:

1. Open **Tools**.  
2. **Add a tool** → **New tool** → **Model Context Protocol**.  
3. **Server name:** `AV Asset Manager`  
4. **Server description** (the orchestrator uses this to decide when to call the app):

```text
AV Asset Manager inventory for stocktake, barcode lookup, repairs, spares, and checkout.
Use for FMI/barcode/serial lookup, scan sessions, list compare, unknown-scan linking,
repair status, and hire/repair checkout — not for admin settings, SSO config, or audit edits.
```

5. **Server URL:** `https://{APP_URL host}/mcp/av-assets`  
   Example: `APP_URL=https://assets.example.com` → `https://assets.example.com/mcp/av-assets`  
6. **Authentication:** **OAuth 2.0**. **OAuth 2.0 type:** **Dynamic discovery**. Leave client ID and secret empty on this path.  
7. **Create**, and finish discovery / registration.

The app publishes discovery at `/.well-known/oauth-authorization-server` and `/.well-known/oauth-protected-resource`. Registration is `POST /oauth/register`. Sign-in is `GET /oauth/authorize`. Tokens are `POST /oauth/token`. The scope is `mcp:use` (**Use MCP server**). The grant is authorization code with PKCE (`S256`) and refresh tokens. Transport is Streamable HTTP on that one path.

**Done when:** Copilot Studio finishes discovery without an `invalid_redirect_uri` error.

### 5. Power Platform data policy

MCP in Copilot Studio goes through a Power Platform connector. A tenant data-loss-prevention policy that blocks custom connectors blocks this connection until an admin allows it in the right policy group. Review outbound HTTPS to your `APP_URL` and OAuth to this app’s Passport endpoints in the Power Platform admin center.

### 6. Fallback: Power Apps custom connector

Use this when the wizard is blocked and you need a shared connector.

1. Power Apps → **Custom connectors** → **New custom connector** → **Import OpenAPI file**.  
2. Import `docs/mcp-av-assets.openapi.yaml` from the application repository. Set `host` to the `APP_URL` hostname (no scheme). Leave the path as `/mcp/av-assets`.  
3. Set connector security to OAuth dynamic discovery / PKCE for interactive staff.  
4. In Copilot Studio: **Add a tool** → **Custom connector**, and select that connector.

**Done when:** the connector operation is `POST /mcp/av-assets` and Copilot Studio treats it as Streamable MCP.

### 7. Agent instructions

Paste into the agent instructions so it stays inside the tools:

```text
When the user starts or continues a stocktake, confirm the event list and optional inventory list,
open or resume a scan session, record each barcode, and warn on duplicates.
If a code is unknown, link it only after they confirm the asset.
When they ask for a summary, compare and report matched, inventory-only, and scanned-only.
For lookup, return identifier, description, location, status, and department.
For repairs and checkout, act only when they clearly ask and their role allows it.
Do not change audit history. If a tool is refused, say so and point them at the web app.
```

---

## Staff — connect once

1. When Copilot asks for a connection, choose **Create a new connection** and sign in with **your** account.  
2. On the app login page, use **Email** and **Password**, then **Log in**. If your admin enabled SSO, **Continue with Microsoft** or **Continue with Google** is on that same page.  
3. On **Authorize {client name}** you should see **Logged in as:** your email, and **This application will be able to: Use available MCP functionality.** The permission line is **Use MCP server**.  
4. Choose **Authorize**. **Cancel** stops the connection.  
5. Back in Copilot, **Add to agent**.

**Done when:** a question such as “find the asset with this barcode” returns that asset, and you can see the same record under **Assets**.

Ask an admin to create your user and role first. Copilot does not create accounts — [[Account-lifecycle]].

---

## Staff — day to day

Talk to the agent in plain language. You do not open **Scan** unless you want the camera.

Typical asks:

1. “Who am I, and what department am I in?”  
2. “Find the asset with this FMI / barcode / serial.”  
3. “Start a stocktake on {event list} against {inventory list}.” Then read each code. Ask for a compare when you want **Matched**, **Inventory only**, and **Scanned only**.  
4. “This code is unknown — link it to {asset name}.”  
5. “What repairs are open?” / “Log a fault on this asset.”  
6. “Check this out to {name} for hire” / “Return it.”

If you have more than one department, name the department before you create assets or start a session with no list. The agent can switch the active department only among departments you are allowed to use.

A return stays blocked while a linked repair is still open. The message is: **Return is blocked while the linked repair is still open. Complete the repair first, or return after the repair is closed.** Complete the repair in the app or through the agent first. The return tool can also send `force` to return anyway; treat that as a deliberate override, the same checkout service the web app uses.

You still need the network. Copilot does not scan the phone camera and does not work offline — [[Known-limitations]].

---

## What it cannot do

Verified from the tools that are registered:

| Limit | What to use instead |
|-------|---------------------|
| **External repairer** is refused (`Forbidden. MCP is limited to staff. external_repairer is not allowed.`) | Web **Repairs** for assigned jobs — [[Repairs-and-spares]] |
| A roleless account, or a role with no operational permission, is refused | **Admin → Roles** — [[Roles-and-permissions]] |
| A missing permission returns `Forbidden. Required permission: …` | Tick that permission, or use a role that already has it |
| Another person’s scan session returns `Scan session does not belong to you.` | Only an **Administrator** may pass another user’s session id |
| History cannot be edited or deleted. The history tool is read-only | New corrections in the app — [[Asset-lifecycle-and-status]] |
| No delete asset, no spreadsheet import or export, no file upload, no user/role admin, no SSO / storage / email settings | Web admin and [[Import-export-cookbook]] |
| No stock kanban, labels, connections, RU visualiser, or rigging tools | Those module pages |
| Guest stock QR is not an MCP login | [[Module-Stock-consumables]] |
| Sanctum tokens from **Profile → API tokens** or `POST /api/auth/token` are for `/api/*` | [[REST-API]]. This route expects a Passport token with scope `mcp:use` |
| 60 requests per minute per signed-in user on `/mcp/av-assets` | Wait and retry. HTTP 429 is the limit, not a permissions failure |

---

## Troubleshooting

| Symptom | Checks | Fix |
|---------|--------|-----|
| Wizard fails before login, `invalid_redirect_uri` or `is not a permitted redirect domain` | `MCP_REDIRECT_DOMAINS` empty, wrong host, or `config:cache` stale | Set the Copilot redirect origin (not `*`), then `php artisan config:cache` |
| `passport:keys` says keys already exist | Files under `storage/` | Leave them. Use `--force` only when you intend to invalidate existing Copilot tokens |
| Authorize page never loads / token errors | `storage/oauth-private.key` and `storage/oauth-public.key` | `php artisan passport:keys` once |
| Copilot cannot reach the server | `APP_URL` is HTTP, private LAN only, or firewall blocks Microsoft | HTTPS origin reachable from Power Platform — [[Network-and-firewall]] |
| Connector blocked by tenant policy | Power Platform DLP | Allow the connector in the business data-policy group |
| Login works, then **Cancel** | Consent page | Choose **Authorize** on **Authorize {client name}** |
| Agent says unauthenticated, or `POST /mcp/av-assets` returns **401** | Connection missing, expired, or a Sanctum Bearer token was used | Create the connection again. Sanctum tokens stay on `/api/*` |
| `Forbidden. MCP is limited to staff. external_repairer is not allowed.` | Role is **External repairer** | Use a staff role |
| `Forbidden. Required permission: …` | That box is unticked | [[Roles-and-permissions]] |
| `You cannot use that department.` or create/scan asks for an active department | Department not ticked, or no active department | **Admin → Manage users**, then ask the agent to switch department |
| `No active scan session. Call start_scan_session first.` | Scan asked before a session | Start the stocktake session, then give the code |
| `Scan session does not belong to you.` | Session id is someone else’s | Use your own session. Administrators may pass another user’s id |
| Return refused while a repair is open | Linked repair still active | Complete or cancel the repair, then return |
| Agent slows or reports rate limiting | More than 60 calls in a minute for that user | Pause. The limit is per user on `/mcp/av-assets` |
| Stocktake in the browser closed itself | A new session was started from Copilot | Expected: a new session closes your previous **active** one |

---

## Related

* [[Integrations-overview]]
* [[REST-API]]
* [[Roles-and-permissions]]
* [[SSO-Google-and-Microsoft]]
* [[Environment-variables]]
* [[Network-and-firewall]]
* [[Troubleshooting]]
* [[Known-limitations]]
