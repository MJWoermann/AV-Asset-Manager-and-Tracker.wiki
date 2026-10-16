# Self-signed TLS and device trust

**Who this is for:** IT enabling HTTPS on a LAN host without public DNS; staff who must trust the CA on phones.  
**What you will achieve:** Nginx terminates TLS on port 443, Laravel uses `https://` URLs, and scanner phones trust the CA so the camera works.

*Verified against:* private CA + Nginx LEMP path used for LAN scanning.

**Done when:** a phone with the CA trusted opens `https://YOUR_HOSTNAME` with no warning, signs in, and **Scan → Start camera** shows a live preview.

---

## Why this matters

Mobile browsers treat the camera (`getUserMedia`), barcode scanning, and reliable PWA install as **secure-context** features. On phones that means **`https://…`**. Plain `http://SERVER_IP` over Wi‑Fi typically fails camera permission even when the page loads.

Prefer, when available:

1. Corporate internal CA / MDM-pushed trust — [[MDM-and-fleet-device-trust]] (best for fleets)
2. Public hostname + Let’s Encrypt / Certbot
3. This guide (private CA on the LAN)

Staff phone checklist (no sudo): [[Phone-and-PWA-setup]].

---

## What you will end up with

| Piece | Purpose |
|-------|---------|
| Private CA (or self-signed leaf) | Signs (or is) the server certificate |
| Server cert + key on the LEMP host | Nginx TLS on `443` |
| `APP_URL=https://…` and `SESSION_SECURE_COOKIE=true` | Cookies and generated URLs match HTTPS |
| CA installed + trusted on each mobile device | Safari/Chrome stop warning and allow camera / PWA |

Use a **stable hostname** (e.g. `av-assets.corp.local`) in the certificate and in `APP_URL`. Put the same name in DNS, split-horizon DNS, or hosts files so everyone resolves one URL.

---

## IT steps

### 1. Generate a private CA and server certificate

```bash
sudo mkdir -p /etc/ssl/av-asset-manager
sudo chmod 750 /etc/ssl/av-asset-manager
cd /etc/ssl/av-asset-manager

# --- Private CA (10 years) ---
sudo openssl genrsa -out ca.key 4096
sudo openssl req -x509 -new -nodes -key ca.key -sha256 -days 3650 \
  -out ca.crt \
  -subj "/CN=AV Asset Manager LAN CA"

# --- Server key + CSR ---
sudo openssl genrsa -out av-assets.key 2048

cat <<'EOF' | sudo tee av-assets.ext
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[alt_names]
DNS.1 = av-assets.corp.local
# DNS.2 = av-assets.lan
# IP.1 = 192.168.10.50
EOF

sudo openssl req -new -key av-assets.key -out av-assets.csr \
  -subj "/CN=av-assets.corp.local"

sudo openssl x509 -req -in av-assets.csr -CA ca.crt -CAkey ca.key \
  -CAcreateserial -out av-assets.crt -days 825 -sha256 \
  -extfile av-assets.ext

sudo chmod 640 av-assets.key ca.key
sudo chown root:www-data av-assets.key
```

Serve only the **leaf** (`av-assets.crt`) to browsers. Distribute **`ca.crt`** to devices. Never distribute `ca.key` or `av-assets.key`.

A leaf-only self-signed cert works for a quick test, but every renewal means re-installing on every phone. A private CA is the durable approach.

### 2. Nginx HTTPS site

```bash
sudo cp /var/www/av-asset-manager/nginx-ssl.example /etc/nginx/sites-available/av-asset-manager
# edit server_name and ssl_certificate / ssl_certificate_key paths
sudo nginx -t && sudo systemctl reload nginx
sudo ufw allow 443/tcp   # prefer source-restricted rules in production
```

HTTP should redirect to HTTPS. Prefer TLS 1.2/1.3. Enable HSTS only after every client uses HTTPS and trusts the cert.

### 3. Laravel configuration

In `.env`:

```env
APP_URL=https://av-assets.corp.local
SESSION_SECURE_COOKIE=true
```

```bash
cd /var/www/av-asset-manager
php artisan config:cache
```

If SSO is enabled, update Google/Entra redirect URIs to `https://` — [[SSO-Google-and-Microsoft]].

Staff must open **exactly** that URL (same host and scheme as `APP_URL`). Mixing HTTP, IP, and hostname breaks sessions, PWA, and OAuth.

---

## Staff / device trust steps

Until the device trusts your CA, camera scanning will not work reliably. Copy `ca.crt` via USB, secure share, or short-lived internal download — never email `ca.key`.

### iPhone / iPad (Safari)

1. Transfer `ca.crt` to the device.  
2. Open the profile → **Allow** → Settings → **Profile Downloaded** → **Install**.  
3. Settings → **General → About → Certificate Trust Settings**.  
4. Enable **Full Trust** for your CA.  
5. Open `https://av-assets.corp.local` — no persistent warning.  
6. Grant camera on Scan; optionally Add to Home Screen.

Without Full Trust, Safari may still treat the site as untrusted after the profile installs.

### Android (Chrome)

1. Transfer `ca.crt`.  
2. Settings → **Security** (or **Encryption & credentials**) → **Install a certificate** → **CA certificate**.  
3. Confirm Chrome opens the HTTPS URL without a bypass interstitial.  
4. Open Scan and allow camera.

Prefer installing as a **CA certificate**. Managed devices that block user CAs need MDM — [[MDM-and-fleet-device-trust]].

### Desktop (admin machines)

| OS | Trust path |
|----|------------|
| Windows | Install `ca.crt` → Local Machine → Trusted Root Certification Authorities |
| macOS | Keychain Access → Always Trust for SSL |
| Ubuntu desktop | Copy to `/usr/local/share/ca-certificates/` and `sudo update-ca-certificates` |

---

## Verification checklist

- [ ] HTTPS loads with no certificate warning on a trusted phone  
- [ ] Sign-in works; session persists across pages  
- [ ] **Scan → Start camera** shows live preview  
- [ ] Optional PWA opens the same HTTPS origin  
- [ ] Server smoke test: `curl -vI --cacert /etc/ssl/av-asset-manager/ca.crt https://av-assets.corp.local/up`

---

## Renewal

| Material | Typical life | Action when expired |
|----------|--------------|---------------------|
| CA | ~10 years | Re-issue CA, redistribute to **all** devices, re-sign leaf |
| Server leaf | ~825 days | Re-sign with existing CA; devices that trust the CA need **no** change |

Calendar a reminder before the leaf expires. Expired certs stop scanning hard.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Camera does nothing / “secure context” | Not HTTPS | Complete TLS; open `https://` only |
| Continual cert warning on iOS | Full Trust off | Certificate Trust Settings |
| Works on laptop, not phone | DNS / SAN mismatch | Same hostname; SAN includes that DNS/IP |
| Logged out immediately | Mixed HTTP/HTTPS or secure cookie | `SESSION_SECURE_COOKIE=true`, matching `APP_URL`, `config:cache` |
| `NET::ERR_CERT_AUTHORITY_INVALID` | Wrong file installed | Install **`ca.crt`**, not the leaf alone |
| SSO redirect mismatch | IdP still has `http://` | Update callbacks to `https://` |

More symptoms: [[Troubleshooting]].

---

## Related

* [[Phone-and-PWA-setup]]
* [[MDM-and-fleet-device-trust]]
* [[Deploy-Ubuntu-Nginx]]
* [[Network-and-firewall]]
* [[Security-hardening]]
* [[SSO-Google-and-Microsoft]]
