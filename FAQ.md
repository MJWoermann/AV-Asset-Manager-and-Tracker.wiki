# FAQ

**Who this is for:** scanners, managers, admins, and champions during hypercare.  
**What you will achieve:** fast answers to the gotchas that block stocktakes and sign-in — with links to the deep page when you need steps.

---

## Camera, phone, and network

### Why is the camera blank or blocked on my phone?

Browsers only allow the camera in a **secure context (HTTPS)**. Opening the app over plain `http://` on a LAN IP will fail even if the page loads.

**Staff:** use the HTTPS URL your IT gave you; accept/trust the certificate if they use a private CA.  
**IT:** [[Self-signed-TLS-and-device-trust]] · [[MDM-and-fleet-device-trust]] · [[Phone-and-PWA-setup]].

### Does the app work offline?

**No.** You can install it as a PWA (home-screen shortcut), but scanning and saving need a network connection to the server. There is no offline stocktake sync yet. See [[Known-limitations]].

### I added the app to my Home Screen — why do I still need Wi‑Fi / VPN?

The installable shell is not an offline database. Data operations always talk to the live server.

---

## Sign-in and access

### Can I sign up myself?

**No** in normal commercial installs. An admin creates your account and assigns a role. SSO (if enabled) only works **after** that account exists.

### I signed in but get 403 / “forbidden”

Your user likely has **no application role**. Ask an admin to assign one (**Administrator**, **Inventory manager**, **Scanner**, **External repairer**, or a custom role). Roleless users are blocked on purpose. An external repairer who opens Dashboard, Scan, or Assets also gets **403** — that role only reaches assigned repairs. See [[Roles-and-permissions]].

### Why doesn’t Microsoft/Google sign-in create my account?

SSO is **existing users only** — no just-in-time provisioning. Admin creates the user (matching email), then you use SSO. [[SSO-Google-and-Microsoft]].

### What are the password rules?

At least 8 characters, one uppercase letter, and one number or symbol. Examples: `Stocktake1`, `Warehouse!`. Full table: [[Roles-and-permissions]].

---

## Scanning and stocktake

### Why do I see “already on this list” / a duplicate warning?

The asset is already on the **event list**. The app **warns** you; it does **not** insert a second row. Continue scanning other kit. [[Stocktake-playbook]].

### I scanned a rack and lots of items appeared — is that a bug?

No. Scanning a **parent** (rack/container) can also add its **child** assets to the event list. [[Parent-child-and-racks]].

### What is an “unknown scan”?

The code did not match any asset. It is parked under **Reports → Unknown scans** for managers to clean up. Do not invent assets on the floor. [[Reports-explained]].

### Which barcode should we put on labels?

Prefer the identifier fields the scan path hits first: FMI AST#, TP barcode, RIG tag, serial, MAC — keep them clean and consistent. [[Barcode-and-scanning-hardware]] · [[Data-standards]].

---

## Lists, import, and Compare

### What is the difference between inventory and event lists?

**Inventory** = what you expect. **Event** = what you scanned. Compare uses both. [[Glossary]].

### Import didn’t match rows I expected

Match keys must line up (serial, FMI AST#, MAC, RIG tag, TP barcode, etc.). Blank or duplicated IDs in the sheet break matching. Use preview before process. [[Import-export-cookbook]].

### What do Compare buckets mean?

| Bucket | Meaning |
|--------|---------|
| Matched | On both scanned and inventory lists |
| Inventory only | Expected but not scanned |
| Scanned only | Found but not on the inventory list |

[[Reports-explained]].

---

## Maintenance, History, and files

### Can I edit or delete History?

**No.** History is append-only for trust and compliance.

### Who can delete a maintenance entry?

Adding a log needs **Create and update assets**. Deleting one needs **Delete assets, maintenance logs, and duplicate tools** (Inventory manager and Administrator by default). [[Maintenance-and-faults]].

### How big can uploads be?

Generally **25 MB** per file; common types include jpg, png, webp, pdf, docx, xlsx, csv. [[Files-and-manuals]].

---

## Admin and preview features

### Where did Labels / Stock / Connections / Rack go?

Those are **preview features**. Until an admin enables them for a user, menus and tabs stay hidden (URLs look “not found”). [[Preview-features]].

### Is the guest stock QR safe?

Anyone with the live token URL can adjust that stock item (rate-limited). Use only on trusted physical labels in controlled stores, or disable guest stock. [[Module-Stock-consumables]] · [[Known-limitations]].

### Can two people use the same login?

Technically possible, but you lose accountability in History and complicate offboarding. Prefer one account per person.

---

## Still stuck?

1. Champion / inventory lead for process and list questions.  
2. Admin / IT for accounts, HTTPS, and server.  
3. Ticket fields and escalation: [[Support-and-escalation]].

---

## Related

* [[Known-limitations]]
* [[Troubleshooting]]
* [[Phone-and-PWA-setup]]
* [[Roles-and-permissions]]
* [[Stocktake-playbook]]
