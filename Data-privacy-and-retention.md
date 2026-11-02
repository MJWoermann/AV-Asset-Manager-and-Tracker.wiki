# Data privacy and retention

**Who this is for:** admins, IT, and compliance/privacy contacts evaluating a commercial self-host.  
**What you will achieve:** know what personal and operational data the app stores, what it does **not** do (no per-file ACLs), and which retention decisions your organisation must set outside the product.

*Verified against:* user accounts, attachment library, append-only `audit_logs` / History, email integration threads, backup contents.

**Done when:** your org has written retention periods for accounts, audit History, attachments, and backups that match this inventory.

---

## What personal data exists

| Data | Where | Notes |
|------|-------|-------|
| User name, email, password hash | `users` | Email used for login and SSO match |
| Session / remember tokens | session store / cookies | Database sessions typical |
| Sanctum API tokens | `personal_access_tokens` | Treat as credentials |
| Actor identity on changes | `audit_logs` (History tab) | Append-only; retained after user delete |
| Notification recipient emails | Email integration tables | Helpdesk addresses |
| Outbound/inbound email metadata | Email threads / inbound rows | May include Message-IDs and snippets applied as Notes |
| Uploaded files | Attachment disk | Manuals, photos, PO notes — may contain personal or commercial-sensitive content |

Asset catalogue fields (serials, barcodes, locations) are primarily **equipment** data but can become personal if you store names in free-text notes — set team standards in [[Data-standards]].

---

## Access control realities

- Access is by **app role**, not by per-asset ACL.  
- Any user with an app role may search/download/thumbnail files the product exposes — **no per-file ownership ACLs**. Acceptable for many AV warehouses; call it out in DPIA if you store highly sensitive documents.  
- Guest stock QR is unauthenticated to anyone with the URL — [[Module-Stock-consumables]] · [[Known-limitations]].  
- Roleless accounts are blocked (403) — [[Roles-and-permissions]].

---

## Audit / History growth

- History is append-only by design; DB grants should revoke UPDATE/DELETE on `audit_logs` — [[Security-hardening]].  
- Over years, audit volume can dominate database size — [[Hardware-sizing]].  
- There is **no** built-in “purge History older than N days” UI. Retention of audit data is an organisational decision (keep forever vs export+archive vs future engineering). Document your choice.

---

## Backups and exports

- Backups include a SQL dump (password hashes, the `sessions` table, and the other dumped tables) and attachment blobs. Treat the disk as confidential.  
- A restore replaces every dumped table. It does not merge.  
- Spreadsheet exports and Compare PDFs leave the system — treat like production data.  
- `.env` secrets are **not** inside backup folders — keep them in a vault with its own retention — [[Backup-and-storage]] · [[Disaster-recovery]].  
- Default keep count is **7** (`backup_default_keep`, and **Keep newest** on Admin → Storage). That is a product default, not your retention policy.

---

## Email

When email integration is enabled, maintenance notifications and inbound replies can place helpdesk content onto asset Maintenance Notes. Loop guard prevents email-sourced Notes from re-firing outbound mail — [[Email-notifications]]. Disable the feature (and revoke Graph/SMTP credentials) if you do not want mailbox content in the catalogue.

---

## Suggested organisational decisions (fill in)

| Topic | Decision owner | Your policy |
|-------|----------------|-------------|
| Account offboarding timeline | HR + Admin | See [[Account-lifecycle]] |
| Attachment retention / deletion | Inventory lead | Housekeeping: [[Housekeeping-checklist]] |
| Audit / History retention | Compliance + IT | ________________ |
| Backup keep count & media encryption | IT | ________________ |
| Guest QR allowed? | Security + Inventory | ________________ |
| Export / USB handling | Security | ________________ |

Email verification is **not** used as an access control — isolated installs may have no outbound mail. Access is role-gated.

---

## Related

* [[Account-lifecycle]]
* [[Security-hardening]]
* [[Backup-and-storage]]
* [[Known-limitations]]
* [[Files-and-manuals]]
* [[FAQ]]
