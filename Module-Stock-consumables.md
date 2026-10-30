# Module: Stock / consumables

**Who this is for:** Managers tracking countable consumables (cables, tape, connectors, spare packs) on an asset’s **Stock** tab.

**What you will achieve:** Enable stock tracking, record **Count** / **Restock** / **Breakage**, set min/max, and run a bin count from a kanban QR without mixing it up with an asset stocktake.

Enablement: [[Preview-features]]. A kanban tag changes **On hand** on the **Stock** tab. It is a different job from scanning serialised assets into an event list ([[Stocktake-playbook]], [[Quickstart-Scanner]]).

---

## Enablement

1. Enable **Stock / consumables** for the people who will maintain levels ([[Preview-features]]). Recording a movement needs **Record stock movements**. Editing or deleting a movement needs **Edit or delete a stock movement** (Administrator by default). Guest tokens and kanban tags need **Rotate guest tokens and print kanban tags**.
2. On the item type, tick **Supports stock tracking**. Confirm **Stock** appears on those assets, including **Kanban tags** for people who may print them.
3. Decide whether **guest stock links** are allowed in your environment (see below).

**Done when:** A test movement changes quantity and is visible to another signed-in manager.

---

## Happy path (signed in)

1. Open the consumable asset → **Stock**. The top of the tab shows **On hand**, **Min**, **Max**, and **Reorder ETA**.
2. Under **Min / max levels**, set **Min** and **Max**, then **Update levels**. You should see **Stock levels updated.** Max has to be at least Min (**Max stock level must be greater than or equal to min.**).
3. Under **Record stock movement**, choose one type:
   - **Count** — **Quantity** is the absolute on-hand after counting (**Absolute on-hand quantity after counting**).
   - **Restock** — **Quantity** is units added. Optional **PO number**, **PO URL**, and **PO PDF exports**.
   - **Breakage** — **Quantity** is units removed. **Notes** are required.
4. Set **Date** (today, or a past date for history) and **Save movement**.
5. The chart and **Movement detail** show the change. **Who** is the signed-in person, or **Guest / system** when the change came from a kanban tag.

**Done when:** **On hand** matches the count, and a min breach has an owner.

---

## Stocktake with a kanban tag

**Who this is for:** The person standing at the bin, then the manager who checks the numbers.

**What you will achieve:** Count a consumable from the printed QR, and know this is not **Scan** → event list → **Compare**.

The QR encodes a guest link for that stock item. **kanban-a** and **kanban-b** are two physical tags for the **same** asset. Either tag updates the same **On hand**. The page shows the asset name, and **SKU** when that value is filled, so you can confirm the bin.

### Person counting (no login)

1. Use the phone camera (or a QR reader) on the kanban tag on the bin and open the link. Leave **Scan** for asset barcodes. Do not type this code into **Scan or type barcode / ID**.
2. The page says **Kanban stock update**, then the item name, **On hand**, and **SKU** when that value is filled. If the name is the wrong bin, stop and tell the manager.
3. Leave **Count** selected for a stocktake. (**Restock** is units added. **Breakage** is units removed and needs **Notes**.)
4. **Quantity** is the number you counted. The hint reads **Set absolute on-hand quantity**. That figure becomes the new **On hand**.
5. **Notes** are optional for **Count**. Select **Update stock**.
6. You should see **Stock updated.** and the new **On hand**.

**Done when:** The page shows **Stock updated.** and the **On hand** figure you counted.

If the link does not open, the tag was revoked, or guest stock is turned off, you get a not-found page. Stop. Do not invent a quantity in chat, and do not create an asset. Tell the manager the bin name.

If you did open **Scan** and the code fails, **Added this session** shows **Not in system:** plus the code, and **Missing asset**. That row is an unknown scan because a kanban URL is not an asset identifier ([[Reports-explained]]). Leave it for the manager.

### Manager, before the count

1. Enable **Stock / consumables** and tick **Supports stock tracking** on the item type (**Enables a Stock tab with movements, reorder levels, and Kanban QR tags.**).
2. On the asset → **Stock**, set **Min / max levels** and **Update levels**.
3. Under **Kanban tags**, select **Print tags**. The first time, this creates **kanban-a** and **kanban-b**. The print page title is **Kanban tags —** the asset name, and it says **Print this page for labels. QR codes open the guest stock update URL.** Select **Print**. A later **Print tags** only includes tags created on that visit. Tags that are already active stay off the sheet until you **Revoke** them and print again. If nothing new was issued, the page says **No fresh guest URLs available.**
4. Fix the tags to the bins. Both tags must stay with that one item.
5. Confirm guest links are allowed. IT turns them off with `STOCK_GUEST_ENABLED`. When they are off, the QR does not open. The counter signs in, opens **Stock**, and uses **Record stock movement** → **Count** → **Save movement** instead. Printing and rotating tags needs **Rotate guest tokens and print kanban tags**.

**Done when:** A test scan of a fresh tag opens **Kanban stock update** for the right name.

### Manager, after the count

1. Open the asset → **Stock**. Check **On hand** against **Min**.
2. Open the new point under the chart. **Movement detail** should show **Count** and **Who** **Guest / system** for a tag, or the person’s name if they were signed in.
3. **Reorder ETA** and **Min** are the reorder signal. **Restock** is a separate movement when stock arrives (optional **PO number** / **PO URL**).
4. If **Reports → Unknown scans** has a kanban URL from someone who used **Scan**, mark it as junk. Do not create an asset from it. The quantity, if they also counted on the tag, is already on **Stock**.
5. Lost or photographed tag: **Kanban tags** → **Revoke** (confirm **Revoke this Kanban token?**). You should see **Kanban token revoked.** Then **Create / rotate** for that **Label** (**kanban-a** or **kanban-b**) and **Print tags** again. You must revoke the active tag first (**Revoke the active … tag before issuing a new one.**). A new URL is shown once (**New Kanban URL for … (shown once)**). Old printouts of that label stop working. Reprint only shows a QR when the URL is still fresh; otherwise the print page says **No fresh guest URLs available.**

**Done when:** **On hand** is trusted, unknown kanban URLs are cleared, and any lost tag is revoked.

---

## Guest QR policy (important)

Managers can issue a **token URL** so someone can adjust a tracked stock item **without logging in**. The link is rate-limited but still powerful.

Treat guest QR like a **physical key** to that stock record.

### When guest QR is OK

- Label lives inside a locked store or cage.
- Adjustments are low risk (tape, ties), not high-value serialised gear.
- You rotate/revoke tokens when staff leave or labels go missing.
- Server allows it (`STOCK_GUEST_ENABLED` — IT can disable globally).

### When not to use guest QR

- Public corridors, shared flight-cases, or show sites where anyone can photograph the code.
- Quantities that drive purchasing or audit without review.
- Any environment where you cannot trust physical label custody.

**Done when:** Written policy exists: who may print guest QR, where labels may be placed, and who revokes them.

---

## Housekeeping

- Reconcile min/max breaches weekly.
- Disable or replace guest tokens after events where labels could have been copied.
- Do not use Stock tab as a substitute for serialised asset Compare on show kit.

---

## Related

- [[Stocktake-playbook]]
- [[Quickstart-Scanner]]
- [[Barcode-and-scanning-hardware]]
- [[Reports-explained]]
- [[Glossary]]
- [[Preview-features]]
- [[Quickstart-Admin]]
- [[Files-and-manuals]]
- [[Known-limitations]]
- [[Roles-and-permissions]]
