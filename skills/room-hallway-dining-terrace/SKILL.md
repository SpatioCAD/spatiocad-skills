---
name: room-hallway-dining-terrace
description: "Entry landing, shoe/coat storage, dining table module, chair tuck/pull-out, pendant height, IP65 outdoor. (przedpokoj, hol, jadalnia, stol, krzesla, taras, balkon, szafka na buty)"
license: Apache-2.0
spatio-context:
  - spatial
  - locale
skill-tier: domain_room
---

# Hallway, Dining & Terrace/Balcony Ergonomics (SSOT)

Inherit `SPATIO-COORD-01`, `SPATIO-PHASE-01`, `SPATIO-CIRC-02`, and `REG-LOCALE-01`. For corridors/wardrobes, see **`room-wardrobe-and-corridors`**.

## 1. Entryway, Dining & Terrace (`HALL-01`, `DIN-01/02`, `TER-01`)

- **Entryway**: Clear `1500 × 1500 mm` landing (`DoorSwingBlocked` safe); slim shoe cabinets `240–350 mm` D (`>= 400` hangers, `>= 600` coat closet).
- **Dining**: `600 × 400 mm`/person (`1400×900` for 4, `1800×900` for 6); prefer bare wood (`stol_pro_paged_140`, `stol_okr_szyszka_120`) over draped cloth (`stol_pro_szyszka_180`). Anchor chairs (`adjacentToHandle: <table>, gapMm: -100..20, faceHandle: <table>`, `dot >= 0.50`, tuck `<= 180 mm`), keeping **`>= 450 mm` min (`750–900` ideal; `1050–1200` walkway)** behind backs (`DiningChairMisaligned`).
- **Pendant & Rug**: Pendant `700–850 mm` above tabletop (`z0 ~ 1450–1600`); rug `>= 500–610 mm` past table edges.
- **Terrace**: Patio door + `>= 900 mm` path clear; outdoor furniture & `IP65` lights (`REG-ELEC-01`). Run `spatio_validate_layout`.

## References

- `activate_skill(name="room-wardrobe-and-corridors", reference="wardrobe-and-corridor-systems.md")`: Wardrobes & corridors.
- `activate_skill(name="interior-architecture-general", reference="phase-discipline-and-review.md")`: Phase loop.
