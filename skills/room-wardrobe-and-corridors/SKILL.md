---
name: room-wardrobe-and-corridors
description: "System 32 hanging vs folded depths, double-rod heights, 80% rule, door/walk-in aisles, corridor widths, turning circle. (garderoba, szafa, korytarz, przedpokoj, wozek, accessible, turning)"
license: Apache-2.0
spatio-context:
  - spatial
  - locale
skill-tier: domain_room
---

# Wardrobe, Walk-In Closet & Corridor Ergonomics (SSOT)

Inherit `SPATIO-COORD-01`, `SPATIO-PHASE-01`, and `REG-LOCALE-01`.

## 1. Wardrobe Depths, Heights & Access (`WARD-*`, `CORR-01`)

- **Depths**: Hanging **`600 mm`** (`500` min w/ pull-out rail); folded shelves/shoes **`350–400 mm`**.
- **Heights & Fill**: Double rod **`1000 / 2000 mm`** AFF (`950–1050` drop); long coats **`1500–1700 mm`** drop; daily reach `450–1675 mm`; **`80%` fill rule**.
- **Front Aisles**: Hinged `>= 800–900 mm`; sliding `>= 700–800 mm` (`+90` track); walk-in `>= 900–1100 mm` (`>= 1500 × 1500 mm` accessible turn).
- **Corridors**: Primary `>= 1200 mm` (`1500` passing/turns); short secondary `>= 900–1000 mm`. Keep tall units off windows (`WindowBlockedByTallCabinet`) and clear of doors (`DoorSwingBlocked`); run `spatio_validate_layout` (`accessibleMode: true` when accessible).

## References

- `activate_skill(name="room-wardrobe-and-corridors", reference="wardrobe-and-corridor-systems.md")`: `System 32` closet tables, walk-in layouts, corridor turns.
