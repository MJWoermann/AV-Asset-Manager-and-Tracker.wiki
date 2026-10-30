# Module: RU visualiser

**Who this is for:** Teams that pack touring or install racks and need a front/rear elevation, including half-width units that share one rack unit.

**What you will achieve:** Enable the Rack tab, place child gear in full, half, or third-width bays, and keep elevations aligned with parent/child reality.

Enablement: [[Preview-features]]. Modelling rules: [[Parent-child-and-racks]].

---

## Enablement

Bay width is chosen when you place gear. The item type only turns the Rack tab on. The rack asset stores how tall the frame is.

1. Turn on **RU visualiser**. Administrators tick it for themselves under **Profile → Developer features** (that checkbox only affects their account). For everyone else, an administrator ticks **RU visualiser** under **Admin → Roles → Developer features**.
2. People who save elevations also need the permission **Manage interfaces, connections, buses, and rack placements**. Inventory manager includes it by default. A Scanner role can show the Rack tab after the feature is granted and still be unable to save a placement until that permission is on the role.
3. On the rack’s item type, tick **Supports RU visualiser**. That enables a Rack tab on assets of this type for front/rear unit placements. The seeded **Rack/RoadCase** type already has this on.
4. Edit the rack asset. Under **Rack / RU**, set **RU height**. Tick **Enable rear face** when the frame has a rear elevation (“Show a separate rear elevation on the Rack tab”).
5. Open the rack asset → **Rack** tab.

If **RU height** is empty, the asset form uses a custom field named `ru` to prefill height. The seeded field set **Road Case & Rack Dimensions** includes a field named **RU** for that. The **Width** number on that same field set is the case measurement. Bay width is the **Width** dropdown on **Add placement**.

Until **RU height** is set, the Rack tab shows **Set RU height** and **Edit asset to set RU height**.

**Done when:** The Rack tab shows **RU visualiser**, the capacity, and “numbering bottom-up (RU 1 at bottom)”, and **Add placement** opens.

---

## Half-width equipment

**Who this is for:** Inventory managers placing two units side by side in one RU on the front or the rear.

**What you will achieve:** Set a placement to half width, share that RU with a second half, and recognise the messages when a bay will not fit.

### Place one half

1. Open the rack → **Rack** tab. Choose **Front** or **Rear**. **Rear** appears after **Enable rear face**.
2. Click an empty bay, or click **Add placement**. Clicking a bay fills **Start RU** with that row’s number.
3. Set **Width** to **Half**. **Position** then offers **Left** or **Right**.
4. Set **Height (RU)** to how tall the unit is. Choosing a **Child asset** prefills this from that asset’s **RU height** when it has one.
5. Set **Kind** to **Child asset** and choose the device, or **Text note** and type a **Note**.
6. Select **Place**.

The row splits into two columns. The bay label shows the span (for example 4–5 RU) plus **Left** or **Right**. RU 1 is the bottom of the frame. The name sits on the top row of the span.

A child that already belongs to another parent opens **Change parent?** Select **Confirm re-parent** to move it under this rack. **Unplaced children** lists devices already parented here with no bay yet. Use **Place** on that row.

### Share the RU with the other half

1. Place the second unit on the same **Face** and the same **Start RU**.
2. Set **Width** to **Half** and the other **Position**.
3. **Height (RU)** may differ. Where the spans overlap, the two units need different positions.
4. Select **Place**.

Clicking the empty column beside an existing half opens **Add placement** with **Width** set to **Half** and that column’s **Position**. When the neighbour is taller than 1 RU, set **Start RU** to the same start as that neighbour (the first number in its span).

**Third** uses the same form with **Left**, **Centre**, and **Right**. A shared row is one width only: half with half, or third with third.

### Move a shared row

Editing a half that shares its start RU with another half shows **Also in this row** and **Move the whole row**. That box starts ticked. Saving a new **Start RU** then moves every unit that shares that face, width, and start. Each other unit keeps its own position, height, and full depth. Untick **Move the whole row** to move only the unit you are editing, then **Save placement**.

