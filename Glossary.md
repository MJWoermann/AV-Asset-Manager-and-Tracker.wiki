# Glossary

**Who this is for:** every staff role.  
**What you will achieve:** plain-language meanings for terms used across this wiki and the app.

Jargon is defined once here. Other pages link back instead of re-explaining.

---

## Catalogue and structure

| Term | Plain meaning |
|------|----------------|
| **Asset** | One tracked item (fixture, amp, case, cable kit, etc.) with identifiers, status, location, and notes. |
| **Parent / child** | Gear inside a rack, road case, or kit. A child has one **Parent asset**. While that is set, the child uses the parent’s location. Scanning the parent adds its direct children to the event list (**Child**). A rack bay is separate. See [[Parent-child-and-racks]]. |
| **Item type** | Template for an asset (e.g. LX Fixture, Rack). Controls extra fields and optional features such as rack layout or stock counting. |
| **RU visualiser** | Rack tab elevation. RU 1 is the bottom. Each placement has a face (**Front** or **Rear**), **Start RU**, **Height (RU)**, and **Width** (**Full**, **Half**, or **Third**). **Half** uses **Left** and **Right** so two units share one RU. See [[Module-RU-visualiser]]. |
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
| **Checkout** | Record that a user or guest holds a unit (**Purpose**, **Expected return**, **Check out** / **Return**). **Reports → Checkout holdings** summarises what is out. See [[Find-and-update-assets]] and [[Reports-explained]]. |
| **Duplicate scan warning** | Scanning the same asset again on that event list warns you; it does not create a second row. |

---

## Records and files

| Term | Plain meaning |
|------|----------------|
| **History** | Read-only log of important changes to an asset. Cannot be edited or deleted (append-only for trust). |
| **Maintenance log** | Fault, service visit, or note on an asset, with optional attachments. People with **Create and update assets** can add; deleting a log needs **Delete assets, maintenance logs, and duplicate tools**. A repair work order is separate — [[Repairs-and-spares]]. |
| **Files library** | Central index under Data for managers to search and housekeep attachments across the system. |
| **Attachment** | Upload or external URL on an asset (or related record). Typical types: jpg, png, webp, pdf, docx, xlsx, csv — up to **25 MB** per file. |

---

## Access and hosting

| Term | Plain meaning |
|------|----------------|
| **Role** | One role per user. Built-in roles are **Administrator**, **Inventory manager**, **Scanner**, and **External repairer**. Admins can add custom roles under **Admin → Roles**. Users without a role get **403**. See [[Roles-and-permissions]]. |
| **Department** | Boundary for operational records (assets, lists, scans, files, spares). Locations and the catalogue stay shared. Non-admins only see departments ticked on their user. See [[Roles-and-permissions]]. |
| **External repairer** | Built-in role that only opens repairs assigned to that person, plus **Details** and **Maintenance** on those assets. See [[Repairs-and-spares]]. |
| **SSO** | Optional Google or Microsoft sign-in for **existing** users only. Admins create accounts first; there is no just-in-time user creation from SSO. |
| **PWA** | Progressive Web App — installable shortcut on phone/tablet. Shell assets may cache; **data operations require being online**. |
| **Secure context / HTTPS** | Browsers only allow the camera scanner over HTTPS. Plain HTTP to a LAN host shows a blank or blocked camera. |
| **Preview / developer features** | Optional modules (connections, RU visualiser, labels, stock, etc.). Administrators tick their own flags under Profile → Developer features. Other users receive them from Admin → Roles. The role also needs the matching permission before those screens save. Until enabled, related menus and tabs stay hidden. See [[Preview-features]]. |
| **Kanban tag / guest stock QR** | Printed QR for one consumable (**kanban-a** and **kanban-b** are two tags for the same item). The code opens **Kanban stock update** without a login and changes **On hand** (**Count**, **Restock**, or **Breakage**). It is not an asset barcode, and it does not go on an event list. Treat the live tag like a key. See [[Module-Stock-consumables]]. |
| **REST API** | Bearer-token HTTP API for integrations (assets, lists, compare, scan). See [[REST-API]]. |
| **CoPilot MCP** | Microsoft Copilot Studio connection to this app over MCP at `/mcp/av-assets`. Staff authorize with Passport; actions use their role and department. See [[CoPilot-MCP]]. |

---

## Related

* [[Start-here]]
* [[Roles-and-permissions]]
* [[FAQ]]
* [[Known-limitations]]
