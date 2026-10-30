# Barcode and scanning hardware

**Who this is for:** Inventory leads choosing which field goes on labels; staff choosing camera vs USB scanners; IT clarifying that this is **not** server sizing.

**What you will achieve:** Map label types to the right asset fields, pick a scanning method, and improve first-time scan hit rates.

Phone setup: [[Phone-and-PWA-setup]]. Printing: [[Module-Labels]].

---

## Which ID field gets which label

The scan path prefers **exact identifiers**, then falls back to broader search (name, IP, etc.). Clean barcodes make stocktakes fast.

| Physical label | Prefer this asset field | Notes |
|----------------|-------------------------|--------|
| Facility / FMI asset tag | **FMI AST#** | Common primary for venues |
| Third-party / TP barcode | **TP Barcode** | Keep one system of record |
| Rigging / flown tag | **RIG Tag #** | Pair with [[Module-Rigging]] processes when used |
| Manufacturer serial sticker | **Serial Number** | Great match key; may be tiny or awkward to scan |
| Network device | **MAC Address** | Normalise formatting in import |
| Shelf / bag tag you print | Same field you treat as primary | See [[Module-Labels]] |
| Kanban / guest stock QR | Not an asset field | Opens **Kanban stock update** for that consumable (**kanban-a** / **kanban-b**). Do not store it in FMI, TP, or serial. [[Module-Stock-consumables]] |

**Rule:** One physical barcode value → one asset. Two assets sharing a code create false matches on import and scan.

**Done when:** A phone scan of the on-kit label opens the correct asset without fuzzy guessing.

---

## Camera scanning (phones / tablets)

| Need | Detail |
|------|--------|
| Transport | **HTTPS** URL; trusted cert ([[Phone-and-PWA-setup]]) |
| Permission | Allow camera when Scan asks |
| Network | Online — no offline queue |
| Lighting | Avoid glossy labels under glare |
| Fallback | Type or paste the code on Scan |

Camera scanning is a **secure-context** browser feature. Server CPU size does not fix a blank camera — certificates and URL scheme do.

---

## Keyboard-wedge / USB scanners

Handheld USB or Bluetooth scanners that type characters into the focused field work like a fast keyboard.

### Tips

1. Open Scan (or a search box) so focus is in the code field.  
2. Configure the scanner for a trailing **Enter** if you want immediate submit (device-dependent).  
3. Match symbology (Code128, QR, etc.) to what you print.  
4. Works on desktops/laptops over HTTPS or HTTP — camera rules are the phone problem.  
5. Still need network to save.

Wedge scanners do **not** replace clean data — they only speed entry.

---

## Print quality tips

- Adequate size and quiet zone around bars.  
- Test with the **same phones** staff use on the floor.  
- Reprint after identifier corrections — do not stack conflicting stickers.  
- Damaged labels → unknown scans; schedule reprint lists.

---

## Not server sizing

| This page | Hardware-sizing / Self-host pages |
|-----------|----------------------------------|
| Labels, symbology, phones, wedges | CPU, RAM, MariaDB, concurrent users |

Buying rugged phones or wedge scanners is an ops decision; it does not change the app’s host sizing guide.

---

## Related

- [[Module-Stock-consumables]]
- [[Phone-and-PWA-setup]]
- [[Module-Labels]]
- [[Stocktake-playbook]]
- [[Import-export-cookbook]]
- [[Reports-explained]]
- [[Quickstart-Scanner]]
