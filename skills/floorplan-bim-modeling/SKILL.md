---
name: floorplan-bim-modeling
description: "2D CAD drafting, dimensions, closed CCW mline walls in mm, room zones, slabs, stairs, roofs, balconies, railings. (rzut 2d, sciany, wymiary, schody, dach, balkon, balustrada, strop, walls, stairs, roof)"
license: Apache-2.0
allowed-tools:
  - spatio_inspect_drawing
  - spatio_list_rooms
  - spatio_get_scene_3d
  - spatio_query_entities
  - spatio_execute
  - spatio_draw_walls
  - spatio_edit_wall
  - spatio_create_floor
  - spatio_create_stairs
  - spatio_create_roof
  - spatio_create_balcony
  - spatio_create_railing
  - spatio_view_mode
  - spatio_undo
  - spatio_redo
spatio-context:
  - rooms
  - scene3d
skill-tier: specialized
---

# Floorplan & BIM Modeling in SpatioCAD

Draft 2D plans, dimensions, closed CCW walls, rooms, slabs, stairs, roofs, balconies, and railings (`SPATIO-COORD-01` mm).

## 1. Inspect, Walls & Zones

1. Inspect units/extents via `spatio_inspect_drawing` and `spatio_list_rooms`.
2. Sizes: exterior walls `240–380 mm` thick, `2700–3000 mm` H (`>= 2500` habitable `WT26-HAB-01`); partitions `100–140 mm` (`120` def); railings `1050–1100 mm`.
3. Draw closed perimeters **CCW** via `spatio_draw_walls` (`closed: true`) or `spatio_execute("spatio.room")`; split zones with `spatio.room_separator`; tag `spatio.zone` (`ZoneStamp` / `WallEnclosure`, not `ManualBounds`). Edit via `spatio_edit_wall` (`offset`, `move_corner`, `split`, `curve`, `resize_segment`, `delete_segment`, `stretch_end`, `continue`, `slide`, `autoweld`).

## 2. Slabs, Stairs, Roofs, Balconies & Railings

- `spatio_create_floor` (`points`, `pattern`/`finish`, `withZone`, `roomName`), `spatio_create_stairs` (`stairs_straight|l|u|spiral|winder`, `2*riser + tread ≈ 600–650`), `spatio_create_roof` (`gable|hip|flat|shed`), `spatio_create_balcony`, `spatio_create_railing` (`heightMm: 1050`).
- Verify enclosed rooms via `spatio_list_rooms` + `spatio_get_scene_3d(compact: true)`.

## References

- `activate_skill(name="floorplan-bim-modeling", reference="bim-syntax-reference.md")`: JSON schemas for `spatio_execute` 2D/dim/BIM & slabs/stairs/roofs.
