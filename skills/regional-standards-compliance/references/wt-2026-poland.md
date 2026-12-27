# Polish WT 2026 (`Dz.U. 2026 poz. 1579`), `OzN § 92` & `AQ-0`

Reference for `regional-standards-compliance` (`country_iso2: "PL"`).

## 1. `OzN § 92` Accessibility Checklist

| Rule ID | Element | WT 2026 / `OzN § 92` Spec | SpatioCAD Check |
|---|---|---|---|
| `WT26-OZN-01` | Turning circle | `>= 1500 × 1500 mm` clear in entry, accessible bath, kitchen aisle, bedroom/wardrobe turns | `spatio_validate_layout(accessibleMode: true)` (`AccessibleTurningCircle`) |
| `WT26-OZN-02` | Doors & thresholds | Accessible clear **`>= 900 mm`** (std internal `>= 800`), height `>= 2000–2050`, threshold **`<= 20 mm`** (`0` flush ideal), latch pull **`>= 500 mm`**, handles `850–1100 mm` AFF | `spatio_place_opening` |
| `WT26-OZN-03` | Corridors | Accessible corridor **`>= 1200 mm`** (`>= 1500 mm` at passing bays & 90° turns) | `spatio_validate_layout(accessibleMode: true)` (`AccessibleCorridorWidth`) |
| `WT26-OZN-04` | Sanitary & blocking | WC lateral transfer **`>= 900 mm`** (`CL >= 450–500 mm`, front `700–1200 mm`); level shower **`>= 900×900 mm`** (`1200×1200` rec, `1:50` slope); grab-bar blocking **`840–915 mm` AFF**; basin knee clear `>= 700 mm` H | `room-bathroom-ergonomics` |
| `WT26-OZN-05` | Contrast | **`ΔLRV >= 30`** between doors/frames/walls, grab bars/tiles, and step nosings | `colorimetry-lrv-and-ies-lighting` |
| `WT26-HAB-01` | Ceiling height | Habitable rooms **`>= 2500 mm`** clear | `spatio_get_scene_3d` |

## 2. `AQ-0` & `PN-B-02151-3` Acoustics

| Rule ID | Partition / System | `AQ-0` Requirement | Detailing |
|---|---|---|---|
| `WT26-AQ0-01` | Party walls | **`R'A1 >= 50–52 dB`** | Staggered shallow outlet boxes; no back-to-back chases |
| `WT26-AQ0-02` | Inter-dwelling slabs | **`R'A1 >= 51 dB`**, **`L'nT,w <= 53–55 dB`** | Floating screed on resilient mat (`s' <= 15 MN/m³`) + perimeter acoustic edge strips |
| `WT26-AQ0-03` | Interior partitions | Bed-living **`>= 35–40 dB`**; bath/WC **`>= 38–42 dB`** | Acoustic doors (`>= 27–32 dB` w/ drop seal), double-board + wool studs; avoid headboards on bath riser walls |
| `WT26-AQ0-04` | Shafts & equipment | Night noise in bedrooms **`<= 25–30 dB(A)`** | Lag soil stacks; anti-vibration pads under washer/DW; isolate exhaust grilles |
