---
name: room-bedroom-ergonomics
description: "Bedroom ergonomics: EU/US bed sizes, side/foot clearances, headboard wall alignment, nightstand pairing, vanity spacing, bedside staging. (sypialnia, sypialni, lozko, materac, szafka nocna, komoda, toaletka, lampka)"
license: Apache-2.0
spatio-context:
  - spatial
  - locale
skill-tier: domain_room
---

# Bedroom Ergonomics (SSOT)

Inherit `SPATIO-COORD-01`, `SPATIO-PHASE-01`, `SPATIO-CIRC-02`, `SPATIO-STAGE-01`, and `REG-LOCALE-01`. For closets/wardrobes, see **`room-wardrobe-and-corridors`**.

## 1. Bed Sizes & Clearances (`BED-01`, `BED-02`)

- **Sizes**: EU `900/1400/1600/1800 × 2000 mm`; US Twin `38"×75"`, Full `54"×75"`, Queen `60"×80"` (`1524×2032`), King `76"×80"` (`1930×2032`).
- **Sides / Foot**: `>= 600 mm` (`750` ideal, `500` tight) on accessible double-bed sides (`>= 700` one side for singles); `>= 700–800 mm` foot (`>= 900` if passage).

## 2. Headboard, Nightstands & Dressers

- Anchor `+Y` headboard flush on solid interior wall (`alignToWall`, `faceRoomInterior: true`), clear of door swings and radiators (`>= 150–300 mm`).
- Pair nightstands (`gapMm: 0..60`, `adjacentToHandle`, `matchAnchorAngle: true`) at `450–600 mm` H; leave `>= 800–900 mm` in front of dressers/vanities; keep tall wardrobes off windows (`WindowBlockedByTallCabinet`).
- Stage lamps via `SPATIO-STAGE-01`, verify voltage (`REG-ELEC-01`), and run `spatio_validate_layout`.

## References

- `activate_skill(name="room-wardrobe-and-corridors", reference="wardrobe-and-corridor-systems.md")`: Wardrobes & closets.
- `activate_skill(name="regional-standards-compliance", reference="wt-2026-poland.md")`: Turning circles (`WT26-OZN-01`).
