# Preview features

**Who this is for:** Admins and inventory leads deciding when to turn on optional modules; users who see **Developer features** on their Profile.

**What you will achieve:** Know what each flag unlocks, when orgs should enable it, and the main risks — especially guest stock QR and rigging on warehouse-only installs.

Deep SOPs: [[Module-Labels]], [[Module-Stock-consumables]], [[Module-Connections]], [[Module-RU-visualiser]], [[Module-Rigging]].

---

## How enablement works

1. Features ship in the product but stay **hidden** until enabled.
2. Administrators turn flags on for themselves under **Profile → Developer features**. The form says enabling a flag only affects that account.
3. Other users receive a feature from their role. An administrator ticks it under **Admin → Roles → Developer features**. Profile then shows a read-only list: “These features are granted by your role. Only an administrator can change them.”
4. The role also needs the matching operational permission before those screens save. For the RU visualiser, saving a placement needs **Manage interfaces, connections, buses, and rack placements**.
5. Until the feature is on, related URLs return **not found**. Ticking a feature on **External repairer** does not open those screens; that role stays on assigned repairs.

**Done when:** Only people who will maintain the module have the flag on.

![Profile page Developer features for an administrator’s own account](images/profile-developer-features.png)

Ask an admin before enabling anything in production if your organisation stages rollouts.

---

## Feature matrix

| Feature | What you get | Enable when… | Main risks |
|--------------|--------------|--------------|------------|
| **Label generator** (`shelf_tag_generator`) | Layout editor; print/PDF from Assets, lists, or Reports → Labels | Catalogue IDs are clean; you need shelf/bag tags | Wrong field on labels → bad scans forever |
| **Stock / consumables** (`stock_consumables`) | Asset **Stock** tab: quantities, movements, min/max; manager QR tools | You will count consumables on a cadence | **Guest QR** adjusts stock without login — treat like a physical key; server flag `STOCK_GUEST_ENABLED` |
| **Asset connections** (`asset_connections`) | Ports/interfaces, cable paths, Connection types under Data, Connection map report | You will keep wiring docs current | Stale maps are worse than no maps |
| **RU visualiser** (`ru_visualiser`) | Asset **Rack** tab: front/rear RU placement. **Width** can be **Full**, **Half**, or **Third** so two half-width units share one RU | Touring racks need elevations; parents/children modelled | Incomplete RU data misleads load-ins. A half cannot share its span with a third or a full-width unit. [[Module-RU-visualiser]] |
| **Email integration** (`email_integration`) | Helpdesk-style inbound/outbound hooks (when IT configured mail) | Mail + cron/queue are healthy | Mis-routed mail creating noise on assets |
| **Rigging** (`rigging`) | Rig events, checklists, motor patches, calculators, calculation logs | You run structural/rig workflows | Do **not** enable for warehouse-only inventory shops |

---

## Staging advice

1. Nail **catalogue → scan → compare → maintenance** first.
2. Add **labels** or **stock** next if they remove a spreadsheet.
3. Add **connections** / **RU** when a touring or install team will own the data.
4. Add **rigging** only with a named rigger/engineer owner.
5. Revisit flags in role reviews — turn off unused previews so the UI stays simple for scanners.

---



**Examples**

| Labels | RU visualiser | Rigging |
|--------|---------------|---------|
| ![Labels](images/labels-desktop.png) | ![Rack](images/asset-rack-desktop.png) | ![Rigging](images/rigging-desktop.png) |

## Related

- [[Quickstart-Admin]]
- [[Module-Labels]]
- [[Module-Stock-consumables]]
- [[Module-Connections]]
- [[Module-RU-visualiser]]
- [[Module-Rigging]]
- [[Known-limitations]]
- [[Roles-and-permissions]]
