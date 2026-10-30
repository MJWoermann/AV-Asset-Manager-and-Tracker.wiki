# Integrations overview

**Who this is for:** inventory leads and IT choosing how to connect other systems to AV Asset Manager.  
**What you will achieve:** pick the right path — spreadsheet import, REST API, or email helpdesk — without over-building.

*Verified against:* current product surfaces (import/export, Sanctum API, CoPilot MCP, optional email integration).

**Done when:** you know which integration owns the catalogue vs notifications, and who maintains credentials.

---

## Decision guide

| Need | Prefer | Why |
|------|--------|-----|
| One-time or seasonal catalogue load from Excel/CSV | **Import** | Column map, preview, remembered mappings — [[Import-export-cookbook]] · [[Migration-from-spreadsheets]] |
| Ongoing sync from another system of record | **REST API** | Programmatic create/update/list/scan — [[REST-API]] |
| Notify helpdesk / log email replies on Maintenance | **Email integration** | Outbound templates + inbound poll — [[Email-notifications]] |
| Staff sign-in with Google/Microsoft | **SSO** | Existing users only — [[SSO-Google-and-Microsoft]] |
| Ask inventory questions from Microsoft Copilot | **CoPilot MCP** | Passport OAuth into `/mcp/av-assets` — [[CoPilot-MCP]] |
| Store manuals on NAS / SharePoint | **Attachment disks** | Not a “sync API” — [[Backup-and-storage]] |

Do not use guest stock QR as an integration bus — it is a bearer label for stock adjustments — [[Module-Stock-consumables]].

---

## Import vs API

| | Import / export | REST API |
|--|-----------------|----------|
| Best for | Bulk human-operated loads | Automation, scanners, middleware |
| Auth | Signed-in user with **Run spreadsheet imports** or **Export assets, lists, and checkout holdings** | Sanctum Bearer token plus staff access and the route permission |
| Preview / mapping | Yes | Your code owns validation |
| Compare after load | Use Reports → Compare | `POST /api/lists/compare` or web Compare |
| History | Audited via normal writes | Same append-only audit trail |

Cutover from shadow spreadsheets: [[Migration-from-spreadsheets]].

---

## Email helpdesk path

1. IT configures SMTP or Graph secrets — [[Environment-variables]].  
2. Admin enables Email integration feature + Admin → Email.  
3. Recipients/templates for MAC onboarding and maintenance events.  
4. Cron + optional queue — [[Cron-queue-and-monitoring]].  
5. Helpdesk replies append Notes (thread match) or await review.

Maintenance works **without** email; email is an accelerator for IT tickets — [[Maintenance-and-faults]].

---

## SSO and identity

SSO does not provision users. Create accounts first — [[Account-lifecycle]]. Keep Graph mail app registrations separate from SSO when possible.

---

## Ownership checklist

| Integration | Credential owner | Day-to-day owner |
|-------------|------------------|------------------|
| Import mappings | Inventory lead | Inventory lead |
| API tokens | IT / integration owner | Named service user |
| CoPilot MCP (`MCP_REDIRECT_DOMAINS`, Passport keys) | IT | Each staff user authorizes their own connection |
| SSO client secrets | IT | IT |
| Mail / Graph secrets | IT | Admin (templates) + IT |
| Attachment / backup disks | IT | Admin triggers UI backup |

RACI at go-live: [[RACI-and-success-criteria]] · [[Go-live-checklist]].

---

## Related

* [[REST-API]]
* [[CoPilot-MCP]]
* [[Import-export-cookbook]]
* [[Email-notifications]]
* [[SSO-Google-and-Microsoft]]
* [[Backup-and-storage]]
* [[Known-limitations]]
