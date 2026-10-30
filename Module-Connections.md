# Module: Connections

**Who this is for:** Install / touring teams documenting ports, cable paths, and signal links between assets.

**What you will achieve:** Enable connections, define connection types, link interfaces, and use the connection map report without letting diagrams go stale.

Enablement: [[Preview-features]].

---

## Enablement

1. Enable **Asset connections** for the people who will maintain wiring data ([[Preview-features]]). Saving a link needs **Manage interfaces, connections, buses, and rack placements**.
2. Confirm the asset **Connections** tab and **Data → Connection types** appear. **Connection types** also needs **Manage interfaces, connections, buses, and rack placements**.
3. Confirm **Reports → Connection map** is available.

**Done when:** Two test assets show a link on the map report.

---

## Concepts

| Concept | Meaning |
|---------|---------|
| **Interface / port** | A named port on an asset (e.g. Dante primary, HDMI out) |
| **Connection** | A link between interfaces on **different** assets (peer must not be the same asset) |
| **Connection type** | Catalogue of link kinds (fibre, copper, control, power, etc.) under Data |
| **Connection map** | Report/visual of how kit is linked for a focus asset or filter set |

---

## Happy path

1. Create **connection types** your team actually uses (avoid a huge unused taxonomy).
2. On each device, define the **interfaces** you care about.
3. Create **connections** from interface A to peer interface B with the right type and notes (cable ID, length, loom).
4. Open **Reports → Connection map** when planning a change or diagnosing a path.
5. Update or remove links when looms are rebuilt — same day as the physical change.

**Done when:** The map matches the last known good patch, and a tech can trust it for fault-finding.

---

## Conventions for touring racks

- Model the **rack parent** and children first ([[Parent-child-and-racks]], [[Module-RU-visualiser]]).
- Document only persistent loom links, not every temporary stage jump.
- Put loom drawings in [[Files-and-manuals]] and keep the live connections for the structured graph.

---

## Risks and housekeeping

- Stale connections are worse than none — schedule a review after each major redesign.
- Do not enable for users who will never update wiring; hidden is better than wrong.
- Connection data is not a substitute for electrical certification documents.

---

## Related

- [[Preview-features]]
- [[Module-RU-visualiser]]
- [[Parent-child-and-racks]]
- [[Reports-explained]]
- [[Files-and-manuals]]
