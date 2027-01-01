---
name: dwg-audit
description: "Read-only pre-render CAD, PDF, and image plan audit: millimeter unit scale, RoomSourceKind tiers, wall enclosure gaps, layer hygiene, orphaned openings, and 3D readiness. (audyt DWG, audyt CAD, audyt PDF, podrys, szczelnosc scian, wykrywanie pokoi, warstwy, dwg audit)"
license: Apache-2.0
allowed-tools:
  - spatio_inspect_drawing
  - spatio_read_pdf_plan
  - spatio_read_image_plan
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

# DWG, PDF/Image Plan & BIM3D Pre-Render Audit (SSOT, Read-Only)

Strictly read-only diagnostic before modeling, lighting, or rendering.

## 1. Pre-Modeling PDF & Image Plan Inspection

1. **`spatio_read_pdf_plan`** (`importToDrawing: false`): Inspect uploaded or local PDFs (`path` / `up_...` / `art_...` / `dataBase64`, optional `page`, `password`) to check `sourceKind` (`vector_pdf` | `hybrid_pdf` | `raster_pdf`), `detectedScaleRatio` (e.g. `1:100`), `pageSizeMm`, extracted `roomLabels`, `dimensions`, `texts`, and `walls` candidates before importing.
2. **`spatio_read_image_plan`** (`importAsUnderlay: false`): Inspect PNG, JPEG, WebP, BMP, or TIFF floorplan images for `imageSizePx`, `contentBoundsPx`, `wallCandidatesPx`, and optional 2-point millimeter scale (`knownDistanceMm` + `pixelPoints`) before attaching a `SPATIO_PODRYS` underlay.
3. **Headless / External Read-Only Pre-Audit**: Outside the desktop app, inspect read-only via `npx -y -p @spatiocad/sdk-node spatiocad-cli inspect <input.dxf|dwg|svg>`, `spatiocad-cli read-pdf <input.pdf>` (omit `--import-out`), `spatiocad-cli read-image <input>`, or Edge MCP `read_pdf_plan` / `read_image_plan` at `https://mcp.spatiocad.com/mcp`. (Any mutating report generation such as `pdf_generate` or `excel_write` runs outside `dwg-audit` in `floorplan-bim-modeling` or `interior-architecture-general`.)

## 2. Drawing Inspection Checks (`DWG-AUD-01`, `DWG-AUD-02`)

1. **`spatio_inspect_drawing`**: Check extents, millimeter scale (`2700 mm` walls vs `2.7`/`270`), frozen structural layers, and `0`/`Defpoints` clutter.
2. **`spatio_list_rooms`**: Check `RoomSourceKind`: `ZoneStamp` > `FloorPolygon` > `WallEnclosure` > `ManualBounds` (indicates open walls or missing slab).
3. **`spatio_find_text`**: Verify room labels (`Salon`, `Kuchnia`, `Łazienka`, `Sypialnia`, `Gabinet`, `Jadalnia`, `Korytarz`) sit inside polygons.
4. **`spatio_query_entities`**: Flag open wall gaps, missing slabs, duplicate walls (Z-fighting), and orphaned openings.
5. **`spatio_get_scene_3d` + `spatio_render_2d`** (inline PNG, no disk `path`): Verify extruded solids and furniture `elevation_z_mm`.
6. Report **Blockers**, **Warnings**, and **Passed** with `area_m2` and next step.

## References

- Mutating CAD repair & layers: see `drawing-edit-layers-qa`.
- `activate_skill(name="floorplan-bim-modeling", reference="bim-syntax-reference.md")`: BIM wall/zone/slab creation.
