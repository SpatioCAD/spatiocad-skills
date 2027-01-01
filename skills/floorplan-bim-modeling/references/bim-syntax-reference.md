# Floorplan & BIM `spatio_execute` Syntax Reference

Reference for `floorplan-bim-modeling` (`1 unit = 1 mm`).

## 0. PDF / Image Plan Reading & `SPATIO_PODRYS` Calibration

- **`spatio_read_pdf_plan`**: `{ "path" | "dataBase64", "page": 1, "password"?, "mode": "auto|vector|raster", "scaleFactor"?, "maxEdgePx": 1600, "includePreviewPng": true, "importToDrawing": false, "at"?: [x, y], "fade"?: 50 }`
  - `mode: "auto"` imports vector entities when present (`vector_pdf` / `hybrid_pdf`) or attaches a `SPATIO_PODRYS` raster underlay for scanned `raster_pdf` when `importToDrawing: true`.
- **`spatio_read_image_plan`**: `{ "path" | "dataBase64", "maxEdgePx": 1600, "includePreviewPng": true, "knownDistanceMm"?, "pixelPoints"?: [[x1, y1], [x2, y2]], "importAsUnderlay": false, "at"?: [x, y], "widthMm"?, "fade"?: 50 }`
- **`spatio_calibrate_underlay`**: `{ "handle"?, "p1": [x1, y1], "p2": [x2, y2], "distanceMm": 5000, "fade"?: 45, "visible"?: true, "lock"?: true, "remove"?: false }` (also accepts `distanceCm`).

## 1. 2D CAD & Dimensions (`spatio_execute`)

- **`line`**: `{ "points": [[x1, y1], [x2, y2]], "closed": false }`
- **`pline`**: `{ "vertices": [[x, y], ...], "closed": true, "width": 0 }` (`bulge` for arcs)
- **`circle`**: `{ "center": [x, y], "radius": 500 }` | **`rect`**: `{ "p1": [x1, y1], "p2": [x2, y2] }` | **`polygon`**: `{ "center": [x, y], "sides": 6, "radius": 500 }`
- **`arc`**: `{ "p1": [x1,y1], "p2": [x2,y2], "p3": [x3,y3] }` or `{ "center", "radius", "start", "end" }`
- **`text` / `mtext`**: `{ "point": [x, y], "text": "Salon 24.5 m2", "height": 150 }`
- **`dimlinear` / `dimaligned`**: `{ "p1": [x1,y1], "p2": [x2,y2], "at": [dx,dy], "rotation": 0 }`
- **`dimangular` / `dimradius` / `dimdiameter` / `dimarc` / `dimordinate`**
- **`spatio.autodim`**: `{ "point": [x, y] }` or `{ "all": true }`

## 2. BIM Rooms & Dedicated Tools

- **`spatio.room`**: `{ "shape": "rect|l_shape|polygon|circle", "origin": [x, y], "widthMm": 4500, "depthMm": 3600, "thicknessMm": 200, "heightMm": 2750, "refMode": "LICO_WEW", "withFloor": true, "withZone": true, "roomName": "Salon", "roomNumber": "01" }`
- **`spatio.room_separator`**: `{ "points": [[x1, y1], [x2, y2]] }` | **`spatio.zone`** | **`spatio.floor`**
- **`spatio_create_floor`**: `{ "points": [[x, y], ...], "pattern": "gres_60x60|gres_120x60|panele|jodelka_klasyczna|jodelka_francuska|mikrocement", "thickness"?, "z0"?, "withZone"?, "roomName"? }`
- **`spatio_create_stairs`**: `{ "point": [x, y], "style": "stairs_straight|stairs_l|stairs_u|stairs_spiral|stairs_winder", "width": 1000, "stepCount": 16, "floorHeight": 2900 }`
- **`spatio_create_roof`**: `{ "points": [[x, y], ...], "kind": "gable|hip|flat|shed", "pitchDeg": 35, "overhangMm": 600, "eaveHeightMm": 2750 }`
- **`spatio_create_balcony`**: `{ "points": [[x,y],...] }` or `{ "point": [x,y], "width": 3000, "depth": 1400, "z0": 0, "railingKind": "glass|vertical|horizontal" }`
- **`spatio_create_railing`**: `{ "points": [[x, y], ...], "heightMm": 1050, "z0": 0, "closed": false }`

