# Release notes index

**Who this is for:** admins and sponsors telling staff what changed after an upgrade.  
**What you will achieve:** a living index of staff-facing notes per version, plus a copy-ready template.

Technical upgrade steps for IT live in [[Upgrades-and-updates]]. How to announce changes to the floor: [[Communicating-upgrades]].

---

## How to use this page

1. After each production upgrade, add a **new section** below (newest first).  
2. Write for scanners and managers — not for PHP/Nginx internals.  
3. Call out anything that breaks habits: PWA refresh, certificate renewals, role changes, preview feature flags, import column behaviour.  
4. Link deeper wiki pages instead of pasting full SOPs.

---

## Staff-facing notes (newest first)

### Template — copy for each release

```markdown
### vX.Y.Z — YYYY-MM-DD

**Who should read this:** [all staff / scanners / managers / admins]

**Summary**
- One or two sentences: why this release matters on the floor.

**What changed for you**
- …
- …

**What you may need to do**
- [ ] Refresh the PWA / clear site data if the UI looks stuck
- [ ] Re-trust or renew HTTPS certificate on phones (if IT rotated certs)
- [ ] …
- [ ] Ask your champion if unsure

**Known issues / limits**
- Link [[Known-limitations]] or a short bullet

**Owner for questions:** [name]
```

### Placeholder — no staff releases recorded yet

_When your organisation ships its first wiki-tracked release, replace this placeholder with a filled template block above._

| Version | Date | Audience | One-line summary |
|---------|------|----------|------------------|
| — | — | — | Add rows as releases ship |

---

## Suggested announcement channels

| Channel | When |
|---------|------|
| Short all-staff email / Slack | After `update.sh` (or equivalent) succeeds and smoke tests pass |
| Champion huddle | Same day as first stocktake on the new build |
| This index | Always — so late joiners can catch up |

Copy-ready awareness language: [[Organizational-change-ADKAR]] · [[Communicating-upgrades]].

---

## Related

* [[Communicating-upgrades]]
* [[Upgrades-and-updates]]
* [[Known-limitations]]
* [[Wiki-maintenance]]
* [[FAQ]]
