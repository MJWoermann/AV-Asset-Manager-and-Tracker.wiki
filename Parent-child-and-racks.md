# Parent / child and racks

**Who this is for:** Inventory managers modelling kits, road cases, and racks; scanners who see **Added … with N child asset(s).** on Scan.

**What you will achieve:** Know when to use a parent, set or clear it on one asset or in bulk, see what a stocktake scan does to children, and tell a rack bay apart from the parent link.

Related: [[Module-RU-visualiser]], [[Stocktake-playbook]], [[Find-and-update-assets]].

---

## When to use a parent

Use a **parent** asset when gear travels or stores as a unit:

| Good parents | Usually leave flat |
|--------------|--------------------|
| Touring rack frames | Individual shelf items that never travel together |
| Road cases with fixed contents | Loose cables counted as consumables ([[Module-Stock-consumables]]) |
| Kit bundles that always ship together | One-off temporary piles on a trolley |

Any item type can be a parent. There is no extra “this is a parent” tick. **Supports RU visualiser** only turns on the **Rack** tab ([[Module-RU-visualiser]]).

A child has **one** parent. **Parent asset** on **Edit asset** and in **Bulk edit** only offers assets that are not already children, so those screens build one level (case → devices). **Scan** can assign gear under an asset that is already a child, which adds another level. Keep that shallow: a stocktake scan of a parent adds its **direct** children only, not grandchildren.

