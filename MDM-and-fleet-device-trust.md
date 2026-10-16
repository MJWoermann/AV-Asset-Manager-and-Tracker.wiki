# MDM and fleet device trust

**Who this is for:** IT / MDM admins rolling phones and tablets for warehouse scanning.  
**What you will achieve:** push the private CA (or corporate CA) so every managed device trusts HTTPS without per-device manual installs.

*Verified against:* LAN HTTPS requirement for camera scan (secure context). Product does not ship MDM profiles — this is organisational process around your CA.

**Done when:** a freshly enrolled managed phone opens `APP_URL` over HTTPS with no cert warning and **Scan → Start camera** works without staff installing a profile by hand.

---

## Why MDM matters

Without device trust:

- The Scan page may load, but the **camera fails** or shows a blank/secure-context error
- Staff bypass certificate warnings inconsistently (and some browsers block camera after a bypass)
- Every cert rotation becomes a warehouse-wide fire drill

Manual trust steps still work for a pilot — [[Self-signed-TLS-and-device-trust]] · [[Phone-and-PWA-setup]]. Fleets should use MDM.

---

## Preferred trust models

| Model | When to use |
|-------|-------------|
| **Corporate internal CA** signs the server cert; MDM already trusts that CA | Best — no app-specific CA |
| **App private CA** (`ca.crt` from the self-signed guide) pushed as a trusted root via MDM | Good when you cannot use the org CA |
| Public name + Let’s Encrypt | Fine if phones resolve and reach that name; no private CA to push |
| Per-user install of `ca.crt` | Pilot / BYOD only |

Never distribute `ca.key` or the server private key via MDM, email, or chat.

---

## What to push

1. **Root / intermediate CA** that validates the Nginx leaf (usually the private `ca.crt` or your org root).  
2. Optionally a **bookmarks / managed home-screen URL** pointing at the exact `APP_URL` (scheme + host must match).  
3. Do **not** push the server leaf alone as a “user credential” and expect Chrome/Safari to trust sites signed by it the same way as a CA.

Also ensure Wi‑Fi profiles reach the host — [[Network-and-firewall]].

---

## Intune / Microsoft Endpoint (pattern)

Exact blades vary by tenant; the outcome is what matters:

1. Export `ca.crt` (Base64 / DER as your console requires).  
2. Create a **Trusted certificate** (or PKCS#7 chain) configuration profile for iOS/iPadOS and Android Enterprise.  
3. Assign to the scanner device group (warehouse / AV crew).  
4. Verify on a wipe-and-re-enrol test device: Settings shows the CA; Safari/Chrome open `https://…` cleanly.  
5. Confirm Full Trust equivalent is applied on iOS (managed trust vs user-installed profiles differ — test camera, do not stop at “profile installed”).

For Android Enterprise, prefer **system** or work-profile CA installs your console documents for Chrome trust — user-only installs are often blocked on fully managed devices.

---

## Jamf / Apple-focused fleets (pattern)

1. Upload the CA as a **Certificate** payload (PKCS#1/PKCS#12 as required — root trust, not identity for auth).  
2. Scope to scanner Smart Groups.  
3. On supervised devices, confirm Safari trusts the site without prompts.  
4. Optionally deploy a Web Clip / Managed App configuration for the HTTPS URL only (same host as `APP_URL`).

---

## Google / other Android MDM (pattern)

1. Deploy the CA under **Certificate** / **CA certificate** for the work profile or fully managed device.  
2. Confirm Chrome (not only a VPN credential store) trusts the hostname.  
3. If OEM skins differ, keep a short verification SOP for champions: open Scan, start camera, scan one known barcode.

---

## IT checklist after push

- [ ] Test device never had a manual CA install (clean enrolment)  
- [ ] `https://APP_HOST` shows lock / no warning  
- [ ] Camera preview works on Scan  
- [ ] Optional: Add to Home Screen still points at HTTPS  
- [ ] Leaf renewal plan does **not** require re-pushing the CA (only CA rotation does)  
- [ ] Lost/stolen device process includes revoke of Sanctum tokens and guest QR tokens if used — [[Account-lifecycle]] · [[Security-hardening]]

---

## Staff steps

Staff on managed devices should:

1. Use the organisational Wi‑Fi / VPN that reaches the app.  
2. Open the **official HTTPS URL** (or the MDM web clip).  
3. Sign in (password or SSO).  
4. Allow camera when prompted.

If the camera still fails: do not invent a second bookmark with `http://` or an IP. Escalate to IT with device name and screenshot — [[Troubleshooting]] · [[Support-and-escalation]].

---

## Related

* [[Self-signed-TLS-and-device-trust]]
* [[Phone-and-PWA-setup]]
* [[Network-and-firewall]]
* [[Deploy-Ubuntu-Nginx]]
* [[Go-live-checklist]]
