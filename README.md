# LOTO Field Collector v7.0

A progressive web app (PWA) for field data collection of Lockout/Tagout (LOTO) information. Built for technicians to document equipment details, energy sources, capture photos, and annotate overhead diagrams directly from mobile devices — fully offline-capable.

**Live URLs (all four URLs serve the same merged app):**

| Platform | Main URL | FL Alias |
|---|---|---|
| Azure Static Web Apps | [delightful-bay-02569820f.7.azurestaticapps.net](https://delightful-bay-02569820f.7.azurestaticapps.net/) | [.../FingerLakes_Information_Sheet.html](https://delightful-bay-02569820f.7.azurestaticapps.net/FingerLakes_Information_Sheet.html) |
| GitHub Pages (legacy) | [whittw1.github.io/loto-info-sheet](https://whittw1.github.io/loto-info-sheet/) | [.../FingerLakes_Information_Sheet.html](https://whittw1.github.io/loto-info-sheet/FingerLakes_Information_Sheet.html) |

> **Note on filenames:** As of v7.0, `index.html` and `FingerLakes_Information_Sheet.html` contain **identical code**. Both URLs are preserved to keep existing PWA installs and bookmarks working. All future changes land in both files simultaneously.

> **Note on deployment:** Each push to `main` deploys to **both** Azure Static Web Apps and GitHub Pages in parallel. Azure is the primary target going forward (proper cache headers fix the SW update propagation issue); GitHub Pages stays live to preserve legacy PWA installs.

---

## Features

- **Equipment Documentation** — Log equipment type (28+ presets), name, building, room, and location
- **Energy Source Tracking** — Any number of sources per equipment (the Information Sheet block grows past 10) with 40+ energy types (Electrical 120V–4160V, Steam, Glycol, Hydraulic, etc.), device types, quantities, and verification methods
- **Photo Capture** — Three equipment photo slots (Main, Data Plate, EE Number) plus per-source photos, with configurable resolution and compression (default 2560 × 1440; the limit turns with the photo, so a portrait shot keeps its long side); each new photo carries the time it was taken inside the JPEG (EXIF — no location); tap existing photo to view before retaking
- **Main photo arrow** (build 156) — when the Main photo shows two or three units, **➜ Point at unit** under it lets you tap the one this record is for: a white arrow points at it (drag it to turn it or change its length, drag its red circle to move the tip, ↻ Turn). It is exported with the Main photo (entries.json `mainPhotoArrow`, the Information Sheet's name-row column 14 "Main Photo Arrow", the CSV's last column) as loto-web's equipment pointer (loto-web reads it since 2026-11-05: the arrow lands on the unit's main photo once, never over an arrow placed in loto-web)
- **Templates** — Pre-configured templates (AHU variants, Pumps, Boilers, Chillers, Elevators, ATS models, Water Heater variants, etc.) that auto-populate energy sources; supports custom templates
- **Exhaust fan biohazard** (build 145) — every Exhaust Fan asks **Biohazard?** (None · AII / TB isolation room · aerosol-generating procedure room · lab BSL-2 · pharmacy hazardous drug · Can't tell). A hazard shows the two Section 2 CAUTIONs loto-web prints in the procedure (wording approved by wilkins 2026-11-02; AII/TB's second CAUTION reworded 2026-11-13, build 172; the contract test holds all eight to loto-web's live text) and a ☣ BIOHAZARD badge on the saved unit; Save & New lists a fan left unanswered
- **Conditional Dropdown Filtering** — Device types filter based on selected energy source (e.g., steam shows valves only, electrical shows breakers/disconnects). Verification methods filter based on device type with temperature variants (Hot/CHW) auto-resolved from energy source
- **Quick picks** (build 154) — an open source card shows Energy Source, Device Type, Location and Verification as one-tap chips of your likely picks (from what this iPad used on rows like it); **More…** opens the whole list as before. Since build 176 a list you've answered folds to its pick and **Change** (tap Change, or the pick, for the chips again) — since build 182 only a list *you* answered: a Device, Location or Verification the app filled in (a template row, a source default) stays open with its chip lit until you tap an answer — and the chips' words are shorter — a water check without "- Hot" / "- CHW" ("Gauge only"), a Location without "of Equipment" ("Front") — while the list, the saved unit and the sheet keep the full names. Location always ends with a **Custom…** chip (build 160; **Other…** on a damper row) that opens the Custom Location box. **+ Add Energy Source** offers "+ <source>" chips: first the lines the template names but leaves to you (build 155: AHU - HHW → HHW In/Out; AHU - Steam, CHW, HHW → HHW In/Out, CHW In/Out — that template is no longer offered since build 175, AHU - Steam covers every steam AHU, but a unit saved on it keeps it; Heat Exchanger - CHW/Glycol → Glycol CHW In/Out, Glycol HW In/Out since build 179 — from then a Water Heater - Gas has DW In and DHW Out as its own rows), then the sources you add by hand on that equipment type (a steam class at the pressure your facility types); **+ Other…** opens the whole Energy Source list and adds the row you pick. One card is open at a time. Settings → "Quick picks on source cards" turns it all off. Saved values and exports are the same either way
- **Template Filtering by Equipment Type** — Template dropdown shows only relevant templates for the selected equipment type (e.g., Air Handler shows only AHU templates, ATS shows only ATS variants)
- **Custom Source Keyword Matching** — Custom energy sources (e.g., "HV Water") are matched by keyword to determine appropriate devices, verifications, and label prefixes
- **Voltage Prompt System** — ATS, Generator, and Chiller equipment types prompt for voltage selection (208V/480V; Keep Default = 208V; Cancel takes the pick back) to auto-populate Electrical sources — since build 179 also when their template (ATS - Generic, Emergency Generator, Chiller) is picked under another type. After an ATS's voltage the app asks which panel each feed's breaker is in (emergency first, then normal) and sets Location **Panel** with that **Panel ID** (build 153); the first two Electrical rows are tagged Emergency (generator) side / Normal (utility) side, the order loto-web reads them in. Since build 151 a Chiller also starts with CHW In and CHW Out as separate sources (after its Electrical), and a Battery Charger type uses the Standard Electrical template. Since build 177 a Chiller's voltage is followed by **About this chiller** — one sheet asking about a drive (Yes makes its Electrical row a VFD), a separate capacitor bank, water- or air-cooled (water-cooled adds Condenser Water In and Out) and pumps of its own (their names go into Tied To "Shut Down"); after Save & New the app offers to start those pumps next, and the Saved list keeps them under **Still to capture** until a unit by that name is saved. Since build 178 a **Heating HW Pump** gets **About this pump** after its voltage (does it feed a heat exchanger, can it be locked out on its own, is it the only pump → Tied To) and a **Heat Exchanger - Steam** gets **About this heat exchanger** (its pumps, their own valves → Tied To; its pumps offered next with their answers filled in). Where the pumps share their valves, **One system…** makes the unit loto-web's **HHW System - Steam**: one Electrical row per pump with the pump's tag as Device ID ("Pump tag"), no Kinetic, the steam / condensate / HHW boundary / make-up rows. The template is also the Heat Exchanger type's third choice (2–4 pumps)
- **Equipment sheets** — one "About this …" pop-up of chip questions after a unit's rows are in, each answer changeable later in the unit's box under Notes: the chiller (build 177), the heating hot water pump, steam heat exchanger and One system (178), and since build 183 the generator, fire pump, jockey pump, mini split, condensing unit, CHW / condenser water pump, cooling tower, hot water boiler, feedwater pump, DA tank and plate heat exchanger. Answers add the rows the unit is missing, set Tied To and write change-later notes; units they name (a chiller's pumps, a fire pump's jockey, a generator's day tank…) are offered next on Save & New
- **Transformer prompts** (build 122; since build 184 the primary first) — a Transformer asks its **primary feed** (panel, breaker or disconnect, voltage; the template's own row becomes "Primary Feed: …"), then the secondary main and any other sources that can energize the secondary, then offers **Photograph each breaker** (one camera button per row, the data plate and the arc flash label; since build 188 each breaker photo opens the 📍 marker, and an unmarked row has a Mark button). Primary V / Secondary V start from those answers, and in the iPad app **Read the data plate** reads the Data Plate photo on the device (no signal needed) into kVA, voltages, Connection, Taps, Impedance, Temperature rise and K-Factor, each shown with where it came from and filled only when ticked
- **Auto-Source Injection** — Equipment types auto-add standard energy sources (e.g., Elevator → Gravity/Potential; pumps → Electrical 208V; Condensing Unit → Electrical 208V + Disconnect)
- **Condensate Auto-Fill** — Condensate sources on AHUs, Heat Exchangers, Water Heaters, and Unit Heaters auto-fill Gate Valve + Temp Only - Hot
- **Duplicate Energy Source** — Clone any source card within an equipment entry
- **Reuse a Photo / Duplicate** — Reusing a photo on a source sets its Duplicate to Yes and the card says whose photo it is; setting Duplicate = Yes by hand (since build 176 the **Same photo as another source** box under the photo) on a source with no photo asks which photo shows it (Skip keeps it as is)
- **Reorder Energy Sources** — ▲/▼ arrows on each source card (both collapsed and expanded views) to nudge sources into the right order; photos move with their source
- **Link Shared Sources** — Link a source to another equipment's source (for shared valves, breakers, etc.). Room/building/all scope filter. Linking to an In/Out pair (e.g. CHW In/Out with 2 valves) asks which valve it shares — Both, the In valve only or the Out valve only (build 151); one valve makes the source that side ("CHW Out", Qty 1) and the sheet's Linked To says so. A link fills what the source left blank from the one it links to — its energy source, device, Device ID, location and verification, and since build 163 its existing LOTO tag (Atlanta), unit by unit; a tag the tech typed stays, with a warning when it differs. Linked source hides its photo slot (photo lives on the referenced source) and inherits the diagram label
- **Looking vs editing** (build 139; build 140) — a saved unit opened only to look at says so ("Looking at saved unit … nothing changed") and closes without being saved again — by Save & New, the banner's Close or a relaunch — so its export stamp stays. "Nothing changed" means nothing since it was opened: what opening fills in on a unit an older build saved doesn't count. Opening another unit, Duplicate and Clear don't ask about it
- **Preserved Edit State** — Editing a saved entry no longer removes it from the saved list. The entry shows an **EDITING** badge and the original is preserved until Save & New replaces it in place (only when something changed — see Looking vs editing above); **✕ Cancel edit** (on the banner above the form, build 140) drops the changes and leaves the saved entry exactly as it was, then starts a new unit where you were before opening it (build 151; build 150: the unit's own building and room), and **✕ Discard** (the header button) clears a new, unsaved unit but keeps its building and room (build 163; deleting the unit open on the form keeps them too)
- **Offline Support** — Service Worker with network-first caching strategy; works without internet after first load
- **Installable** — PWA manifest allows "Add to Home Screen" on mobile devices
- **Import / Backup** — JSON-based backup and restore with merge-or-replace on import and duplicate detection
- **Tied-To Equipment** — the equipment to shut down (or shut down and lock out) before work: one or more pieces of equipment, one box each ("+ Add another", build 174)
- **Survey Date** — Each unit's survey date is on the form (blank = the day it is saved) and decides which day's Information Sheet it goes on; changing it on a unit already exported asks first
- **Export Date Filter** — Export dialog lets you pick a specific date's entries, all dates, **not yet exported** (only the units not yet exported, each on its own day's sheet — since build 141; builds 109–140 sent the whole day of each), or undated entries; a unit with no date is asked for one. Filename includes the date suffix for specific-day exports.
- **Export Facility Filter** — one facility at a time (build 65), counted within the date picked; since build 185 a second group, **Whole facility — every date**, lists each facility with units on other dates too, and a pick sets the Date Filter to All dates and the Facility Filter to that facility (one Information Sheet per date, as always)
- **Same name, same room** (build 158) — an export with two units under one Equipment ID/Name in the same facility, building and room (a Duplicate whose name was never changed) asks first: **Fix the name first** stops it, **Export anyway** goes on. Case and spaces/hyphens don't count; the same name in another room never asks. The saved list marks such units **⚠ SAME NAME**.

### Overhead Sketch System

Collapsible section that auto-expands when a template's diagram is available or when editing an entry that already has sketch data.

- **20 SVG equipment diagrams** covering AHU, pumps, generators, chillers, heat exchangers, elevators, cooling towers, compressors, vacuum pumps, water heaters, UPS, and a general grid
- **Apple Pencil / finger drawing** on a canvas overlay with multiple pen colors
- **Draggable energy labels** (E-1, S-1, W-1, etc.) placed on the diagram; tap to place, drag to reposition, tap again to remove
- **Label picker filters to source-relevant prefixes only** (e.g., if the equipment has only electrical + steam sources, only E and S labels are offered)
- **Room-based label numbering** — numbers continue across all equipment in the same building+room (so AHU-1's S-3 and AHU-2's S-4 are consecutive, not both S-1)
- **Linked sources inherit the linked equipment's label** — if you link AHU-2's steam source to AHU-1's S-3, AHU-2's picker offers S-3 (same physical tag on both info sheets)
- **General Diagram Override** — switch any equipment to the blank grid
- **Undo Last Label** and Undo (stroke) buttons
- **Clear Sketch** button (confirmation required)

### Per-Site Fields

- **Building Picker Dropdown** — Since build 142, each facility's building list is imported on the device: Settings → Buildings at this facility → Import from Excel (.xlsx or .csv; the column headed Building / Bldg, a Building Name, Name or Description column shown beside each). The menu lists them, with Enter Building for one not listed; a unit saves the building as listed. Kept on the device only — import it on each iPad. Since build 143 a list replaced by a new import or removed is kept (the last five per facility), and **Earlier lists…** puts one back. No list: Building is typed (as since build 63).
- **Room Auto-Fill** — Room number persists alongside building after Save & New
- **Misc Photos** — Additional photo capture slots beyond standard equipment/source photos
- **Device ID Field** — Per-source identifier (e.g., Pump 3, V-201)

## Conditional Filtering Maps

### Device Type Filtering (by Energy Source)

| Energy Source Category | Available Devices |
|---|---|
| Electrical | Disconnect, VFD, VFD - Breaker w/Padlock (a drive whose own isolation is a padlocked breaker on it: a VFD in all but its name, build 171), VFD - Upstream Breaker, VFD - Upstream Disconnect (a drive with no disconnect of its own, locked out upstream: no feeder, build 170), Switch, Breaker, Plug, Fuse, Quick Disconnect (+ padlock variants) |
| Steam / Water (HHW, CHW, Condensate, DW, Feedwater, Glycol, Energy Recovery Water, etc.) | Gate Valve, Ball Valve, Butterfly Valve, Ckt Setter, Chain (+ cable/padlock variants) |
| Pneumatic / Gas / Fuel / Refrigerant / Chemical / Thermal | Gate Valve, Ball Valve, Butterfly Valve, Chain (no Ckt Setter) |
| Kinetic | Rotating |
| Gravity/Potential | Potential |
| Hydraulic | Hydraulic |
| Custom/Unknown | Full device list |

### Verification Filtering (by Device Type + Energy Source)

| Device | Base Verification Options |
|---|---|
| Breaker | Meter, Controls, SW (On/Off), SW (Hand/Off/Auto), Button (Start/Stop), Button (Other) |
| Disconnect | Controls, Meter, SW (On/Off), SW (Hand/Off/Auto), SW (H/O/A), SW (Other), Button (Start/Stop), Button (Other) |
| VFD | Controls, Meter, SW (Hand/Off/Auto), SW (H/O/A), SW (Drive/Off/Bypass), SW (VFD/Off/Bypass), SW (Drive/Off/Bypass) + Button (H/O/A) - VFD (a bypass drive verified at its selector and its keypad, build 147), SW (H/O/A) + Button (Start/Stop) - VFD (a drive's selector and Start button, build 170; the two VFD - Upstream devices and, since build 171, VFD - Breaker w/Padlock take this same list), SW (Other), Button (Start/Stop) - VFD, Button (Hand/Off/Auto) - VFD, Button (Other) |
| Switch | Controls, Meter, SW (On/Off), SW (Hand/Off/Auto), Button (Start/Stop), Button (Other) |
| Plug | Controls |
| All Valves + Ckt Setter + Chain | Gauge/Drain, GaugeOnly, Drain Only (with Hot/CHW variants from energy source) + Temp Only - Hot for hot sources |
| Rotating | Rotating |
| Potential | Block |
| No device selected yet | Union of all verifications valid for the selected energy source |
| Custom/Unknown | Full verification list |

**Temperature variants** (applied to valve verifications):
- **Hot** (Steam, HPS, LPS, MPS, HHW, DHW, Feedwater, Condensate, Glycol HW): Gauge/Drain - Hot, GaugeOnly - Hot, Drain Only - Hot, Temp Only - Hot (shown first)
- **CHW** (CHW only): Gauge/Drain - CHW, GaugeOnly - CHW
- **A Domestic Water Heater** offers the Hot variants on its water rows as well (a DW In too); since build 181 never on its gas, fuel or chemical rows
- **Other** (DW, Domestic, CW / Condenser Water — the warm tower side — Pneumatic, Fuel, etc.): Gauge/Drain, GaugeOnly, Drain Only (plain)
- **Chemical In / Chemical Out** (build 179): the card's checks are chips — **Gauge** (saves GaugeOnly) / **Visual** / **Controls** / More… — one per row; Controls is on their list too.
- **Visual** (Condenser Water rows since build 157, Chemical In / Chemical Out rows since build 161): loto-web's "Visually confirm absence of flow through lines." — a Cooling Tower's Condenser Water In / Out default to it, and a new Chemical In / Chemical Out row starts on it (build 162). On a condenser water row still on the Drain/Gauge boxes it is a chip on the "Saves as" line beside More options… (build 162; under the boxes until build 165; not picked)

### Template Filtering (by Equipment Type)

| Equipment Type | Available Templates |
|---|---|
| Air Handler | AHU - Steam, AHU - HHW, AHU - Steam CHW HHW |
| Elevator | Elevator - Traction, Elevator - Hydraulic |
| ATS | ATS - Generic, ASCO 7000, Non Byp, Kohler, Zenith |
| Condensate Return Unit | Condensate Return Unit, Condensate Return Unit - Steam |
| Unit Heater | Unit Heater - Steam, Unit Heater - HHW |
| Domestic Water Heater | Water Heater - Steam, Water Heater - Gas, Water Heater - Electric |
| Heat Exchanger | Heat Exchanger - Steam, Heat Exchanger - CHW/Glycol |
| Mini Split | Condensing Unit |
| Condensate Pump | Heating Hot Water Pump |
| Humidifier | Water Heater - Steam (general diagram override) |
| Boiler / Steam PRV Station | Standard Electrical (general diagram) |
| Single-match types | Auto-selected |
| Custom / New Equipment | Full template list |

See `LOTO_Mapping_Reference.docx` (local working copy) for the complete auto-source mapping for every template.

## Export Formats

**ZIP Export** (`LOTO_Export_YYYY-MM-DD[_filterdate].zip`) containing:

| Content | Filename Pattern | Description |
|---|---|---|
| CSV data | `LOTO_FieldData_YYYY-MM-DD.csv` | All equipment and energy source rows (includes Linked To column) |
| Equipment photos | `{EquipName}_main.jpg` | Main equipment photo |
| | `{EquipName}_dataplate.jpg` | Data plate photo |
| | `{EquipName}_ee.jpg` | EE number photo |
| Source photos | `{EquipName}_source{N}.jpg` | Energy source photo (1-indexed) |
| Diagrams | `{EquipName}_diagram.png` | Annotated overhead sketch |

**Excel Info Sheet** — Professional formatted `.xlsx` with equipment headers, 10-row source tables, photo filename references, page numbering, and linked-source markers in the detail cell.

## Architecture

```
loto-info-sheet/
├── index.html                          # Main app (identical content at both URLs)
├── FingerLakes_Information_Sheet.html  # Same file — preserved for existing bookmarks/PWA installs
├── manifest.json                       # PWA manifest
├── manifest_fl.json                    # PWA manifest (kept for existing FL PWA installs)
├── sw.js                               # Service Worker (network-first caching)
└── README.md
```

### Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML / CSS / JavaScript (no framework) |
| Styling | CSS custom properties, light theme by default (manual Dark theme toggle in Settings since build 82), mobile-first responsive grid |
| Storage (primary) | IndexedDB — full-resolution photos as ArrayBuffers |
| Storage (fallback) | localStorage — JSON metadata, thumbnails, base64 photo fallback |
| Offline | Service Worker with network-first strategy |
| ZIP generation | [JSZip 3.10.1](https://stuk.github.io/jszip/) (CDN) |
| Excel generation | [ExcelJS 4.4.0](https://github.com/exceljs/exceljs) (CDN) |
| Sketch | Inline SVG diagrams + HTML5 Canvas overlay with pointer events (Apple Pencil support via setPointerCapture) |

### Data Flow

```
Camera / File Input
       │
       ▼
  Photo captured (resized to configured resolution)
       │
       ├──► IndexedDB  (full-res ArrayBuffer, keyed by dbKey)
       └──► localStorage (thumbnail for preview)

Form Inputs ──► localStorage (auto-saved as JSON)
       │
       ▼
  Save Entry ──► Saved Equipment list (localStorage)
       │    (or replace-in-place if editingEntry is set)
       ▼
  Export (filtered by date) ──► iOS app: ZIP written into the app's Cache a file at a time
                            │     (makeCacheZipWriter, build 134) ──► share sheet
                            ──► web / Export to SharePoint: ZIP blob (JSZip) ──► download / upload
                            ──► XLSX (ExcelJS)  ──► Embedded in ZIP
```

### UI Layout

- **Header** — App title, version badge, navigation (List, Settings, Import, Backup, Export)
- **Saved Equipment Panel** — Collapsible sidebar listing previously saved entries with edit/duplicate/delete. Entries currently being edited show an **EDITING** badge. Show All / Today / Yesterday, a search, and (since build 145) a **Facility** menu that shows one facility's units only — remembered on the device, it follows a unit saved under another facility and a new facility in Settings, and Bulk Delete opens on it.
- **Equipment Form** — 2-column grid for equipment metadata fields (type, name, building, room, template, tied-to)
- **Photo Grid** — 3-column capture grid (Main, Data Plate, EE Number) with view-before-retake
- **Energy Sources** — Dynamic collapsible cards with add/remove/duplicate/reorder/link controls; conditional device and verification dropdowns. Since build 138 an open card is in sections (what it is; where it's isolated and verified; a Drive, Valve or Damper band; the photo); since build 176 in two columns — Energy Source, Device Type, Device ID with a − / + Quantity beside it, Location, Verification and the Valve questions on the left, the photo, "Same photo as another source" and Detail on the right, a drive's or damper's questions full width under both, one column on a phone — and with Simplified verification on (Settings) a water row's Verification is **Gauge** · **Drain** · or **None** chips (None = the Temp Only code, as both boxes unticked saved before); Valve State is tap buttons, with Link, Copy, Duplicate, Split and Remove under **More**; a drive's card shows the feeder row that feeds it and the feeder's card its drive, each with **Go to**. Since build 148 a closed card of Quantity 2+ reads **×2**, and an AHU's count of 2 asks **Drives Together?** (one VFD line of Quantity 2, or a line each). Since build 149 a steam row's More menu has **Change steam pressure**: the whole number typed (1–300) goes into the name, "MPS 30 PSI", which is what loto-web prints
- **Overhead Sketch** — Collapsible section with SVG diagram + canvas drawing layer + draggable energy labels
- **Misc Photos** — Additional photos beyond the standard equipment/source slots (up to 30 a unit since build 137)
- **Notes Section** — Free-text area per equipment entry. **+ NOTE** / **+ CAUTION** start a line that loto-web prints in the procedure's Section 2 as written; on an AHU, a **+ Common note…** menu adds a stock NOTE line (the duct smoke damper, build 136) to reword for the unit
- **Bottom Bar** — Source counter, storage usage indicator, Save & New / Export buttons

## Getting Started

No build step required. The app is a single HTML file served via GitHub Pages.

**To run locally:**

```bash
# Any static file server works
python3 -m http.server 8000
# Then open http://localhost:8000
```

**To install on mobile:**
1. Visit [the live app](https://whittw1.github.io/loto-info-sheet/)
2. Tap the browser's share/menu button
3. Select "Add to Home Screen"

**Cache bypass:** Append `?bypass=1` to the URL to force-load the latest version (useful when the service worker is caching an old version).

## Browser Compatibility

Designed for modern mobile browsers with camera access. Includes iOS Safari-specific fallbacks for photo storage (localStorage base64 when IndexedDB is unreliable). Service worker uses one-time purge on first load to clear stale caches.

## Version History

- **v7.0** — **Merged the FL and original editions into a single codebase.** Both URLs now serve identical content; all future changes land in both files at once. Added collapsible Overhead Sketch section.
- **v6.15 (FL) / v6.6 (original)** — Water Heater - Electric template added
- **v6.14 (FL) / v6.5 (original)** — Preserved saved entry during editing (no more data loss on cancel), improved linked source label fallback
- **v6.11 (FL) / v6.3 (original)** — Export dialog date filter
- **v6.10 (FL)** — Linked sources inherit diagram label from referenced equipment; larger label markers on diagram
- **v5.97 (FL) / v5.0 (original)** — Conditional device/verification/template filtering, custom source keyword matching, condensate auto-fill, DISC removal from diagrams
- **v5.87 (FL) / v4.4 (original)** — Voltage prompt system, duplicate source button, photo view-before-retake, draggable labels, building picker
- **v4.0** — IndexedDB photo storage, equipment templates, auto-source injection, export system
