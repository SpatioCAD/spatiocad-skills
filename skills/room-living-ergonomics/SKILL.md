---
name: room-living-ergonomics
description: "Living room ergonomics: TV-sofa distance, coffee table gap, conversation spacing, anti-glare TV placement, rugs, terrace access. (salon, salonu, sofa, kanapa, naroznik, fotel, stolik kawowy, telewizor, tv, dywan)"
license: Apache-2.0
spatio-context:
  - spatial
  - locale
skill-tier: domain_room
---

# Living Room & Lounge Ergonomics (SSOT)

Inherit `SPATIO-COORD-01`, `SPATIO-PHASE-01`, `SPATIO-OVLP-01`, `SPATIO-UTIL-01` (`30%–55%`, max `62%`), and `REG-LOCALE-01`.

## 1. TV -> Sofa -> Coffee Table Chain (`LIV-WALL-01`)

- **No Wall-Facing (`SeatingFacingWall`)**: Never leave a solid wall `< 320 mm` in front of `-Y` seating/TV stands.
- **Sequence**: (1) TV stand (`szafka_rtv_tv65`) via `alignToWall` + `faceRoomInterior: true` perpendicular to windows -> (2) Sofa **`2200–3500 mm`** from TV via `faceHandle: "<tv>"` (`dot >= 0.55`, `1600–4500 mm`; 4K `1.2–2.5×` diag) -> (3) Coffee table **`400–500 mm`** (`min 350`) via `adjacentToHandle: "<sofa>", adjacentSide: "front", gapMm: 450` -> (4) Armchairs via `faceHandle: "<coffee_table>"` (conversation `<= 3000 mm`, max `3600`).
- **Walkways**: `>= 900 mm` main paths (`SPATIO-CIRC-01`), `>= 750 mm` side clearances.

## 2. Glare, Rugs & Staging (`LIV-GLARE-01`, `PROP-01`, `RUG-01`)

- Never place TV opposite large windows (`>= 1400 mm`, `TvWindowGlare`); keep patio doors + `>= 900 mm` approach clear.
- Sofa `60%–75%` of wall; coffee table `55%–75%` of sofa; rug `>= 200–300 mm` wider than sofa (`300–600 mm` wall border).
- Stage decor via `SPATIO-STAGE-01`, check `worldZone` voltage (`REG-ELEC-01`), and run `spatio_validate_layout`.

## References

- `activate_skill(name="interior-architecture-general", reference="phase-discipline-and-review.md")`: Phase loop & QA; see `colorimetry-lrv-and-ies-lighting` and `interior-styles-taxonomy`.