## 3. Document Deliverables (`pdf_generate`, `excel_read`, `excel_write`)

- **`excel_read`**: `{ "path": "<art_...|up_...|file.xlsx>", "sheet"?: "<name>", "include_formulas": true, "max_rows": 200 }`
- **`excel_write`**: `{ "filename": "room_schedule.xlsx", "title"?: "Room Schedule", "sheets": [{ "name": "Rooms", "columns": [{ "col": 0, "width": 24 }], "headers": ["Room", "Area m2"], "rows": [["Salon", 24.5], ["Total", "=SUM(B2:B2)"]], "cells"?: [{ "row": 2, "col": 1, "formula": "=SUM(B2:B2)", "bold": true, "num_format": "0.00" }] }] }`
- **`pdf_generate`**: `{ "filename": "bim_report.pdf", "title"?: "BIM Report", "subtitle"?: "...", "page_size": "a4|letter", "sections": [{ "heading": "Room Summary", "paragraphs": ["..."], "table": { "headers": ["Room", "Area m2"], "rows": [["Salon", "24.5"]] } }] }`

## 4. Headless CLI, Edge MCP & Network Scripts Reference

- **Edge MCP (`https://mcp.spatiocad.com/mcp`, `npx -y @spatiocad/mcp`)**:
  - Plan tools: `read_pdf_plan` (`pdfBase64` or `pdfUrl`, `page`, `maxTextItems`), `read_image_plan` (`imageBase64` or `imageUrl`, `knownDistanceMm`, `pixelPoints`, `includePreviewImage`).
  - Skill resources: `spatiocad://skills/{slug}`, `spatiocad://skills/{slug}/references/{reference}`, `spatiocad://skills/scripts/{script}` (use `Authorization: Bearer ${SPATIOCAD_TOKEN}` when auth is needed).
- **`spatiocad-cli` (`npx -y -p @spatiocad/sdk-node spatiocad-cli`)**:
  - `spatiocad-cli setup [--force] [--url <https_url>]` — downloads and verifies native `spatiocad_ffi` binary into local cache.
  - `spatiocad-cli read-pdf <input.pdf> [--page <n>] [--scale <factor>] [--mode auto|vector|raster] [--password <pw>] [--import-out <out.dxf>] [--preview] [--api-key <YOUR_API_KEY>]`
  - `spatiocad-cli read-image <input.png|jpg|webp|bmp|tif> [--known-mm <mm> --points x1,y1,x2,y2] [--preview] [--api-key <YOUR_API_KEY>]`
  - `spatiocad-cli inspect <input.dxf|dwg|svg> [--api-key <YOUR_API_KEY>]`
  - `spatiocad-cli export <input.dxf|dwg|svg> --to <dxf|dwg|svg|png|pdf> --out <output> [--api-key <YOUR_API_KEY>]`
  - `spatiocad-cli new --out <output.dxf> [--imperial] [--api-key <YOUR_API_KEY>]`
  - `spatiocad-cli exec [<input.dxf|dwg|svg>] --cmd <command> [--params <json>] [--out <output>] [--metric] [--api-key <YOUR_API_KEY>]`
- **`cadcraft-cli`** (distributed via `https://spatiocad.com/api/downloads`):
  - `cadcraft-cli convert <in.pdf|dxf> <out.dxf|dwg|svg|png|pdf>`
  - `cadcraft-cli run --metric --cmd 'spatio.plan.read_pdf {"path":"<file.pdf>","includePreviewPng":false}'`
- **Downloadable Scripts (`https://spatiocad.com/skills/scripts/`)**:
  - `https://spatiocad.com/skills/scripts/pdf-plan-helper.mjs` (Node >= 18 PDF/image plan inspection via Edge MCP or `spatiocad-cli`)
  - `https://spatiocad.com/skills/scripts/pdf_plan_tool.py` (Python 3 stdlib `read_pdf_plan` / `read_image_plan` & skill fetcher)
  - `https://spatiocad.com/skills/scripts/mcp-call.mjs` (Node >= 18 Streamable HTTP MCP caller)
  - `https://spatiocad.com/skills/scripts/spatiocad-cli-export.mjs` (Node >= 18 `@spatiocad/sdk-node` batch wrapper)
