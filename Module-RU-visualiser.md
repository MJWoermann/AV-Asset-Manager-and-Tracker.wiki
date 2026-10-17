# Module: RU visualiser

**Who this is for:** Teams that pack touring or install racks and need a front/rear elevation in the app.

**What you will achieve:** Enable the Rack tab, place child gear in rack-unit slots, and keep elevations aligned with parent/child reality.

Enablement: [[Preview-features]]. Modelling rules: [[Parent-child-and-racks]].

---

## Enablement

1. Enable **RU visualiser** on Profile → Developer features for users who edit elevations.
2. Ensure item types for racks have RU support enabled where your process requires it (`supports_ru_visualiser` on the item type).
3. Confirm the asset **Rack** tab appears on rack parents.

**Done when:** You can place a child into a front or rear RU slot and see it on the visualiser.

---

## Conventions

1. The **parent** asset is the rack or frame; **children** are the devices in it.
2. Place gear on **front** or **rear** faces as your shop standard dictates.
3. Respect contiguous RU heights — do not overlap slots.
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
3. Place each child in its RU slot (front/rear).
4. Scan the rack parent during stocktake to pull children ([[Stocktake-playbook]]).
5. After remodel, re-place RU before the next show.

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
- [[Module-Connections]]
- [[Stocktake-playbook]]
- [[Hire-and-show-kit-prep]]
