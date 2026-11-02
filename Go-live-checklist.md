# Go-live checklist

**Who this is for:** Sponsor + inventory lead + IT/Admin running a single gate before pilot cutover.

**What you will achieve:** One combined checklist — TLS/camera proof, cron/queue, backup location test, pilot import, first Compare, hypercare owners — so “we’re live” means ops and IT both signed off.

People process: [[Organizational-change-ADKAR]]. Owners: [[RACI-and-success-criteria]]. Day-one path: [[Start-here]].

---

## How to use

1. Assign a **gate owner** (usually sponsor + IT lead).
2. Check items in order; don’t skip Ability gates to “make the date.”
3. Sign the bottom when pilot scope is ready for soft launch or cutover.

Separate **IT steps** from **ops/staff steps** below.

---

## A. IT / Admin gates

### Hosting and access

- [ ] App reachable on the URL staff will use (warehouse Wi‑Fi included)
- [ ] HTTPS working for that URL ([[Self-signed-TLS-and-device-trust]], [[Network-and-firewall]])
- [ ] Registration locked down as intended (no surprise open signup) ([[Environment-variables]])
- [ ] At least one admin account proven; password rules understood ([[Roles-and-permissions]])

### Camera / device proof (blocking for scanners)

- [ ] Phone or tablet opens the app over **HTTPS**
- [ ] Camera scanner opens (not a blank/blocked secure-context failure)
- [ ] If using private CA / self-signed: trust installed on pilot devices or via MDM ([[MDM-and-fleet-device-trust]], [[Phone-and-PWA-setup]])
- [ ] Online-only expectation communicated (no offline queue)

### Background jobs and backup

- [ ] `www-data` cron runs `schedule:run` every minute ([[Cron-queue-and-monitoring]])
- [ ] `av-asset-manager-queue` is running (`queue:work --timeout=3600`). **Backup now**, **Restore latest backup**, and attachment migration stay **Queued** without it. Nightly backup and email do not use this worker
- [ ] `BACKUP_DISK` set; Admin → Storage **Test backup location** is **Done** and `backups/_write-test.txt` is on that disk ([[Backup-and-storage]], [[Admin-Storage-UI]])
- [ ] Sponsor knows who owns restore / RTO expectations, and that restore replaces the database ([[Disaster-recovery]])

### Identity

- [ ] Users for pilot created with roles (no roleless 403 surprise)
- [ ] If SSO: existing users only; test sign-in for one scanner and one manager ([[SSO-Google-and-Microsoft]])
- [ ] Offboarding path agreed (delete when someone leaves — no soft-disable today)

**IT done when:** A scanner phone can sign in, open camera scan, and IT can point to a recent successful backup test.

---

## B. Ops / inventory gates

### Data readiness

- [ ] Location tree matches how staff talk about places ([[Data-standards]])
- [ ] Item types / field sets cover pilot kit
- [ ] Primary identifier strategy filled and labels match ([[Barcode-and-scanning-hardware]])
- [ ] Pilot import tested (or assets created); blank IDs and duplicates cleaned ([[Migration-from-spreadsheets]], [[Import-export-cookbook]])
- [ ] One **inventory list** (expected) and one empty **event list** prepared ([[Stocktake-playbook]])
- [ ] Preview modules still **off** unless deliberately staged ([[Preview-features]])

### People

- [ ] Sponsor, inventory lead, champions, tidy/unknown owners named ([[RACI-and-success-criteria]])
- [ ] Awareness message sent ([[Organizational-change-ADKAR]])
- [ ] Role drills completed for pilot users ([[Champions-and-training]], [[Onboarding-checklist]])
- [ ] Training used sandbox for Dispose/delete experiments ([[Training-sandbox]])

### First real stocktake

- [ ] Supervised scan session on live pilot kit completed
- [ ] [[Reports-explained|Reports → Compare]] reviewed the **same day**
- [ ] Unknown scans triaged (not left as a mystery pile)
- [ ] Soft-launch vs cutover date decided; shadow sheet sunset dated

**Ops done when:** Success criteria on [[RACI-and-success-criteria]] are green for pilot scope.

---

## C. Hypercare board (pin for week 1–2)

| Issue type | Owner | Contact |
|------------|-------|---------|
| Camera / HTTPS / MDM trust | IT | |
| Scan / lists / Compare | Champion | |
| Accounts / passwords / SSO | Admin | |
| Unknown codes / catalogue fixes | Inventory lead | |
| Mandate / blockers / celebrate cleans | Sponsor | |

Copy-ready Slack snippet: [[Organizational-change-ADKAR]].

---

## D. Cutover extras

- [ ] Launch email sent with URL, role, champion
- [ ] Reminder email if moving soft launch → cutover (“stop the old spreadsheet”)
- [ ] Floor one-pager / tent contacts placed if you use them
- [ ] Weekly tidy + monthly spot Compare on calendar ([[Freshness-cadence]])
- [ ] Who announces upgrades after go-live: [[Communicating-upgrades]]

---

## Sign-off

| Role | Name | Date | Signature / initials |
|------|------|------|----------------------|
| Sponsor | | | |
| Inventory lead | | | |
| IT / Admin | | | |

**Pilot scope:** ________________________________

**Go-live / cutover date:** ________________________________

---

## Related

- [[Organizational-change-ADKAR]]
- [[RACI-and-success-criteria]]
- [[Data-standards]]
- [[Phone-and-PWA-setup]]
- [[Stocktake-playbook]]
- [[Training-sandbox]]
- [[Freshness-cadence]]
- [[Troubleshooting]]
