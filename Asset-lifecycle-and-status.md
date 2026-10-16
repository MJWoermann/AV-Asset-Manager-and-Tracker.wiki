# Asset lifecycle and status

**Who this is for:** Everyone who changes asset status; managers setting bulk-update rules.

**What you will achieve:** Pick the right status, prefer Disposed/Lost over silent deletes, and keep History trustworthy.

Editing how-to: [[Find-and-update-assets]]. Faults: [[Maintenance-and-faults]].

---

## Status values

The app uses these statuses (labels as shown in the UI):

| Status | Meaning | Typical triggers |
|--------|---------|------------------|
| **Available** | Ready for hire, show, or shelf use | Returned, repaired, newly received |
| **In Service** | Deployed in a fixed/install or ongoing service context | Installed in a room; long-running duty |
| **On Event** | Out on a show, hire, or active job | Load-out complete; scan session default |
| **Maintenance** | Intentionally in the workshop / repair cycle | Booked for service; waiting parts |
| **Damaged** | Known damage; do not send without review | Fault found on stocktake or return |
| **Reserved** | Held for a person, show, or date | Soft hold before load-out |
| **Lost** | Cannot be found after investigation | Exhausted search; still need audit trail |
| **Disposed** | Formally written off / recycled / sold | End of life — keep the record |

---

## Decision tree

1. **Can we use it today for a normal job?** → **Available** (or **Reserved** if held).  
2. **Is it out on a show/hire?** → **On Event**.  
3. **Is it installed or on long duty (not a transient show)?** → **In Service**.  
4. **Is it in the workshop on purpose?** → **Maintenance** + Service log.  
5. **Is it broken or unsafe?** → **Damaged** + **Fault** log.  
6. **Are we holding it for a named job?** → **Reserved**.  
7. **Is it gone but we still need the history?** → **Lost** (not delete).  
8. **Is it end-of-life and approved to write off?** → **Disposed** (not delete).  
9. **Is the row a duplicate or import mistake with no audit value?** → Hard **delete** (managers/admins only).

**Done when:** Status matches how a stranger would treat the physical item tomorrow morning.

---

## Prefer Disposed / Lost over delete

| Prefer | Why |
|--------|-----|
| **Disposed** / **Lost** + History | Audit, insurance, “what happened to AST#…?” |
| Hard **delete** | True duplicates, test rows, irreparable import mistakes |

History is append-only. Deleting an asset removes it from the catalogue and is the wrong tool for “missing on the day.”

---

## Bulk status etiquette

1. Filter to the exact set first.  
2. Announce large bulk changes to champions (e.g. whole truck → On Event).  
3. Pair Damaged/Maintenance bulk changes with Maintenance logs where practical.  
4. Do not bulk-Disposed without a write-off decision.  
5. Spot-check after save.

Scan sessions can optionally apply a default status to scanned parents (and children when set) — only use that when the manager briefed it ([[Stocktake-playbook]]).

---

## Related

- [[Find-and-update-assets]]
- [[Maintenance-and-faults]]
- [[Hire-and-show-kit-prep]]
- [[Stocktake-playbook]]
- [[Import-export-cookbook]]
- [[Glossary]]
