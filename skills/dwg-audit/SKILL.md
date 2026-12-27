---
name: dwg-audit
description: "Read-only pre-render CAD audit: millimeter unit scale, RoomSourceKind tiers, wall enclosure gaps, layer hygiene, orphaned openings, and 3D readiness. (audyt DWG, audyt CAD, szczelnosc scian, wykrywanie pokoi, warstwy, dwg audit)"
license: Apache-2.0
allowed-tools:
  - spatio_inspect_drawing
  - spatio_query_entities
  - spatio_find_text
  - spatio_list_rooms
  - spatio_get_scene_3d
  - spatio_render_2d
spatio-context:
  - rooms
  - scene3d
skill-tier: specialized
---

# DWG & BIM3D Pre-Render Audit (SSOT, Read-Only)

Strictly read-only diagnostic before lighting or rendering.

## 1. Inspection Checks (`DWG-AUD-01`, `DWG-AUD-02`)

1. **`spatio_inspect_drawing`**: Check extents, millimeter scale (`2700 mm` walls vs `2.7`/`270`), frozen structural layers, and `0`/`Defpoints` clutter.
2. **`spatio_list_rooms`**: Check `RoomSourceKind`: `ZoneStamp` > `FloorPolygon` > `WallEnclosure` > `ManualBounds` (indicates open walls or missing slab).
3. **`spatio_find_text`**: Verify room labels (`Salon`, `Kuchnia`, `Łazienka`, `Sypialnia`, `Gabinet`, `Jadalnia`, `Korytarz`) sit inside polygons.
4. **`spatio_query_entities`**: Flag open wall gaps, missing slabs, duplicate walls (Z-fighting), and orphaned openings.
5. **`spatio_get_scene_3d` + `spatio_render_2d`** (inline PNG, no disk `path`): Verify extruded solids and furniture `elevation_z_mm`.
6. Report **Blockers**, **Warnings**, and **Passed** with `area_m2` and next step.

## References

- Mutating CAD repair & layers: see `drawing-edit-layers-qa`.
- `activate_skill(name="floorplan-bim-modeling", reference="bim-syntax-reference.md")`: BIM wall/zone/slab creation.
