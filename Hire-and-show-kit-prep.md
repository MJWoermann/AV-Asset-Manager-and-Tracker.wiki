# Hire and show kit prep

**Who this is for:** Warehouse and crew leads building packs for hires and shows, then reconciling returns.

**What you will achieve:** Build inventory/event lists, hand off cleanly between warehouse and crew, run load-out and return Compare, and log faults on return.

Core scan mechanics: [[Stocktake-playbook]]. Status vocabulary: [[Asset-lifecycle-and-status]].

---

## Prep (warehouse / inventory manager)

1. Create an **inventory list** for the show or hire package (expected kit).  
2. Name it with show/hire code and date (`Hire-4412 expected`, `Gala2026 FOH rack`).  
3. Verify parents/cases are complete ([[Parent-child-and-racks]]).  
4. Set **Reserved** or pull to a staging location as your process requires.  
5. Export the list to Excel/CSV if production needs a paper pack ([[Import-export-cookbook]]).  
6. Brief crew: which event list to scan into at load-out and who logs faults.

**Done when:** Expected list is frozen enough to Compare against, and barcodes on the pack match the catalogue.

---

## Who has the unit (Checkout)

Lists answer “what should be on this job.” **Checkout** answers “who is holding this unit right now.”

1. Open the asset → **Checkout**.
2. Set **Purpose** (use **Hire** for a hire or show loan). Pick **User** or **Guest**, set **Expected return**, then **Check out**.
3. When it returns, **Return** on that tab.
4. To see every open loan, overdue date, or model still out, open **Reports → Checkout holdings** ([[Reports-explained]]). That report needs **Export assets, lists, and checkout holdings**.

Field steps for the form: [[Find-and-update-assets]]. A repair loan can link a repair ([[Repairs-and-spares]]).

**Done when:** Every unit that left the building has an open checkout or is back to **Returned**.

---

## Load-out (crew + warehouse handoff)

| Warehouse | Crew |
|-----------|------|
| Stages the pack; confirms Reserved/Available → ready | Accepts the pack with a named contact |
| Starts or supports a scan session into the **event list** | Scans racks/cases; spot-checks children |
| Clarifies unknowns before the truck leaves | Does not invent assets for unknown codes |

Optional: session default status **On Event** when management wants load-out to flip status automatically.

**Done when:** Load-out event list exists, obvious unknowns are resolved or owned, and both sides agree the truck matches the list.

---

## On site

- Treat the app as online-only — no offline stocktake queue ([[Phone-and-PWA-setup]]).  
- Log **Faults** when kit fails on site ([[Maintenance-and-faults]]).  
- For structural flying work, use [[Module-Rigging]] only if your org enabled it — separate from warehouse Compare.

---

## Return and reconcile

1. Create a **return event list** (or clearly named continuation) for what came home.  
2. Scan returns (parents first for cases/racks).  
3. Run **Reports → Compare** against the original inventory (or a “should return” list) ([[Reports-explained]]).  
4. Triage inventory-only (still out / missing) vs scanned-only (extra / wrong pack).  
5. Set status: **Available**, **Damaged**, **Maintenance**, or **Lost** as appropriate.  
6. Log return faults with photos before kit goes back to general stock.  
7. Clear unknowns the same day.

**Done when:** Compare reviewed, missing kit has an owner, and damaged units are not marked Available.

---

## Handoff checklist (copy/paste)

- [ ] Inventory list named and shared  
- [ ] Empty event list ready for load-out  
- [ ] Champion / warehouse contact named  
- [ ] Crew contact named  
- [ ] Phone HTTPS + camera proved  
- [ ] Return Compare scheduled  
- [ ] Fault owner on return named  

---

## Related

- [[Stocktake-playbook]]
- [[Reports-explained]]
- [[Find-and-update-assets]]
- [[Repairs-and-spares]]
- [[Asset-lifecycle-and-status]]
- [[Parent-child-and-racks]]
- [[Maintenance-and-faults]]
- [[Multi-site-operations]]
- [[Module-Rigging]]
