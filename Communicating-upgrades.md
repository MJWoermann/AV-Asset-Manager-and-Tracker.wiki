# Communicating upgrades

**Who this is for:** Admins/IT who run upgrades, and sponsors who announce changes to staff.

**What you will achieve:** A staff-facing release-note habit — what to say after an update, what breaks (PWA refresh, cert renewals, feature flags), and who announces what.

Technical upgrade steps: [[Upgrades-and-updates]]. Living index later: [[Release-notes-index]].

---

## Who announces what

| Change type | Announces | Audience |
|-------------|-----------|----------|
| Routine app update (bugfixes, no workflow change) | IT / Admin (optional short note) | Champions + inventory lead |
| Workflow or screen changes | Sponsor or inventory lead | All active roles |
| Preview feature enabled/disabled | Sponsor + inventory lead | Affected roles |
| TLS / certificate renewal | IT | Anyone using phone camera |
| SSO / login changes | IT + Admin | All users |
| Forced downtime | IT (with sponsor awareness) | All users |

Name the default announcer on [[RACI-and-success-criteria]].

---

## Before you upgrade (IT)

1. Read upstream release notes / changelog for breaking changes.
2. Confirm backup is recent and restorable ([[Backup-and-storage]], [[Disaster-recovery]]).
3. Prefer a maintenance window; tell sponsor the ETA.
4. Note whether phones may need a **PWA / browser refresh** after deploy.
5. If certs renew the same day, plan device trust checks ([[Self-signed-TLS-and-device-trust]], [[MDM-and-fleet-device-trust]]).

---

## Staff-facing release notes template

Copy, fill, send via email/Slack/Teams after a successful upgrade:

```text
Subject: AV Asset Manager update — [version or date]

What changed (plain language):
- [e.g. Faster Compare export / Fix for duplicate-scan message / …]
- [e.g. No change to how you scan]

What you should do:
- [ ] Open the app and sign in once
- [ ] If the screen looks stuck or old: close the PWA fully, reopen, or clear site data per IT’s note
- [ ] Phone camera still OK? If blank, tell [IT] — often HTTPS/cert trust

What did not change:
- Online-only scanning
- Roles and who can import/delete
- History remains read-only

Preview / optional features:
- [None changed / Labels enabled for managers / Guest stock QR still off / …]

Questions: [champion] · IT: [contact] · Inventory: [lead]
```

Keep a short archive for staff in [[Release-notes-index]] when you start versioning notes.

---

## What commonly breaks for staff (call these out)

| Symptom after upgrade | Likely cause | Who fixes |
|-----------------------|--------------|-----------|
| App shell looks old / missing new menu | PWA or browser cache | User refreshes; IT documents steps |
| Camera blank though page loads | Cert expired/replaced; trust missing | IT / MDM |
| 403 or missing menus | Role missing or preview flag off | Admin |
| SSO suddenly fails | Redirect URI / IdP config drift | IT |
| Email / notifications quiet | Queue or cron not running after reboot | IT ([[Cron-queue-and-monitoring]]) |

---

## Feature-flag and preview changes

When enabling [[Preview-features]] (connections, RU, labels, stock, rigging):

1. Sponsor agrees staging ([[Organizational-change-ADKAR]] — don’t distract from core habit).
2. Announce **who** should receive the feature: administrators on their own Profile, everyone else via Admin → Roles ([[Preview-features]]).
3. Call out risks (especially **guest stock QR** — treat like physical keys).
4. Update housekeeping expectations ([[Housekeeping-checklist]]).

When disabling a preview: say what menu items disappear and where work should go instead.

---

## Certificate renewal mini-note

```text
Subject: Action — renew trust for AV Asset Manager (phones)

IT renewed the HTTPS certificate for [URL] on [date].

If camera scan stops working:
1. Confirm you open https://[URL] (not http)
2. On managed phones, wait for MDM trust update — or reinstall the org CA per IT
3. Still stuck? Contact [IT] with phone type (iOS/Android)

Desktops may only need a browser restart.
```

---

## Done when…

- [ ] Every production upgrade has a filled template (even “no staff impact”)
- [ ] Champions know the PWA refresh line without paging engineering
- [ ] Cert renewals always include a camera/trust check on one warehouse phone

---

## Related

- [[Upgrades-and-updates]]
- [[Release-notes-index]]
- [[Phone-and-PWA-setup]]
- [[Self-signed-TLS-and-device-trust]]
- [[Preview-features]]
- [[RACI-and-success-criteria]]
- [[Go-live-checklist]]
- [[Wiki-maintenance]]
