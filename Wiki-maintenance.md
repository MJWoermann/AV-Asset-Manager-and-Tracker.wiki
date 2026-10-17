# Wiki maintenance

**Who this is for:** champions, inventory leads, and admins who keep staff documentation accurate.  
**What you will achieve:** propose fixes the right way, and keep this wiki ahead of staff-facing product behaviour.

---

## Who edits what

| Content | Preferred owner | Notes |
|---------|-----------------|-------|
| Daily use SOPs, glossary wording, FAQ gotchas | Inventory lead + champions | Must match how your org actually works |
| Roles, limits, support path | Admin + inventory lead | Align with [[Roles-and-permissions]] and policy |
| Self-host / TLS / SSO / backup pages | IT | Match your deployed version; see “Verified against” on Phase 4 pages when present |
| Release notes for staff | Admin or sponsor comms | Template: [[Release-notes-index]] · [[Communicating-upgrades]] |

Repo `docs/` in the application repository remains **developer / source** material. This wiki is the **staff-facing** rewrite. Do not send warehouse staff into raw deploy guides unless they are IT.

---

## Sync rule (avoid drift)

1. When **staff-facing behaviour** changes (roles, scan rules, menus, limits), update the **wiki first**.  
2. Update repo `docs/` for install/API parity in the same change set when possible.  
3. Do not leave the wiki pointing at removed menus or obsolete password rules.  
4. Preview/module enablement changes should land in [[Preview-features]] and the relevant module page the same day you tell staff.

---

## How to propose a doc fix

**Staff / champions**

1. Note the wiki page name and what is wrong or missing.  
2. Capture the app behaviour you see (role, menu path, screenshot).  
3. Send to your inventory lead or admin (same path as [[Support-and-escalation]] L1→L2).  
4. Optional: open a GitHub issue labelled as documentation if your org uses the public tracker.

**Editors with wiki access**

1. Edit the GitHub wiki page (or push to this wiki git remote).  
2. Keep writing standards: who it’s for, numbered steps, “done when…”, staff vs IT headings, `[[Page-Name]]` links.  
3. Update [[_Sidebar]] only when adding/removing a **planned** page in the information architecture.  
4. Add a short row under [[Release-notes-index]] if the change is user-visible for a versioned release.

> Writing standards live in the commercial wiki plan; apply them on every page: lead with audience and outcome; prefer steps over theory; define jargon once in [[Glossary]]; end operational pages with a **Related** list.

---

## Page checklist before you publish

- [ ] Audience and “what you will achieve” at the top  
- [ ] Staff steps separated from IT/sudo steps  
- [ ] Links use GitHub wiki style `[[Page-Name]]`  
- [ ] No secrets, passwords, or real `.env` values  
- [ ] Related links point at Sidebar siblings, not a dump of the whole wiki  
- [ ] Screenshots use stable names under wiki `images/` (mirrors of repo `docs/images/` where applicable)  

---

## What not to do

- Do not duplicate long install runbooks into Daily use pages — link Self-host instead.  
- Do not invent product features in the wiki (for example offline sync or last-verified aging). Document limits on [[Known-limitations]].  
- Do not commit credentials into wiki history.

---



## Screenshots

Staff screenshots live in this wiki repository under `images/`. When UI changes, regenerate from a running app (repo script `scripts/capture-docs-screenshots.mjs`), update `docs/images/` in the application repo, then copy the staff-facing subset into this wiki `images/` folder and refresh embeds on Home, quickstarts, and module pages.

## Related

* [[Home]]
* [[Release-notes-index]]
* [[Communicating-upgrades]]
* [[Support-and-escalation]]
* [[FAQ]]
