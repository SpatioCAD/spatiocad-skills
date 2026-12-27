---
name: interior-ergonomics-layout
description: "Multi-room layout validation, semantic anchors (alignToWall, nearOpeningHandle, adjacentToHandle, faceHandle), SpaceUtilization, and ViolationCode repair via spatio_validate_layout. (walidacja ukladu, kolizje, bledy ergonomii, naprawa rozmieszczenia, multi-room layout)"
license: Apache-2.0
spatio-context:
  - spatial
skill-tier: specialized
---

# Multi-Room Ergonomics Validation & Semantic Repair (SSOT)

Run deterministic multi-room spatial validation (`spatio_validate_layout`), use semantic placement anchors, and repair every `ViolationCode` cleanly.

## 1. Semantic Anchors (`spatio_place_asset` / `spatio_move_asset`)

Use `SPATIO-COORD-01` (`interior-architecture-general`) and semantic bindings instead of guessed coords:
- `alignToWall: "north" | "south" | "east" | "west" | "nearest"` + `faceRoomInterior: true` (`SPATIO-ALIGN-01`).
- `nearOpeningHandle: "<window_handle>"` (e.g., sink under window for `SinkWindowRelation`).
- `adjacentToHandle` + `adjacentSide` + `gapMm` + `lateralOffsetMm` + `matchAnchorAngle: true` (DW beside sink, nightstands beside bed, coffee table front of sofa, chairs around table).
- `faceHandle` / `facePoint` (sofa -> TV, armchair -> coffee table, chair -> table).

## 2. Multi-Room Validation Loop

1. Inspect via `spatio_get_spatial_context` before editing.
2. Enforce `OutOfRoomBounds`, `WallPenetration`, `FurnitureOverlap` (`SPATIO-OVLP-01`), `ImpermissibleTouching` (`>= 120 mm` except functional pairs, `SPATIO-TOUCH-01`), kitchen window rules (`WindowBlockedByHood`, `WindowBlockedByTallCabinet`), `SpaceUtilization` (`30%–55%`, max `62%`), and `accessibleMode: true` (`WT26-OZN-01` / `03`) when requested.
3. Always run `spatio_validate_layout` after edits; resolve every `Error` (`errorCount == 0`) via `spatio_move_asset` / `spatio_replace_asset` / `spatio_delete_entities` and re-validate until `valid == true`.

## References

- `activate_skill(name="interior-ergonomics-layout", reference="violation-codes-matrix.md")`: Full `ViolationCode` -> severity -> owner rule -> remediation matrix.
