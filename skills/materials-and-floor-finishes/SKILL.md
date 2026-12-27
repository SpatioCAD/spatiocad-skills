---
name: materials-and-floor-finishes
description: "PBR material search, indoor/outdoor floor painting (spatio_floor_paint), wall styling (spatio_wall_segment_set), and Render Wizard presets. (materialy, podloga, parkiet, jodelka, gres, mikrocement, sciana, tapeta, lamele, taras)"
license: Apache-2.0
allowed-tools:
  - spatio_list_rooms
  - spatio_get_scene_3d
  - spatio_get_wizard_state
  - spatio_query_entities
  - spatio_library_search
  - spatio_floor_paint
  - spatio_wall_segment_set
  - spatio_apply_wizard_step
  - spatio_capture_viewport_3d
  - spatio_view_mode
  - spatio_undo
  - spatio_redo
spatio-context:
  - rooms
  - wizard
  - scene3d
skill-tier: specialized
---

# PBR Materials, Floor Finishes & Wall Styling

Discover PBR materials and assign floor, terrace, wall, and wizard finishes. Cite `material-pbr-tuning` for albedo/roughness and `colorimetry-lrv-and-ies-lighting` for LRV/Munsell/NCS.

## 1. Search, Floors & Walls

- **Search**: `spatio_library_search(kind: "material")` for exact `materialId` and real-mm UV scale.
- **Floors (`spatio_floor_paint`)**: Pass `room` (auto-resolves/creates slab) or `handle`/`point`:
  - `pattern`: `gres_60x60|120x60|80x80|cegielka`, `panele`, `jodelka_klasyczna`, `jodelka_francuska`, `mikrocement`.
  - `finish`: indoor `oak`, `pl`, `cal`, `cb`, `cg`, `tz`, `bg`, `mw`; outdoor `tdk`, `pav`, `grs`.
- **Walls (`spatio_wall_segment_set`)**: `handle`, `segmentIndex` (`0`-based), `side` (`left|right|both`), `finishKind` (`none|paint|wallpaper|tiles|microcement|brick|lamele|wood|stone|texture`), `wallpaperPreset`/`materialId`/`colorHex`, `height` (`standard|wc_120|walkin_210|balustrade_105`).
- Apply wizard steps via `spatio_get_wizard_state` + `spatio_apply_wizard_step`; inspect in `spatio_capture_viewport_3d`.

## References

- `material-pbr-tuning` (`PBR-ALB-01`); `activate_skill(name="colorimetry-lrv-and-ies-lighting", reference="colorimetry-lrv-tables.md")` (`ΔLRV >= 30`, 60-30-10).
