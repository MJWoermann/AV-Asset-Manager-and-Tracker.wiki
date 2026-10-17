# Glossary

**Who this is for:** every staff role.  
**What you will achieve:** plain-language meanings for terms used across this wiki and the app.

Jargon is defined once here. Other pages link back instead of re-explaining.

---

## Catalogue and structure

| Term | Plain meaning |
|------|----------------|
| **Asset** | One tracked item (fixture, amp, case, cable kit, etc.) with identifiers, status, location, and notes. |
| **Parent / child** | Gear inside a rack or road case: children belong to one parent and usually inherit its location. Scanning a parent can bring children onto the event list. See [[Parent-child-and-racks]]. |
| **Item type** | Template for an asset (e.g. LX Fixture, Rack). Controls extra fields and optional features such as rack layout or stock counting. |
| **Custom field set** | Extra fields you define (voltage, wattage, …) and attach to item types so every asset of that type gets the same form. |
| **Location** | Where kit lives — sites, rooms, storage areas in a hierarchy (for example Site → Level → Room → Rack). |
| **Status** | Lifecycle state of an asset (for example Available, In Service, On Event, Maintenance, Damaged, Reserved, Disposed, Lost). Prefer Disposed/Lost + History over hard delete when you need an audit trail. See [[Asset-lifecycle-and-status]]. |
| **Identifier / barcode field** | Values the scan path looks up — commonly FMI AST#, TP barcode, RIG tag, serial number, MAC. Exact matches are preferred; broader search is a fallback. |

---

## Lists and stocktake

| Term | Plain meaning |
|------|----------------|
| **Inventory list** | “What we expect” — the source or warehouse list for a stocktake. |
| **Event list** | “What we scanned” — the list filled during a stocktake or job. |
| **Scan session** | Your active scanning job: which event list to write to, and optionally which inventory list to check against. |
| **Unknown scan** | A code that did not match any asset — parked in Reports for follow-up. Do not invent assets on the floor. |
| **Compare** | Three-way report: **Matched** (on both lists), **Inventory only** (expected but not scanned), **Scanned only** (found but not on inventory). Export as Excel, CSV, or PDF. See [[Reports-explained]]. |
| **Duplicate scan warning** | Scanning the same asset again on that event list warns you; it does not create a second row. |

---

## Records and files

| Term | Plain meaning |
|------|----------------|
| **History** | Read-only log of important changes to an asset. Cannot be edited or deleted (append-only for trust). |
| **Maintenance log** | Fault, service visit, or note on an asset, with optional attachments. Scanners can add; managers can delete when appropriate. |
| **Files library** | Central index under Data for managers to search and housekeep attachments across the system. |
| **Attachment** | Upload or external URL on an asset (or related record). Typical types: jpg, png, webp, pdf, docx, xlsx, csv — up to **25 MB** per file. |

---

## Access and hosting

| Term | Plain meaning |
|------|----------------|
| **Role** | One of **Admin**, **Inventory manager**, or **Scanner**. Controls menus and actions. Users without a role get **403**. See [[Roles-and-permissions]]. |
| **Department** | Scope for operational data; non-admins only see departments they belong to. Admins manage departments under Admin → Departments. |
| **SSO** | Optional Google or Microsoft sign-in for **existing** users only. Admins create accounts first; there is no just-in-time user creation from SSO. |
| **PWA** | Progressive Web App — installable shortcut on phone/tablet. Shell assets may cache; **data operations require being online**. |
| **Secure context / HTTPS** | Browsers only allow the camera scanner over HTTPS. Plain HTTP to a LAN host shows a blank or blocked camera. |
| **Preview / developer features** | Optional modules (connections, RU visualiser, labels, stock, email, rigging) enabled per user (admin-controlled). Until enabled, related menus and tabs stay hidden. |
| **Guest stock QR** | Token URL so someone can adjust a tracked stock item without logging in (rate-limited). Treat like a physical key; disable with env if unused. See [[Module-Stock-consumables]]. |
| **REST API** | Bearer-token HTTP API for integrations (assets, lists, compare, scan). See [[REST-API]]. |

---

## Related

* [[Start-here]]
* [[Roles-and-permissions]]
* [[FAQ]]
* [[Known-limitations]]
