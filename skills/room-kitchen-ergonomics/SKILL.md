---
name: room-kitchen-ergonomics
description: "NKBA guidelines, Blum DYNAMIC SPACE 5 zones, System 32 / DIN 68901, sink-window, hood/tall-unit window blocks, aisles, work triangle. (kuchnia, kuchni, aneks, szafki, wyspa, zlew, okap, okno, lodowka, plyta)"
license: Apache-2.0
spatio-context:
  - spatial
  - locale
skill-tier: domain_room
---

# Kitchen Ergonomics, NKBA & Blum DYNAMIC SPACE (SSOT)

Inherit `SPATIO-COORD-01`, `SPATIO-PHASE-01`, and `REG-LOCALE-01` (`worldZone` voltage/modules).

## 1. Window Prohibitions (`Error`)

- **`KIT-WIN-01` (`WindowBlockedByHood`)**: **NEVER** place a hood over or within `750 mm` of a window; put hobs/hoods on solid `walls[].freeSpansMm` or clear islands.
- **`KIT-WIN-02` (`WindowBlockedByTallCabinet`)**: **NEVER** place tall units (`height >= 1500 mm`) or tall fridges overlapping a window when `z1Mm > window.sillMm`.

## 2. Core Fixtures, Clearances & Blum 5 Zones

- **`KIT-SINK-01` (`SinkWindowRelation`)**: Center sink under window (`nearOpeningHandle`) if `sillMm >= 850 mm`; else face window (`dot >= 0.5`).
- **`KIT-DW-01` (`DishwasherSinkAdjacency`)**: Dishwasher (`kuch_zmywarka_60`) beside sink (`<= 900 mm`, flush `gapMm: 0`, `matchAnchorAngle: true`).
- **`KIT-DUP-01`**: Never pair composite island (`kuch_wyspa_180`) with extra wall hob/sink.
- **`KIT-AISLE-01` / `PREP-01` / `TRI-01`**: Aisle `>= 1000 mm` single/L (`1067` NKBA), `>= 1200 mm` galley/island; prep `>= 450 mm` (`600–1200` ideal) between sink & hob; hood `600–750 mm` above hob; triangle legs `1200–2700 mm` (perimeter `<= 8000 mm`).
- **`BLUM-ZONE-01`**: Consumables -> Non-consumables -> Cleaning -> Preparation -> Cooking (`System 32` / `DIN 68901`, `>= 50 mm` corner fillers, full-extension drawers). Stage via `SPATIO-STAGE-01`; verify via `spatio_validate_layout`.

## References

- `activate_skill(name="room-kitchen-ergonomics", reference="nkba-and-blum-system32.md")`: NKBA 31+ metrics, Blum 5 zones, `System 32` / `DIN 68901`.
