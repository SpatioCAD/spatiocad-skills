---
name: drawing-edit-layers-qa
description: "CAD geometric edits (move, rotate, copy, scale, mirror, offset, trim, extend, fillet, chamfer, erase), layers, Undo/Redo, destructive safety. (edycja CAD, warstwy, move, rotate, trim, offset, fillet, undo, redo)"
license: Apache-2.0
allowed-tools:
  - spatio_inspect_drawing
  - spatio_query_entities
  - spatio_list_furniture
  - spatio_get_scene_3d
  - spatio_find_text
  - spatio_list_rooms
  - spatio_render_2d
  - spatio_delete_entities
  - spatio_execute
  - spatio_command_line
  - spatio_script
  - spatio_list_commands
  - spatio_manage_layers
  - spatio_calibrate_underlay
  - spatio_undo
  - spatio_redo
  - spatio_view_mode
spatio-context:
  - rooms
  - scene3d
skill-tier: specialized
---

# Drawing Editing, Layer Management & Scene QA

Transform CAD geometry, manage layers and `SPATIO_PODRYS` underlays, run QA, and recover with Undo/Redo. For read-only audits, see `dwg-audit`.

## 1. Query, Edit, Layers & Underlays

1. Query handles (`spatio_query_entities`), check layer locks (`spatio_manage_layers({ "action": "list" })`), check schemas (`spatio_list_commands`).
2. Edit via `spatio_execute` (`move`, `copy`, `rotate`, `scale`, `mirror`, `offset`, `trim`, `extend`, `fillet`, `chamfer`, `erase`), `spatio_delete_entities`, or `spatio_command_line`/`spatio_script`.
3. Organize onto semantic layers (`create|set_current|on|off|freeze|thaw|lock|unlock`); avoid `action: "delete"` (`laydel`) unless requested.
4. Manage `SPATIO_PODRYS` raster/PDF underlays via `spatio_calibrate_underlay` (2-point 1:1 scale with `p1`, `p2`, `distanceMm`/`distanceCm`, plus `fade`, `visible`, `lock`, or `remove: true`).

## 2. QA & Confirmation Safety

- Re-run `DWG-AUD-01`/`02` (`spatio_inspect_drawing`, `spatio_list_rooms`, `spatio_get_scene_3d(compact: true)`, inline `spatio_render_2d`); revert via `spatio_undo`/`spatio_redo`.
- Never execute bulk-destructive actions (`spatio_new_drawing`, `spatio_open`, bulk `erase` all, `laydel`, clear all lights, disk-writing `spatio_save`/`spatio_export`/`spatio_render_2d` `path`) without explicit user confirmation.

## References

- Read-only audit: see `dwg-audit`; `activate_skill(name="floorplan-bim-modeling", reference="bim-syntax-reference.md")`: 2D/BIM syntax.