For racks with elevations, the **Rack** tab shows how children sit in the frame. A bay is not the parent link — see [Placement is not parenting](#placement-is-not-parenting). Two half-width units share one RU when **Width** is **Half** and **Position** is **Left** and **Right** — [[Module-RU-visualiser]]:

![RU visualiser on a rack parent asset with placed child gear](images/asset-rack-ru-visualiser.png)

---

## Set or clear the parent

### One asset

1. Open the child asset → **Edit**. The page title is **Edit asset** (or **New asset** when you are creating it).
2. In **Parent asset**, search by name, ID#, or barcode. The list only includes assets that do not already have a parent.
3. **Save**. You should see **Asset updated.**
4. On **Details**, **Parent** is a link to that case or rack. Open the parent: **Child assets** lists the device.

To clear it: **Edit**, select the **×** beside **Parent asset**, then **Save**. The child stays at the location it last inherited.

**Done when:** **Details** on the child shows the right **Parent**, or no **Parent** line after you cleared it.

The parent and child must share a department. Otherwise save fails with **Parent asset must belong to the same department.**

### Several assets

1. Open **Assets**, or open the list you are working in.
2. Tick the children. Open **Bulk edit**.
3. Under **Parent asset**, tick **Update parent** and search for the case or rack. To remove the link, tick **Clear parent** instead (ticking one clears the other).
4. **Apply bulk update**.

If the parent is one of the ticked rows, you see **Parent asset cannot be one of the selected assets.**

Changing **Department** (administrators only) on a child alone also clears its parent. The panel says **Child assets follow the parent. Moving a child alone clears its parent link.**

### Scan loose gear into a case

Use this when the devices are not linked yet and you have them in your hands. This is not the same as scanning the case barcode during a stocktake (that step only pulls children that are already linked).

1. Open the case or rack and select **Scan children**. If a session is already open, you see **Next scans will be assigned as children of** that asset’s name.
2. Or open **Scan** (page title **Scan to event**). Set **Assign scanned assets as children of**. Tick **Replace existing parent** only when gear should leave its current case without an extra confirm. **Start scanning**, or **Update lists** if the session is already open.
3. The session states: **Scanned assets will be assigned as children of** that name **and will take that parent's location.**
4. Scan each device. You should see **Assigned** the device name **as a child of** the case name. If it is already under that parent: **Already a child of** that name.
5. If it belongs to a different parent and **Replace existing parent** is off, it stays put. The line names both parents and ends with **Confirm to assign it under** the session parent. Select **Assign under** and the session parent’s name.
6. **Save & close** when that case is finished.

A scan that would put an asset under itself says **Cannot assign** that name **as a child of itself.** A loop says **that would create a cycle.** Another department says **belongs to another department and was not assigned as a child.**

On **Assets → Duplicates**, a duplicate group can use **Make parent/child…**, choose **Parent asset**, then **Link as parent/child**. That dialog says children inherit the parent’s location and department, existing parents are replaced, and cycles are blocked.

---

## Location

- Saving a child copies the parent’s **Location** onto the child. The **Location** field on the child is replaced by the parent’s location while **Parent asset** is set.
- When the whole case or rack moves, change **Location** on the **parent**. Its children follow, including children of those children.
- Clearing the parent leaves the child at that last location. It does not jump back to an older place.
- On **Scan**, **Location for next items** is written only onto a scanned asset that has **no** parent. A child keeps the parent’s location. The unknown-scan link dialog says the same: **child assets keep their parent's location.**
- If **Assign scanned assets as children of** is set, the new child takes the **parent’s** location, not **Location for next items**.
- **Status for next items**, when it is not **— No change**, is applied to the scanned asset and to its direct children.

**Done when:** Opening any child shows the same location as its parent, not a bay it left last year.

---

## What a stocktake scan of the parent does

On **Scan**, when the code matches an asset that has children (a rack, road case, or any other parent):

1. The parent is added to the **event list**.
2. Each **direct** child is added to that same list. In **Added this session**, those rows are marked **Child**. A child already on the list is skipped. Grandchildren stay off the list until you scan the asset that directly contains them.
3. You should see **Added** the parent name **with** N **child asset(s).**
4. Scanning that parent again shows its name **is already on this event list.** It does not insert the children twice. To pull newly linked children, open the event list, tick the parent, **Bulk edit**, tick **Remove from this list**, **Apply bulk update**, then scan the parent again. Children already on the list stay as they are.

**Done when:** The **Child** rows match what is physically in the case.

If they do not, fix **Parent asset** before the next stocktake. **Reports → Compare** cannot invent the hierarchy ([[Stocktake-playbook]]).

---

## Placement is not parenting

Parenting answers “what travels inside this case or frame?” Placement answers “which RU is it in?”

- You can set **Parent asset** and never open **Rack**. Those devices still come along when the parent is scanned. On the **Rack** tab they sit under **Unplaced children** until someone selects **Place**.
- Placing a **Child asset** on **Front** or **Rear** also sets the parent to that rack. If it already belongs elsewhere, the tab asks **Change parent?** — **Confirm re-parent** moves it. A **Text note** placement does not create a child.
- **Remove placement** asks you to confirm. The child stays under this rack and returns to **Unplaced children**. It does not clear **Parent asset**.

Half-width bays (**Width** **Half**, **Position** **Left** or **Right**) are placement only — [[Module-RU-visualiser]].

Put the barcode for the frame on the parent’s identifier, not on one device inside it ([[Barcode-and-scanning-hardware]]).

---

## Finding orphans and unplaced children

An **orphan** here means gear that should sit in a case or rack but has no **Parent** (cleared, never set, or left behind because the parent asset was deleted). Deleting a parent clears the link. The old children remain, at the last location they inherited.

**Unplaced children** are different: they already have this rack as parent, and they have no bay yet.

### Manager checklist

1. On **Assets**, open **Columns**, tick **Parent**, and **Save columns**.
2. Filter the **Parent** column with the case or rack name to list what the app thinks is inside it. A blank **Parent** cell means no parent. There is no “blanks only” filter — read the column, or open the parent and compare **Child assets** with the physical case.
3. On a rack with the **Rack** tab, **Unplaced children** (or **No unplaced child assets.**) is the “parented, no bay” list. Use **Place** on that row when you want an elevation. Do not treat that list as orphans.
4. After imports, fix parents the same day ([[Import-export-cookbook]], [[Migration-from-spreadsheets]]).
5. After a rebuild, re-link the same day. Use **Bulk edit** → **Update parent** when a whole group belongs to one frame.
6. Include the check in [[Housekeeping-checklist]].

**Done when:** Every touring case either lists the right **Child assets** or is an empty shell you meant to leave empty.

---

## Related

- [[Module-Stock-consumables]]
- [[Stocktake-playbook]]
- [[Module-RU-visualiser]]
- [[Find-and-update-assets]]
- [[Asset-lifecycle-and-status]]
- [[Hire-and-show-kit-prep]]
- [[Reports-explained]]
