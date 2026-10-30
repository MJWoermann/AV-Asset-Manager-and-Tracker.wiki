# Phone and PWA setup

**Who this is for:** Scanners and champions setting up phones/tablets for stocktakes.

**What you will achieve:** Open the app over HTTPS, trust the organisation certificate if required, install the Home Screen shortcut, and confirm the camera works.

This page is **staff steps only**. Server certificates and Nginx belong to IT (Self-host TLS / MDM pages).

---

## Why this matters

Mobile browsers only allow the **camera barcode scanner** in a secure context. That means:

- Use **`https://…`** to your server.
- Plain **`http://`** on a LAN IP usually loads the page but **blocks the camera**.
- The installable PWA is a shortcut and cached shell — **scanning still needs network**. There is no offline stocktake queue.

---

## Staff checklist

### 1. Get the correct URL

1. Use the exact hostname your admin published (for example `https://av-assets.corp.local`).
2. Do not mix IP addresses, `http://`, and the official hostname — sessions and PWA install break when you switch.

**Done when:** The lock / secure indicator appears (or your IT said “trusted private CA” and the warning is gone).

### 2. Trust the certificate (if IT asks you to)

If your organisation uses a **private CA** or self-signed certificate, install and trust `ca.crt` (or the profile IT sent). Fleet devices should get this via MDM — ask IT first.

#### iPhone / iPad (Safari)

1. Open or download the CA file IT provided.
2. Allow the profile → **Settings → Profile Downloaded → Install**.
3. **Settings → General → About → Certificate Trust Settings**.
4. Enable **Full Trust** for the organisation CA.
5. Re-open the HTTPS URL in Safari.

Without Full Trust, Safari may still treat the site as untrusted and the camera may fail.

#### Android (Chrome)

1. Transfer the CA file.
2. **Settings → Security** (wording varies) → **Install a certificate → CA certificate**.
3. Open the HTTPS URL in Chrome without repeatedly bypassing a warning.
4. Open **Scan** and allow the camera.

Managed phones that block user CAs need IT / MDM — you cannot fix that from the Scan page.

### 3. Sign in once in the browser

1. Sign in with your account.
2. Confirm Dashboard or Scan loads.

On a phone, open the menu to reach Scan, Assets, Lists, and Reports:

![Mobile navigation drawer showing Dashboard, Scan, Assets, Lists, Reports, and Data sections](images/mobile-nav-menu.png)

### 4. Add to Home Screen (PWA)

**iOS (Safari)**

1. Tap **Share**.
2. **Add to Home Screen**.
3. Open the new icon for day-to-day use.

**Android (Chrome)**

1. Menu → **Install app** / **Add to Home screen** (wording varies).
2. Open the installed shortcut.

**Done when:** The Home Screen icon opens the app on `https://` without hunting bookmarks.

### 5. Prove the camera

1. Open **Scan** from the shortcut.
2. Allow camera permission.
3. Scan a known barcode or type a code as fallback.

![Scan to event on mobile: choose event and inventory lists, then Start camera or type a barcode](images/scan-to-event-mobile.png)

**Done when:** A known asset matches. If not, see Troubleshooting below before the stocktake starts.

---

## Troubleshooting (staff)

| Symptom | Likely cause | What to do |
|---------|--------------|------------|
| Camera never prompts / stays blank | Not HTTPS, or cert not trusted | Re-check URL; complete Full Trust / CA install; ask IT |
| “Not secure” every visit | CA not installed or wrong hostname | Reinstall CA; use official hostname only |
| App opens but scans do not save | Offline / Wi‑Fi drop | Rejoin warehouse Wi‑Fi; retry — nothing queues offline |
| 403 after login | No role on account | Ask admin ([[Roles-and-permissions]]) |
| SSO button fails | Account not created first, or wrong redirect URL | Admin/IT — SSO only for existing users |

Keyboard-wedge USB scanners are covered in [[Barcode-and-scanning-hardware]].

---

## Related

- [[Quickstart-Scanner]]
- [[Stocktake-playbook]]
- [[Barcode-and-scanning-hardware]]
- [[FAQ]]
- [[Known-limitations]]
