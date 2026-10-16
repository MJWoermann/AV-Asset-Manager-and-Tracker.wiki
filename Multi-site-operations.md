# Multi-site operations

**Who this is for:** Organisations running one AV Asset Manager instance across several venues or warehouses.

**What you will achieve:** Model Site → Level → Room → Rack, name per-site champions and lists, and roll out venue by venue.

Remember: the product is **single-tenant** — one catalogue and user directory per install. Multi-site is a **process and location-tree** pattern, not separate apps per building (unless IT deliberately hosts multiple instances).

---

## Location tree

Location types in the app:

| Type | Example |
|------|---------|
| **Site** | City warehouse, Theatre A, Stadium |
| **Level** | Ground, Dock, Mezz |
| **Room** | Store 2, Amp room, LX store |
| **Rack** | Rack B12 (when the location *is* the rack position) |

### Conventions

1. Name sites the way staff say them on radio.  
2. Do not flatten everything into one long room list.  
3. Distinguish **location Rack** (where something lives) from **parent asset rack** (the physical frame that contains children) — see [[Parent-child-and-racks]].  
4. Retire dead rooms; do not leave ghost locations that break filters.

**Done when:** A scanner can pick the right place in three taps during a session.

---

## Per-site operating model

| Element | Recommendation |
|---------|----------------|
| Champion | At least one peer coach per site or shift |
| Inventory lists | Per site (or per bay) — avoid mega-lists of the whole company |
| Event lists | Include site + date in the name ([[Stocktake-playbook]]) |
| Unknown-scan owner | Inventory lead or site champion — named |
| Preview modules | Stage per team; do not force Rigging UI on a pure warehouse site |

---

## Phased venue rollout

1. **Pilot one site** with clean barcodes and a real Compare.  
2. **Soft launch** — short dual-run with the old sheet if needed.  
3. **Cutover** — app becomes record of truth for that site; retire the shadow sheet ([[Migration-from-spreadsheets]]).  
4. **Next site** only after data-readiness gates (locations, types, IDs, champions).  
5. Cross-site moves: update location (and status) the same day — chat is not the master record.

**Done when:** Each live site has a named champion, a recent Compare, and no competing spreadsheet for that scope.

---

## Transfers between sites

1. Update **location** (parent rack if applicable).  
2. Set **On Event** or transit status if your process uses it ([[Asset-lifecycle-and-status]]).  
3. Receiving site spot-scans on arrival.  
4. Fix parent/child if a case was rebuilt in transit.

---

## Related

- [[Quickstart-Inventory-Manager]]
- [[Stocktake-playbook]]
- [[Parent-child-and-racks]]
- [[Hire-and-show-kit-prep]]
- [[Migration-from-spreadsheets]]
- [[Roles-and-permissions]]
