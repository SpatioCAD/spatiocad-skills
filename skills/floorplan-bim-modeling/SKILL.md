---
name: floorplan-bim-modeling
description: "2D CAD drafting, PDF/image plan import & 1:1 underlay calibration, dimensions, closed CCW mline walls in mm, room zones, slabs, stairs, roofs, balconies, railings. (rzut 2d, pdf, podrys, scan, rzut z pdf, sciany, wymiary, schody, dach, balkon, balustrada, strop, walls, stairs, roof)"
license: Apache-2.0
allowed-tools:
  - spatio_inspect_drawing
  - spatio_read_pdf_plan
  - spatio_read_image_plan
  - spatio_calibrate_underlay
  - spatio_list_rooms
  - spatio_get_scene_3d
  - spatio_query_entities
  - spatio_execute
  - spatio_draw_walls
  - spatio_edit_wall
  - spatio_place_opening
  - spatio_create_floor
  - spatio_create_stairs
  - spatio_create_roof
  - spatio_create_balcony
  - spatio_create_railing
  - spatio_validate_layout
  - spatio_view_mode
  - spatio_undo
  - spatio_redo
  - pdf_generate
  - excel_read
  - excel_write
spatio-context:
  - rooms
  - scene3d
skill-tier: specialized
---

# Floorplan & BIM Modeling in SpatioCAD

Read PDF/image plans, calibrate underlays, and draft 2D plans, dimensions, closed CCW walls, openings, rooms, slabs, stairs, roofs, balconies, and railings (`SPATIO-COORD-01` mm).

## 1. PDF / Image Plan-to-BIM Workflow

1. **Vector/Hybrid/Raster PDF (`spatio_read_pdf_plan`)**: Inspect with `mode: "auto"` first. For `vector_pdf` / `hybrid_pdf`, import geometry (`importToDrawing: true`, optional `scaleFactor`) or trace wall candidates. For scanned `raster_pdf`, attach a `SPATIO_PODRYS` underlay (`importToDrawing: true`) and calibrate 1:1 scale.
2. **Plan Image (`spatio_read_image_plan`)**: Read PNG/JPEG/WebP/BMP/TIFF (`path` or `up_...` upload), optionally calibrate directly via `knownDistanceMm` + `pixelPoints`, or attach (`importAsUnderlay: true`) onto `SPATIO_PODRYS`.
3. **2-Point 1:1 Scale Calibration (`spatio_calibrate_underlay`)**: Supply `p1`, `p2` and `distanceMm` (or `distanceCm`) to scale the `SPATIO_PODRYS` underlay to 1:1 mm (`fade`, `visible`, `lock`), then model walls, openings (`spatio_place_opening`), and floors (`spatio_create_floor`).

## 2. Inspect, Walls & Zones

1. Inspect units/extents via `spatio_inspect_drawing` and `spatio_list_rooms`.
2. Sizes & `wallType`:
   - Load-bearing / structural walls (`wallType: "load_bearing"` -> default layer `PROJEKT_SCIANY_NOSNE`): exterior/core walls `180–380 mm` thick (or `120 mm` structural shaft), `2600–3000 mm` H (`>= 2500` habitable `WT26-HAB-01`).
   - Interior partition walls (`wallType: "partition"` -> default layer `PROJEKT_SCIANY_DZIALOWE`): `80–150 mm` thick (`120` default).
   - Railings: `1050–1100 mm`.
3. Draw closed perimeters **CCW** via `spatio_draw_walls` (`closed: true`, `wallType: "load_bearing" | "partition"`) or batch multiple wall spans in one call using `segments: [{ points, closed, thickness, wallType, layer, height, alignment }]`; split zones with `spatio.room_separator`; tag `spatio.zone` (`ZoneStamp` / `WallEnclosure`, not `ManualBounds`). Edit via `spatio_edit_wall` (`offset`, `move_corner`, `split`, `curve`, `resize_segment`, `delete_segment`, `stretch_end`, `continue`, `slide`, `autoweld`).

## 3. Slabs, Stairs, Roofs, Balconies & Railings

- `spatio_create_floor` (`points`, `pattern`/`finish`, `withZone`, `roomNumber`, `roomName`), `spatio_create_stairs` (`stairs_straight|l|u|spiral|winder`, `2*riser + tread ≈ 600–650`), `spatio_create_roof` (`gable|hip|flat|shed`), `spatio_create_balcony` (supports `roomNumber`, `roomName`, and zone/area metadata for exterior balconies), `spatio_create_railing` (`heightMm: 1050`).
- Place balcony doors with `spatio_place_opening(kind="door_balcony" | "balcony_door", sillHeight=0, ...)`.
- Verify enclosed rooms and areas via `spatio_list_rooms` + `spatio_get_scene_3d(compact: true)` + `spatio_validate_layout`.

## 4. Schedules, BOM & Report Deliverables (`pdf_generate`, `excel_read`, `excel_write`)

- **`excel_read`**: Read existing `.xlsx` room schedules, takeoff sheets, or cost estimates (`path`, optional `sheet`, `include_formulas`, `max_rows`).
- **`excel_write`**: Generate multi-sheet `.xlsx` schedules and bills of quantities with typed columns, headers, number formats, and live Excel formulas (`=SUM(...)`).
- **`pdf_generate`**: Export multi-page A4 or Letter PDF reports (`filename`, `title`, `subtitle`, `sections` with paragraphs and tables) registered as thread artifacts.

## 5. External / Headless Workflows (CLI, Edge MCP & Scripts)

- **Edge MCP (`https://mcp.spatiocad.com/mcp` or `npx -y @spatiocad/mcp`)**: Call `read_pdf_plan` and `read_image_plan` for remote plan parsing, and read skill docs via `spatiocad://skills/{slug}` (e.g. `spatiocad://skills/floorplan-bim-modeling`).
- **`spatiocad-cli` (`npx -y -p @spatiocad/sdk-node spatiocad-cli`)**: Run `setup` (downloads native FFI binary), `read-pdf`, `read-image`, `inspect`, `export`, `new`, and `exec` locally (keyless Demo mode or `--api-key <YOUR_API_KEY>`).
- **`cadcraft-cli`** (from desktop/portable bundles at `https://spatiocad.com/api/downloads`): Run `cadcraft-cli convert <in> <out>` or `cadcraft-cli run --metric --cmd 'spatio.plan.read_pdf {"path":"<file.pdf>","includePreviewPng":false}'`.
- **Downloadable Helper Scripts (`https://spatiocad.com/skills/scripts/`)**: Fetch `pdf-plan-helper.mjs`, `pdf_plan_tool.py`, `mcp-call.mjs`, and `spatiocad-cli-export.mjs` (plus manifest `https://spatiocad.com/skills/index.json`).

## References

- `activate_skill(name="floorplan-bim-modeling", reference="bim-syntax-reference.md")`: JSON schemas for `spatio_execute`, `pdf_generate`/`excel_*`, CLI flags, Edge MCP, and helper scripts.
