---
name: sculta-furniture-builder
description: "Parametric 3D modeling & .glb edits in Sculta-Pipe (units(\"mm\"), +Z-up, assert, quad/section, wasm32) via spatio_sculta_edit & spatio_import_custom_glb. (fotel, dwuosobowy, sofa, krzeslo, stol, szafa, przerob, poszerz, wymodeluj, zmien wymiary, armchair, loveseat, widen, resize, remodel, 3d, glb)"
license: Apache-2.0
skill-tier: specialized
allowed-tools:
  - sculta_3d__eval
  - sculta_3d__inspect
  - sculta_3d__render
  - sculta_3d__convert
  - sculta_3d__export
  - spatio_sculta_inspect_selection
  - spatio_sculta_edit
  - spatio_import_custom_glb
  - spatio_place_asset
  - spatio_replace_asset
  - spatio_move_asset
  - spatio_list_rooms
  - spatio_list_furniture
  - spatio_get_spatial_context
  - spatio_library_search
  - spatio_validate_layout
  - spatio_view_mode
  - spatio_capture_viewport_3d
  - spatio_undo
spatio-context:
  - rooms
  - scene3d
  - spatial
---

# Custom 3D Furniture & Live Editing with Sculta 3D (SSOT)

Model 3D furniture or reshape selected items (*"zrób ten fotel dwuosobowy"*, *"widen this armchair into a loveseat"*).

## 1. Web (`wasm32`) / Cloud MCP vs Desktop

- **In-Memory First**: Never pass disk `path` on Web. Preferred: `spatio_sculta_inspect_selection` -> `spatio_sculta_edit` (in-memory `source.glb`, PBR restore, `BIM3D[...]` + 2D sync, Undo-safe). Cloud MCP: `sculta_3d__eval` (`artifactId`) -> `spatio_import_custom_glb` (`artifactId`, `handles`, `dimensionsMm: [w,d,h]`, `title`).
- **Desktop**: `sculta_3d__export` -> `spatio_import_custom_glb` (`path`).

## 2. Units, Modeling, `assert` & Sync

- Line 1 MUST be **`units("mm")`**; expose top-level sliders (`seats`, `seat_width`, `depth`, `height`); center `(0,0)`, floor `z=0`, `+Z` up, `-Y` front, `+Y` back.
- Prefer parametric Sculta-Pipe (`WT=true`); for catalog `.glb`, pipe `load("source.glb", strict: false) | repair()`.
- Add **`assert`** checks (`grounded`, `connected`, **`clearance`**, **`swing_clear`**, **`slide_clear`**).
- Lint via `sculta_3d__inspect({ "lint": true })`; review via `sculta_3d__render` (`view: "quad"`, `mode: "shaded"` / `"section"`; `spatio_undo` to revert); pass `dimensionsMm` + `title`, then run `spatio_validate_layout` + `spatio_capture_viewport_3d`.

## References

- `activate_skill(name="sculta-furniture-builder", reference="sculta-pipe-cheatsheet.md")`: `units("mm")`, `assert`, `load("source.glb")`, `quad`/`section`.
