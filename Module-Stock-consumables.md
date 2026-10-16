# Module: Stock / consumables

**Who this is for:** Managers tracking countable consumables (cables, tape, connectors, spare packs) on an asset’s **Stock** tab.

**What you will achieve:** Enable stock tracking, record movements and min/max, and set a clear **guest QR** policy.

Enablement: [[Preview-features]]. This is separate from serialised asset stocktakes ([[Stocktake-playbook]]).

---

## Enablement

1. Enable **Stock / consumables** on Profile → Developer features for users who will maintain levels.
2. Confirm the **Stock** tab appears on relevant assets (and any Kanban/QR tools your build exposes to managers).
3. Decide whether **guest stock links** are allowed in your environment (see below).

**Done when:** A test movement changes quantity and is visible to another signed-in manager.

---

## Happy path

1. Open a consumable-style asset → **Stock**.
2. Set quantity, **min** / **max** if you use reorder hints.
3. Record **movements** (in/out/adjust) with a short reason.
4. Review charts/history of movements when investigating shrinkage.
5. Include stock checks in weekly housekeeping — not only annual stocktakes.

**Done when:** Min breaches have an owner, and movements are not left as “mystery adjusts.”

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

- [[Preview-features]]
- [[Quickstart-Admin]]
- [[Files-and-manuals]]
- [[Known-limitations]]
- [[Roles-and-permissions]]
