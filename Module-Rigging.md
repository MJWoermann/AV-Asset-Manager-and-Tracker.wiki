# Module: Rigging

**Who this is for:** Organisations that run structural / flying / rigging workflows alongside inventory — not general warehouse stocktakes.

**What you will achieve:** Know who enables Rigging, how rig event statuses work, how checklists / motor patches / calculators fit, and when to leave the module off.

Enablement overview: [[Preview-features]]. This module is shipped in the app but is **not** covered in the older repo features guide — this wiki page is the staff SOP.

---

## When to enable (and when not to)

| Enable Rigging if… | Leave it off if… |
|--------------------|------------------|
| You produce rig plans, sign-offs, and motor patches for events | You only need warehouse/venue **asset stocktakes** |
| A named engineer/rigger owns the data | Nobody will update checklists after the show |
| Item types may carry rigging weight / calculator support | Scanners would only be confused by extra menus |

**Done when:** Only the rigger or engineer who owns the work (plus covering admins) has **Rigging** enabled.

---

## Enablement

1. Enable **Rigging** for the rigger or engineer who owns it ([[Preview-features]]). Opening Rigging needs **View rigging events and calculators**. Creating or editing a rig event needs **Manage rigging events and calculations**.
2. Confirm Rigging / Rig events navigation appears for those users.
3. Optionally mark item types with rigging calculator support and default weights where your process needs them.

---

## Rig event lifecycle

Each **rig event** has a status:

| Status | Meaning | Typical next step |
|--------|---------|-------------------|
| **Draft** | Planning started; not live on site | Fill venue/space, date, notes, draft checklist |
| **In progress** | Active work / show period | Keep patches and checklist current |
| **Signed off** | Structure sign-off recorded (signed name + timestamp) | Archive after the event closes |
| **Archived** | Historical record | Read for lessons learned; do not reuse as a live plan |

**Done when:** Status matches reality — do not leave finished shows as Draft forever.

### Structure sign-off

The event tracks structure sign-off with a **signed name** and **signed-at** time (plus notes). Treat that as the formal gate before calling the structure approved in your process.

---

## Process checklist

Rig events include a soft **process checklist**. Keys used by the product include:

1. Contractor docs  
2. AVPM review  
3. Head rigger escalation  
4. Engineer review  
5. Approved plan returned  
6. Security PTW  
7. Variations noted  
8. Structure sign-off  
9. Return to security  

Tick items as your organisation’s procedure completes them. Use **variations notes** when the plan changes after approval.

**Done when:** Checklist and variations tell the truth a month later.

---

## Motor patches

Each event can hold ordered **motor patch** rows:

- Motor label  
- Patch to  
- Notes  
- Sort order  

Use them as the live patch list for the call. Update when motors move; do not keep a parallel spreadsheet after cutover for that event.

---

## Calculators and calculation logs

Built-in calculators include (labels as in the app):

- 2-point hang  
- Lever (Class I / II / III)  
- Bridle (two-leg / multi-leg)  
- Sling angle factor  
- Dead hang / WLL check  
- Beam point loads  
- UDL multi-point  
- Projector lens / throw  
- Unit convert  

**Calculation logs are immutable** — they cannot be edited or deleted after creation (you may attach/detach them to a rig event). That preserves an audit trail of what was calculated.

**Done when:** Any calculation that influenced a sign-off is logged against the event.

---

## Files

Attach rigging plans and related PDFs to the event (file category includes **Rigging plan**). See [[Files-and-manuals]]. Remember: no per-file ACLs — anyone who can open the event can open its files.

You can link an optional **asset list** to the event when the flown package is tracked as inventory.

---

## Happy path (summary)

1. Create rig event in **Draft** with venue/space and date.  
2. Attach plans; draft motor patches; run calculators and keep logs.  
3. Work the process checklist; set engineer required/acquired flags as your process uses them.  
4. Move to **In progress** for the live window.  
5. Record **structure sign-off** → status **Signed off**.  
6. **Archive** when the event is finished.

---



![Rigging hub](images/rigging-desktop.png)

## Related

- [[Preview-features]]
- [[Files-and-manuals]]
- [[Hire-and-show-kit-prep]]
- [[Quickstart-Admin]]
- [[Known-limitations]]
- [[Asset-lifecycle-and-status]]
