# Data standards

**Who this is for:** Inventory leads and champions who set catalogue rules before training and cutover.

**What you will achieve:** One agreed way to use barcodes, status, locations, and list names so scans hit the right asset and Compare stays trustworthy.

---

## Why standards matter

Dirty or inconsistent data burns trust in training and on the floor. Gate large rollouts until the pilot scope meets the readiness gates on [[Organizational-change-ADKAR]] and [[Go-live-checklist]].

Terms: [[Glossary]] (**asset**, **inventory list**, **event list**, **unknown scan**, **parent / child**).

---

## 1. Identifier / barcode fields

Pick **primary scan targets** for your org and fill them consistently. The scan path prefers exact identifiers (then broader search).

| Field (typical) | Use when… |
|-----------------|-----------|
| FMI AST# (`fmi_ast`) | You already label kit with AST-style IDs |
| TP barcode | Warehouse / TP labelling is the main scan face |
| RIG tag | Rigging / touring tags are the floor truth |
| Serial number | Manufacturer serial is unique and readable |
| MAC | Networked devices where MAC is on the label |

**Rules**

1. One **primary** identifier strategy per kit family — don’t leave three half-filled fields with different meanings.
2. Labels on the physical kit must match the value in the field scanners will hit (see [[Barcode-and-scanning-hardware]]).
3. Blank primary IDs → slow stocktakes and more unknown scans. Clean before the first live session.
4. After schema or label changes, remap imports ([[Import-export-cookbook]]) and re-check a sample scan.

**Done when:** Pilot assets have the primary field populated; a phone scan of a real label opens the right asset.

---

## 2. Status vocabulary

Use status to mean the same thing across sites. Prefer [[Asset-lifecycle-and-status|lifecycle statuses]] over deleting kit you still care about historically.

| Status (typical) | Meaning for staff |
|------------------|-------------------|
| Available | Ready to use / hire |
| In Service | Being worked on (pair with Maintenance) |
| On Event | Out on a show or job |
| Maintenance / Damaged | Not hire-ready; details in Maintenance |
| Reserved | Held for a booking |
| Disposed / Lost | Left the usable fleet — keep the record + History |

**Rules**

1. Don’t invent parallel meanings in free-text notes alone — update **status** when state changes.
2. Prefer **Disposed** / **Lost** + History over hard delete for audit (delete only for true duplicates/mistakes — managers/admins).
3. Bulk status changes: agree who may do them and why ([[Find-and-update-assets]]).

---

## 3. Location tree rules

Locations are hierarchical (site → room / store → bay, etc.). Staff should be able to say the name out loud the same way the tree is built.

**Rules**

1. Names match how the warehouse talks (“Bay 3”, not cryptic codes nobody uses on the radio).
2. One place = one node. Don’t duplicate “Store A” under two sites.
3. When kit moves, update **Details → location** the same day ([[Why-daily-use-matters]]).
4. Parent/child: while **Parent asset** is set, the child uses the parent’s location. Move the parent when the case moves ([[Parent-child-and-racks]]).
5. Retire dead locations (no assets, no plans) via housekeeping — don’t leave ghost rooms that confuse filters ([[Housekeeping-checklist]]).

**Done when:** Pilot locations exist and match aisle/bay language; scanners can pick the right place without asking.

---

## 4. Naming lists

| List type | Purpose | Naming tip |
|-----------|---------|------------|
| **Inventory list** | “What we expect” for Compare | Include site/scope + purpose, e.g. `WH-A — LX fixtures expected` |
| **Event list** | “What we scanned” this session/job | Include date or show, e.g. `2026-03-12 WH-A stocktake` |

**Rules**

1. Prepare inventory + empty event lists **before** the first real session — not during ([[Stocktake-playbook]]).
2. Don’t reuse a messy event list as “expected” without cleaning membership.
3. Archive or stop using lists that no longer represent current kit ([[Housekeeping-checklist]]).

---

## 5. Item types and custom fields

1. Types cover the pilot kit; add custom fields only where you will actually filter, print, or import them.
2. Keep field sets stable before training at scale — mid-training schema thrash confuses everyone.
3. Optional modules (labels, stock, connections, RU, rigging) stay **off** until core scan → compare habit sticks ([[Preview-features]]).
4. Rack elevations: tick **Supports RU visualiser** on the rack item type, and set **RU height** on the rack asset. Half-width gear is **Width** → **Half** on the placement, with **Position** **Left** or **Right** ([[Module-RU-visualiser]]). A custom-field **Width** on a rack dimension set is a measurement, separate from that dropdown.

---

## Staff vs IT

| Staff / inventory lead | IT / Admin |
|------------------------|------------|
| Decide primary barcode field and label policy | Ensure HTTPS so cameras can scan |
| Build location tree and list names | Create users/roles; optional SSO |
| Clean IDs before import | Storage/backup; no product “aging” feature to configure |
| Enforce status meanings in training | — |

---

## Related

- [[Why-daily-use-matters]]
- [[Freshness-cadence]]
- [[Import-export-cookbook]]
- [[Barcode-and-scanning-hardware]]
- [[Asset-lifecycle-and-status]]
- [[Parent-child-and-racks]]
- [[Module-RU-visualiser]]
- [[Stocktake-playbook]]
- [[Glossary]]
