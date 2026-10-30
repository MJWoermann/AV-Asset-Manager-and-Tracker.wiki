# Network and firewall

**Who this is for:** network / firewall owners placing the LEMP host on corporate LAN or staff Wi‑Fi.  
**What you will achieve:** staff phones and laptops reach the app over HTTPS; MariaDB and SSH stay off the warehouse Wi‑Fi path; outbound is limited to SSO and email when policy allows.

*Verified against:* corporate LAN / staff Wi‑Fi patterns in the hardening guide.

**Done when:** warehouse Wi‑Fi can open `APP_URL` on a phone, Scan camera works (with TLS trust), and `3306` is not reachable from staff subnets.

---

## Goal

| Direction | What should work |
|-----------|------------------|
| **Inbound (staff → host)** | Web UI, PWA shell, Sanctum `/api/*`, file downloads via the app, optional guest stock QR |
| **Inbound (Power Platform → host)** | HTTPS `POST /mcp/av-assets` and Passport `/oauth/*` when CoPilot MCP is in use — [[CoPilot-MCP]] |
| **Outbound (host → internet)** | Only what SSO and email need (Google/Microsoft OAuth; SMTP and/or Microsoft Graph) |

Do **not** put MariaDB or broad SSH on the staff Wi‑Fi path.

---

## Ports

| Port | Purpose | Who may reach it |
|------|---------|------------------|
| `443/tcp` | HTTPS (primary) | Staff Wi‑Fi / wired subnets |
| `80/tcp` | HTTP → HTTPS redirect (and optional Certbot HTTP-01) | Same staff subnets |
| `22/tcp` | SSH | Admin / jump hosts only |
| `3306` | MariaDB | **Localhost only** — never open on Wi‑Fi ACLs |

Scanning traffic should use **443**. Guest QR and API clients use the same base URL as the browser — [[Environment-variables]] (`APP_URL`).

---

## IT steps — inbound

### 1. Listen on the corporate NIC

Nginx serves 80/443 on the host’s LAN interface. Prefer a stable hostname in `server_name` and `APP_URL` — [[Deploy-Ubuntu-Nginx]].

### 2. Firewall allow from staff subnets only

Replace “allow from anywhere” with your real CIDRs:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing   # tighten outbound later if required

# SSH: admin / jump only
sudo ufw allow from STAFF_ADMIN_SUBNET_CIDR to any port 22 proto tcp

# App HTTP/HTTPS: staff Wi‑Fi (+ optional wired)
sudo ufw allow from STAFF_WIFI_SUBNET_CIDR to any port 80 proto tcp
sudo ufw allow from STAFF_WIFI_SUBNET_CIDR to any port 443 proto tcp

sudo ufw enable
sudo ufw status numbered
```

Optional Nginx deny-by-source inside `server { }`:

```nginx
allow STAFF_WIFI_SUBNET_CIDR;
deny all;
```

### 3. DNS / split horizon

Staff browsers must resolve the **same** hostname as `APP_URL`. Use internal DNS or mDNS (`*.local`). If phones cannot resolve or reach `APP_URL`, PWA, API, SSO callbacks, and guest QR break even when a laptop using a different URL works.

### 4. HTTPS on the LAN

Required for phone/tablet scanning. Corporate CA, Certbot, or private CA + device trust — [[Self-signed-TLS-and-device-trust]] · [[MDM-and-fleet-device-trust]].

---

## IT steps — outbound

| Need | Typical ports / destinations |
|------|------------------------------|
| Package updates | HTTP(S) to apt mirrors (or corporate proxy) during maintenance windows |
| SSO | Outbound HTTPS to Google / Microsoft Entra token endpoints |
| Email | SMTP `587`/`465` and/or `https://graph.microsoft.com` |
| SharePoint attachment disk | Graph HTTPS (app-only) |
| QNAP mount/SFTP | LAN only — keep on internal routes |

Illustrative harden (confirm with your IdP and mail docs):

```bash
sudo ufw default deny outgoing
sudo ufw allow out on lo
sudo ufw allow out to CORP_DNS_IP port 53
sudo ufw allow out to any port 443 proto tcp
sudo ufw allow out to any port 587 proto tcp
```

Prefer an egress allow-list or corporate proxy when IT can supply destination ranges.

**SSO note:** staff browsers talk to the IdP on the internet, then redirect back to `{APP_URL}/auth/…/callback` on the LAN (often via split DNS). The LEMP host needs outbound HTTPS for the code exchange — that is not the same as exposing the app to the public internet. [[SSO-Google-and-Microsoft]]

**Email note:** typical SMTP/Graph send and IMAP poll are **outbound from the host**. You do not open inbound mail ports on the LEMP box. [[Email-notifications]]

---

## Guest QR and API on Wi‑Fi

- Guest Kanban QR URLs are absolute links from `APP_URL`. Phones must reach that host; if unused, set `STOCK_GUEST_ENABLED=false`.  
- Sanctum Bearer clients need the same reachable base URL and a user with an app role.  
- Network restriction does not replace token hygiene (rotate/revoke lost labels).

---

## Quick checklist

- [ ] Staff Wi‑Fi can open `APP_URL` (UI, PWA, API, files; guest QR if enabled)  
- [ ] UFW/nginx allow HTTP(S) only from staff subnets; SSH only from admin/jump; MariaDB localhost-only  
- [ ] Hostname/DNS stable; `APP_URL` matches browsers; config cached  
- [ ] SSO callbacks registered to that `APP_URL`; host can reach IdP outbound  
- [ ] Email outbound only; no needless internet egress from the host  
- [ ] Camera test on warehouse Wi‑Fi after TLS trust  

---

## Related

* [[Deploy-Ubuntu-Nginx]]
* [[Security-hardening]]
* [[Self-signed-TLS-and-device-trust]]
* [[SSO-Google-and-Microsoft]]
* [[Email-notifications]]
* [[CoPilot-MCP]]
* [[Troubleshooting]]
