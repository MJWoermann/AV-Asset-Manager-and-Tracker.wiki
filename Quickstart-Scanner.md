# Quickstart: Scanner

**Who this is for:** Staff who walk aisles, trucks, and venues with a phone or tablet and scan barcodes during stocktakes.

**What you will achieve:** Sign in, install the phone shortcut, run one complete stocktake session, and know when to log a fault.

Terms like **asset**, **event list**, **scan session**, and **unknown scan** are defined in [[Glossary]].

---

**Scan**

| Desktop | Mobile |
|---------|--------|
| ![Scan desktop](images/scan-desktop.png) | ![Scan mobile](images/scan-mobile.png) |



## Before you start

Ask your champion or inventory manager for:

1. The app URL (must start with `https://`)
2. Your email and temporary password (or confirmation that SSO is ready)
3. Which **event list** to scan into today
4. Whether there is an **inventory list** to check against

If the camera does not open, stop and follow [[Phone-and-PWA-setup]] — do not invent assets on the floor.

---

## Staff steps

### 1. Sign in

1. Open the HTTPS URL your admin gave you.
2. Sign in with email/password, or **Google** / **Microsoft** if your org uses SSO.
3. If prompted to set a password, use at least **8 characters**, one **uppercase** letter, and one **number or symbol** (for example `Stocktake1` or `Warehouse!`).

**Done when:** You land on the Dashboard (or Scan) without a “forbidden” / blank role error. If you see **403**, you have no role — ask an admin ([[Roles-and-permissions]]).

### 2. Put the app on your Home Screen

1. Follow the phone checklist in [[Phone-and-PWA-setup]] (trust the certificate if IT asked you to, then Add to Home Screen).
2. Open the installed shortcut next time — you still need Wi‑Fi / network; there is **no offline stocktake**.

**Done when:** The shortcut opens the app and the address bar shows `https://`.

### 3. Allow the camera

1. Open **Scan**.
2. When the browser asks for camera access, choose **Allow**.
3. Point at a known barcode once to confirm a match (or type a code if the camera is blocked).

**Done when:** You can scan or type a code and see a match or an unknown-scan message.

### 4. Run one stocktake session

![Scan to event page used during a stocktake session](images/scan-to-event.png)

1. On **Scan**, start a session.
2. Choose the **event list** (where scans go). Optionally pick the **inventory list** so you see live “expected / not expected” feedback.
3. Optionally set **Location for next items** or **Status for next items** (only if your manager told you to). **— No change** leaves status alone.
4. Scan barcodes (or type/paste). When a match is found, the asset is added to the event list.
5. If you scan the same asset again on that list, you get a **warning** — it does not create a duplicate row. Move on.
6. Scanning a **rack or road case** adds its direct **child** assets (marked **Child**). See [[Parent-child-and-racks]].
7. A **kanban tag** on a consumable bin is not this screen. That QR opens **Kanban stock update** and changes **On hand**. Do not type it into **Scan or type barcode / ID**. See [[Module-Stock-consumables]].
8. Other codes that do not match become **unknown scans**. Leave them; do not invent a new asset on the floor. Your inventory lead will clean them up ([[Reports-explained]]).
9. When finished, **Save & close**.

**Done when:** Your event list shows the kit you saw, and the session is closed. Your manager will run **Reports → Compare**.

### 5. Log a fault when kit is broken

1. Find the asset (from the scan result, **Assets** search, or the list).
2. Open the **Maintenance** tab.
3. Add a **Fault** (or **Service** / **Note** as appropriate) and attach a photo if useful.

![Asset Maintenance tab for adding Fault, Service, or Note entries](images/asset-maintenance.png)

Details: [[Maintenance-and-faults]].

**Done when:** The fault appears on Maintenance and (for important changes) on **History**.

---

## Pocket card (laminate / print)

| Do | Don’t |
|----|--------|
| Use the `https://` URL and Home Screen shortcut | Use plain `http://` on phones — camera will fail |
| Scan into the named event list for today’s job | Create new assets from unknown codes |
| Leave kanban QRs for the stock page ([[Module-Stock-consumables]]) | Type a kanban QR into **Scan** — it is a stock link, not an asset barcode |
| Note unknown scans and tell the inventory lead | Ignore duplicate-scan warnings by scanning again “to be sure” |
| Log faults on **Maintenance** | Put faults only in chat or a sticky note |
| Stay online while scanning | Expect offline queue / later sync |

---

## Related

- [[Module-Stock-consumables]]
- [[Phone-and-PWA-setup]]
- [[Stocktake-playbook]]
- [[Maintenance-and-faults]]
- [[Find-and-update-assets]]
- [[Parent-child-and-racks]]
- [[Roles-and-permissions]]
- [[Glossary]]
