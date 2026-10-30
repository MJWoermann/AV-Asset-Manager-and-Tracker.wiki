# RACI and success criteria

**Who this is for:** Sponsors and inventory leads defining “done” for rollout — not just “the URL works.”

**What you will achieve:** Named owners, measurable success criteria, and a RACI you can paste into a project plan.

Adoption narrative: [[Organizational-change-ADKAR]]. Ops + IT gate: [[Go-live-checklist]].

---

## Success is not “app is online”

AV Asset Manager replaces spreadsheet drift and “ask the person who last moved the case” with a shared catalogue, scan sessions, and Compare reports.

**Success looks like:** named owners, clean identifiers, one real stocktake completed, and a cadence so locations and status stay current.

---

## Success criteria

| Criterion | What “done” looks like |
|-----------|------------------------|
| **Roles assigned** | Every active user has one role (built-in or custom) and non-admins have a department ([[Roles-and-permissions]]) |
| **Champions named** | At least one peer coach per site or shift who can unblock scanners ([[Champions-and-training]]) |
| **Master data ready** | Locations, item types, and identifier/barcode fields populated for pilot scope ([[Data-standards]]) |
| **First real stocktake** | Scan session → event list → [[Reports-explained|Reports → Compare]] on live kit |
| **Ownership & cadence** | Named owners for location/status updates and a recurring tidy / spot-check ritual ([[Freshness-cadence]]) |
| **Shadow sheets retired** | For cutover scope, old spreadsheet archived — not “both forever” |
| **Hypercare covered** | Camera/HTTPS → IT; scan/lists → champion; accounts → admin; unknowns → inventory lead |

---

## Brief RACI (roles)

| Role | Accountable for | ADKAR focus |
|------|-----------------|-------------|
| **Sponsor** (ops / warehouse lead) | Mandate, blockers, celebrating clean Compares; shutting down shadow spreadsheets after cutover | Desire, Reinforcement |
| **Inventory lead** | Locations, types, lists, import cutover, unknown-scan backlog | Knowledge, Ability |
| **Champions** | Peer coaching during hypercare; first live stocktakes | Desire, Ability |
| **Scanners** | Field updates during/after moves; honest unknown scans | Ability, Reinforcement |
| **IT / Admin** | Host, TLS, user accounts, optional SSO, backups, offboarding | Prerequisites, Reinforcement hygiene |

Fill real names below for your org:

| Role | Name(s) | Backup |
|------|---------|--------|
| Sponsor | | |
| Inventory lead | | |
| Champion(s) | | |
| Weekly tidy owner | | |
| Unknown-scan owner | | |
| IT / Admin | | |

---

## Full RACI table

*R = Responsible, A = Accountable, C = Consulted, I = Informed.*

| Activity | Sponsor | Inventory lead | Champion | Scanner | IT / Admin |
|----------|:-------:|:--------------:|:--------:|:-------:|:----------:|
| Mandate & cutover date | A | C | C | I | I |
| User accounts & roles | I | C | I | I | A/R |
| TLS / hosting / backups | I | I | I | I | A/R |
| Locations, types, import | C | A/R | C | I | C |
| Identifier / barcode cleanup | C | A | R | C | I |
| Training delivery | A | R | R | I | C |
| First live stocktake | A | R | R | R | C |
| Unknown-scan clearance | I | A/R | C | C | I |
| Weekly tidy / monthly spot-check | A | R | C | R | I |
| Retire shadow spreadsheets | A | R | C | I | I |
| Optional module rollout | A | R | C | I | C |
| Staff upgrade communications | A | C | C | I | R |

---

## Health signals (ongoing success)

Review with sponsor alongside other ops KPIs:

- Unknown-scan backlog age and count
- Assets missing location or primary identifier
- Days since last stocktake on critical lists
- History activity on high-value assets

Celebrate clean Compares — don’t only escalate failures ([[Why-daily-use-matters]]).

---

## Done when…

- [ ] Every row in the name table above has a person (or explicit “N/A for this phase”)
- [ ] Success criteria for pilot scope are checked on [[Go-live-checklist]]
- [ ] Cadence owners appear on [[Freshness-cadence]] / team calendar

---

## Related

- [[Organizational-change-ADKAR]]
- [[Go-live-checklist]]
- [[Champions-and-training]]
- [[Freshness-cadence]]
- [[Data-standards]]
- [[Roles-and-permissions]]
