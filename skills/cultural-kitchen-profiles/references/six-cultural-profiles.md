# Six Cultural Kitchen Profiles & Kosher Boundary

Reference for `cultural-kitchen-profiles`. Combines cultural zoning with `room-kitchen-ergonomics` and `regional-standards-compliance`.

## 0. Hard Exclusion Guard — Kosher Halachic Kitchens

SpatioCAD explicitly excludes Kosher / *koszerna* kitchens: **never** invent dual-sink/dual-appliance halachic separations or counter rules. Inform the user that authoritative halachic guidance is required and execute only explicit user-specified geometry.

## 1. Asian Wet / Dry Kitchen

- Divide sealed high-CFM **Wet** cooking zone (`door_sliding` or glazed partition, solid-wall hood `KIT-WIN-01`, floor-drain slope, porcelain/granite tile, `600–900 mm` wok hob + deep sink, `>= 1000–1200 mm` aisle) from open **Dry** island/espresso bar (`autoSurface: true`).

## 2. Gulf Show / Dirty / Majlis (`worldZone: "gcc"`, `230V`, Type `G`)

- **Dirty Kitchen**: Enclosed back-of-house service kitchen with service door, bulk cold/dry pantry, heavy exhaust, `>= 1200 mm` aisle.
- **Show Kitchen**: Open showcase stone island (`Calacatta`/`travertine`) for plating & breakfast.
- **Majlis Buffer**: Vestibule or solid-core door isolating cooking odors/noise from formal **Majlis** reception.

## 3. Japanese LDK (`worldZone: "jp"`, `100V`)

- Align open LDK runs to `910 mm` (`half-ken`) / `1820 mm` grid (`650 mm` D, `850 mm` H counters), orient peninsula toward dining/living sightlines, hide tall pantry behind `hikido` (`door_sliding`), and keep `>= 900 mm` passage to `washitsu`/tatami.

## 4. Indian Vastu Shastra (`+Y` North, `+X` East)

- Anchor kitchen in **South-East (`Agni`)**; place cooktop on solid **East** wall (`angleDeg: 270`, cook faces East); place sink (`KIT-SINK-01`) in **North-East (`Ishanya`)** `>= 600–900 mm` from hob; anchor fridge/grain pantry **South/West** (`WindowBlockedByTallCabinet` safe).

## 5. Nordic Kitchen

- Maximize daylight (`LRV >= 70` walls, pale ash/birch/oak, zero uppers on window walls, `KIT-SINK-01` under window), anchor a **Fika** wood island/table (`stol_pro_paged_140`), and layer `2700–3000K` (`CRI >= 90`) practicals.

## 6. Mediterranean Kitchen

- Center a solid-wood/stone family table (`>= 900–1200 mm` perimeter aisles), pair terracotta/limestone/zellige (`spatio_floor_paint`, `spatio_wall_segment_set`) with direct `>= 900 mm` flow to shaded terrace (`door_balcony` / `window_hs`).
