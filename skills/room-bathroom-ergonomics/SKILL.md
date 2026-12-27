---
name: room-bathroom-ergonomics
description: "Sanitary clearances (WC, washbasin), shower/tub sizing, washer spacing, rough-in order, grab-bar blocking, DCOF slip rating, mirror sconces. (lazienka, wc, toaleta, prysznic, wanna, umywalka, pralka, lustro, plytki)"
license: Apache-2.0
spatio-context:
  - spatial
  - locale
skill-tier: domain_room
---

# Bathroom & Wet-Room Ergonomics (SSOT)

Inherit `SPATIO-COORD-01`, `SPATIO-PHASE-01`, `REG-LOCALE-01`, and `REG-WET-01` (IP44/GFCI zones).

## 1. Sanitary Clearances (`SanitaryFrontClearance`, `SeatingFacingWall`)

Snap fixtures flush via `alignToWall` + `faceRoomInterior: true`:
- **`BATH-WC-01`**: Front `>= 550 mm` (`600×800` rec); CL `>= 400 mm` (`450–500` acc.) from side wall/fixture.
- **`BATH-BASIN-01`**: Rim `850 mm` AFF; front `>= 600 mm` (`700×900` rec); center `mirror` (`z0 ~ 1150–1250`) flanked by **vertical eye-level sconces** (`1650–1850 mm`, `300–500 lx`).
- **`BATH-SHW-01` / `LAUNDRY-01`**: Shower entry `>= 700 mm`, min `900×900` (`1200×900` ideal), exit `>= 700–800 mm`; washer front `>= 800–900 mm` (`600` EU / `27"` US).

## 2. Rough-Ins, Slip Safety & Blocking

- Rough-in order: (1) keep drains -> (2) rotate `90°` -> (3) relocate stack.
- Specify `DCOF >= 0.42` wet tiles, `840–915 mm` grab-bar blocking, `AQ-0` riser lagging (`WT26-AQ0-04`); run `spatio_validate_layout`.

## References

- `activate_skill(name="room-bathroom-ergonomics", reference="bathroom-renovation-checklist.md")`: Rough-ins, blocking, DCOF, 3-zone lighting, ventilation.
