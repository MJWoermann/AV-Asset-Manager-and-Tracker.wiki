# Repairs and spares

**Who this is for:** staff who turn a fault into a work order, inventory managers who keep procedures and the spares register, and external repairers who only see jobs assigned to them.

**What you will achieve:** start a repair from a fault, work the checklist, issue a spare, and know what an external repairer can open.

Fault notes on the asset still live on **Maintenance**. This page is the work order, the reusable checklist, and the critical-spares register. Logging the fault: [[Maintenance-and-faults]]. Who can do each step: [[Roles-and-permissions]].

---

## Where to open it

**Maintenance** in the nav is a hub. The page says “Repairs, procedures, and critical spares.”

| Card | Who sees it | Use |
|------|-------------|-----|
| **Repairs** | Anyone who can view repairs, including **External repairer** | Open and completed work orders |
| **Repair procedures** | **Manage repair procedures** (Inventory manager and Administrator by default) | Reusable SOP checklists |
| **Spares** | **List and view spares and groups** | Critical spares register, kits, and usage history |

External repairers only see **Repairs**, and the card says “Jobs assigned to you.” Their nav is **Repairs** and **Maintenance**. They land on **Repairs** after sign-in.

---

## Start a repair from a fault

1. Open the asset → **Maintenance**.
2. Add a **Fault** and tick **Start repair now**. Set **Assignee (optional)**. **Unassigned / me** leaves it with you. The list is people on **Administrator**, **Inventory manager**, **Scanner**, or **External repairer**. The form says assignees include external repairers.
3. **Add entry**. The app confirms **Fault logged and repair started.**
4. On a fault that is already saved, **Start repair** opens a work order from that fault (**Repair started.**). Use **Open repair** if one is already active.

You can also start from the asset **Checkout** tab when **Purpose** is **Repair**: **Link existing repair**, or tick **Create new repair with this checkout** and fill **Repair summary** / **Repair notes**. See [[Reports-explained]] for who holds the unit afterwards.

**Done when:** **Maintenance → Repairs** lists the job, and the assignee can open it.

---

## Work the repair

1. Open **Maintenance → Repairs**.
2. Filter **Status**. The list starts on **Open / in progress**. Other choices are **All**, **Open**, **In progress**, **Completed**, and **Cancelled**.
3. **Search** by summary or asset (you can scan into the search).
4. Open the job.
5. Mark checklist steps, or **Add step** for a one-off step.
6. Issue a part. The app confirms **Spare issued to repair.** Movement types on a repair are **Use** and **Replace**.
7. **Complete repair** when the unit is finished. To drop the job, staff with the normal repair screens use **Cancel repair** and a **Cancellation reason**.

External repairers can follow the steps above on jobs assigned to them, except **Cancel repair**. Opening someone else’s repair returns **403** (“You can only access repairs assigned to you.”).

While a repair assigned to them is still active, they can open that asset’s **Details** and **Maintenance** tabs. They do not get **Files**, **Checkout**, **Spares**, **History**, or the preview tabs.

**Done when:** Status is **Completed** (or **Cancelled** with a reason) and the asset status matches whether the unit can go back out.

---

## Repair procedures

1. Open **Maintenance → Repair procedures**.
2. **Add procedure**.
3. Fill **Title**, **Summary**, **Safety notes**, **Tools required**, and **Estimated minutes**.
4. Scope the checklist with **Manufacturer model**, **Item type**, and/or **Spare part**.
5. Add **Checklist steps** (**Add step**). Mark a step **Required** when it must be done. Under **Recommended parts**, **Add part** lists spares to have ready.
6. Save.

The hub describes these as reusable SOP checklists scoped to models, types, or spares. Pick the procedure when you start the repair so the checklist is already on the job.

**Done when:** A new repair for that model or type offers the procedure, and the steps show on the job.

---

## Spares register

1. Open **Maintenance → Spares**. The page title is **Spares register**.
2. Search by code or component. Filter **Kind** (**Replacement asset** or **Spare part**), **Severity** (**Critical**, **Severe**, **Moderate**, **Minor**, **Passive**), and **Stock status** (**In stock**, **On order**, **Quarantine**).
3. Tick **Below minimum** or **Include EOL / superseded** when you need those rows.
4. **Add spare** when you are creating a record. That needs **Create and update spares, groups, and supersede**.
5. **Groups** is the kits list on the same header.
6. Open a spare and use **Record movement**. Choose **Use**, **Replace**, **Restock**, **Adjustment**, or **Count**, then **Save movement**. **Use** and **Replace** ask for **Against asset** and **Reason**. **Restock** can attach **Restock PDFs**. Posting the movement needs **Record spare movements**. Creating the spare record is the stricter permission above.

An asset also has a **Spares** tab for movements tied to that unit. External repairers do not see that tab; they issue parts from the repair.

If **Label generator** is on and the role has **View shelf tag layouts and PDFs**, the register can **Print box labels** (**Print HTML** or **PDF**) for ticked rows ([[Module-Labels]]).

**Done when:** The part you issued shows on the repair, and quantity on hand matches the cage.

---

## Related

- [[Maintenance-and-faults]]
- [[Roles-and-permissions]]
- [[Reports-explained]]
- [[Find-and-update-assets]]
- [[Files-and-manuals]]
- [[Module-Labels]]
