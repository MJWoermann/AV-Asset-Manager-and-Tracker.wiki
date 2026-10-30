# AV Asset Manager

**Who this is for:** anyone in your organisation who tracks AV kit, runs stocktakes, or hosts the app.  
**What you will achieve:** find the right guide for your role and understand what the product does in one minute.

AV Asset Manager is a **self-hosted web app** for tracking AV equipment and running barcode stocktakes — a shared catalogue, scan sessions on phone or desktop, and Compare reports that show what you expected versus what you found.

![Dashboard overview showing Scan, Assets, warranty widgets, and assets-by-type cards](images/home-overview.png)

---

## Who are you?

| I am… | Start here |
|-------|------------|
| New to the product / rolling it out | [[Start-here]] |
| A **scanner** on the warehouse or venue floor | [[Quickstart-Scanner]] · [[Phone-and-PWA-setup]] · [[Stocktake-playbook]] |
| An **inventory manager** (lists, import, Compare) | [[Quickstart-Inventory-Manager]] · [[Import-export-cookbook]] · [[Reports-explained]] |
| An **admin** (users, roles, departments, storage, SSO) | [[Quickstart-Admin]] · [[Roles-and-permissions]] · [[Account-lifecycle]] |
| An **external repairer** (assigned repairs only) | [[Repairs-and-spares]] · [[Roles-and-permissions]] |
| **IT** deploying or hardening the server | [[Deploy-Ubuntu-Nginx]] · [[Self-signed-TLS-and-device-trust]] · [[Security-hardening]] |
| A **sponsor / champion** keeping data fresh | [[Why-daily-use-matters]] · [[Freshness-cadence]] · [[Go-live-checklist]] |
| Looking up a term or gotcha | [[Glossary]] · [[FAQ]] · [[Known-limitations]] |

---

## What the product does

| Everyday outcome | How |
|------------------|-----|
| Stocktake a warehouse aisle or show kit | Scan → event list → [[Reports-explained\|Compare]] |
| Find and update a piece of kit | [[Find-and-update-assets]] by barcode, AST#, serial, and more |
| Log faults and service | [[Maintenance-and-faults]] on the asset; work orders in [[Repairs-and-spares]] |
| See who still has kit | Asset **Checkout**, then [[Reports-explained\|Checkout holdings]] |
| Load or sync from spreadsheets | [[Import-export-cookbook]] / [[Migration-from-spreadsheets]] |
| Print shelf or bag labels | [[Module-Labels]] (preview feature) |

The app installs on a phone like a Progressive Web App, but **scanning and saving need a network connection**. Camera scan on phones requires **HTTPS**. See [[Known-limitations]] and [[Phone-and-PWA-setup]].

---

## Getting around

Main menu (desktop and phone): **Dashboard**, **Scan**, **Assets**, **Lists**, **Reports**, **Maintenance**, **Data**, optional **Rigging**, plus **Admin** / profile for settings.

![Mobile navigation](images/mobile-nav-menu.png)

## How this wiki is organised

1. **Start** — day-one path, glossary, roles  
2. **Daily use** — role quickstarts, stocktake and maintenance playbooks, modules  
3. **Keep data fresh** — standards, cadence, champions, go-live (the product has no built-in “last verified” aging; process keeps inventory current)  
4. **Self-host** — deploy, TLS/MDM, SSO, backup, monitoring for commercial IT  
5. **Integrate** — REST API, CoPilot MCP, and when to use them vs import  
6. **Reference** — FAQ, limits, support, wiki upkeep, release notes  

---

## Related

* [[Start-here]]
* [[Roles-and-permissions]]
* [[Repairs-and-spares]]
* [[FAQ]]
* [[Support-and-escalation]]