If the new span overlaps something else, or a neighbour’s height would run past the rack, the save is rejected and the row stays put.

### Full depth

With **Enable rear face** on, a **Child asset** placement can use **Full depth**. It is stored on the front and mirrored on the rear for that same position and span. A full-depth **Left** half blocks rear-left on those RU. Rear-right stays free. A half without **Full depth** leaves the rear open.

### What fails

| What you tried | What you see |
|----------------|--------------|
| Same face, overlapping RU, and the same **Position** — or one of the units is **Width** **Full** | This placement overlaps another placement on the same face. |
| **Half** overlapping **Third** on the same face | This placement overlaps another placement on the same face. |
| **Full depth** overlapping a unit already on the front or rear for that position | This full-depth placement overlaps another placement on the front or rear face. |
| **Start RU** + **Height (RU)** past the rack’s **RU height** | Placement must fit within the rack capacity of {N} RU. |
| **Face** **Rear** while **Enable rear face** is off | Rear face placements require the rear face to be enabled on this rack. |
| **Full depth** while the rear face is off | Full-depth placements require the rear face to be enabled on this rack. |
| The same child placed twice in this rack | This asset is already placed in this rack. |
| The rack asset placed into itself | An asset cannot be placed into itself. |
| A parent of this rack placed into it | Cannot place an ancestor asset into this rack (would create a cycle). |

**Remove placement** asks you to confirm. The child asset stays under this rack and returns to **Unplaced children**.

You cannot reduce **RU height** below units that are already occupied (“Cannot reduce RU height below {N} while placements occupy those units.”). You cannot clear **Enable rear face** while a rear-face or full-depth placement still exists (“Clear rear-face and full-depth placements before disabling the rear face.”).

**Done when:** The two halves sit on the same face and start RU, one **Left** and one **Right**, and that span no longer shows an empty column between them.

---

## Conventions

1. The **parent** asset is the rack or frame; **children** are the devices in it. That link is **Parent asset** on **Edit asset** ([[Parent-child-and-racks]]). A bay is separate: **Unplaced children** are already children with no placement, and **Remove placement** leaves the parent link in place.
2. Place gear on **Front** or **Rear**. RU 1 is the bottom.
3. **Full** uses the whole row. **Half** is **Left** and **Right**. **Third** is **Left**, **Centre**, and **Right**. Matching widths with different positions share a RU. Different widths stay off the same span.
4. When the physical rack is rebuilt, update RU placement the same day (or the elevation becomes fiction).
5. Location usually follows the parent; move the rack asset when the whole frame moves.

### Touring tips

- One elevation per touring rack asset — do not reuse a template rack asset for two different physical frames.
- Print or export supporting drawings to Files if crews need paper at load-in ([[Files-and-manuals]]).
- Pair with [[Module-Connections]] only if someone owns both views.

---

## Happy path

1. Create/import the rack parent and child devices with correct parents.
2. Open the rack → **Rack** tab.
3. Place each child. For a half-width unit set **Width** to **Half** and **Position** to **Left** or **Right**, then place its partner on the other position at the same **Start RU**.
4. Scan the rack parent during stocktake to pull children ([[Stocktake-playbook]]).
5. After remodel, re-place RU before the next show.

![Rack tab RU visualiser showing front/rear elevation slots for child gear](images/asset-rack-ru-visualiser.png)

**Done when:** Elevation matches the last photo of the rack, and scan-parent expands the right children.

---

## When not to use

- Flat warehouse shelves with no RU concept — skip the module.
- Cases where you only need a packing list — an inventory list may be enough.

---



![RU visualiser](images/asset-rack-desktop.png)

## Related

- [[Preview-features]]
- [[Parent-child-and-racks]]
- [[Glossary]]
- [[Data-standards]]
- [[Module-Connections]]
- [[Stocktake-playbook]]
- [[Hire-and-show-kit-prep]]
