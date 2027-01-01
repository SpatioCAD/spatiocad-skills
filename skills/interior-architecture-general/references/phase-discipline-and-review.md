# Phase Discipline, Anchor Graph & Adversarial Review

Reference for `interior-architecture-general`.

## 1. 6-Phase Workflow (`SPATIO-PHASE-01`)

| Phase | Goal | SpatioCAD Tools | Exit Gate |
|---|---|---|---|
| **1. Inspect** | Lock locale, polygons, free wall spans, openings, and uploaded `Floorplan` PDF/images | `spatio_get_spatial_context`, `spatio_list_rooms`, `spatio_inspect_drawing`, `spatio_read_pdf_plan`, `spatio_read_image_plan` | No guessed geometry; `worldZone` locked |
| **2. Zone** | Separate circulation, wet/dry, social/quiet zones | `spatio_execute` (`spatio.room_separator`, `spatio.zone`) | Continuous `>= 900 mm` paths |
| **3. Anchor** | Place Tier 1 anchors -> Tier 2 pairs -> Tier 3 `surface_snap` | `spatio_library_search`, `spatio_place_asset`, `spatio_surface_resolve`, `spatio_surface_drop` | Semantic bindings (`alignToWall`, `faceHandle`, `adjacentToHandle`) |
| **4. Finish/Light** | Assign PBR finishes & 3-layer lighting (`<= 12` local lights) | `spatio_floor_paint`, `spatio_wall_segment_set`, `spatio_adjust_lights`, `spatio_set_environment` | `sRGB 215–235` albedo; `AE_TARGET_MEDIAN = 0.46` |
| **5. Validate** | Deterministic geometric/ergonomic/regional audit | `spatio_validate_layout` | `valid == true`, `errorCount == 0` |
| **6. Visual QA** | Inspect 2D/3D views; loop back on any defect | `spatio_render_2d`, `spatio_solve_camera`, `spatio_capture_viewport_3d`, `spatio_move_asset` | Zero clipping, zero floating decor |

**Back-Edge Rule:** Never accept `errorCount > 0`. Fix root cause in Phase 3 (`spatio_move_asset` / `spatio_replace_asset`) and re-run Phase 5.

## 2. Anchor-First Dependency Tiers

1. **Tier 0 — Shell**: Walls, slabs, doors, windows (`floorplan-bim-modeling`, `openings-and-collisions`).
2. **Tier 1 — Primary Anchors**: Kitchen sink -> cooktop/hood -> fridge; Living TV stand -> sofa; Bedroom bed -> wardrobe; Bath WC -> shower -> vanity; Dining/Office table/desk.
3. **Tier 2 — Dependent Pairs**: Dishwasher beside sink (`gapMm: 0`), coffee table front of sofa (`450 mm`), armchairs facing coffee table, nightstands beside bed (`60 mm`), chairs tucked `<= 180 mm` facing table.
4. **Tier 3 — Surface Decor**: Lamps, monitors, plants, trays via `spatio_surface_resolve` + `spatio_surface_drop`.

## 3. 60-30-10 Palette & Adversarial Review

- **60% Dominant** (walls/ceilings/primary floor, `sRGB 215–235`, `LRV 55–85`), **30% Secondary** (upholstery/millwork/rugs, `LRV 20–55`), **10% Accent** (hardware/art/pendants, `ΔLRV >= 30` at functional edges); max 1–2 hero textures/room.
- **Visual QA Checks**: Catch floating decor (`z0 = 0`), orphaned seating, slalom paths, duplicate composite island fixtures (`KIT-DUP-01`), and foreign `120V`/`230V` items. Never invent missing site dimensions—inspect or use `ask_clarification`.

## 4. Post-Design Deliverables & External Execution

- **Spreadsheet & PDF Outputs**: After Phase 5/6 passes (`errorCount == 0`), produce `.xlsx` schedules/takeoffs (`excel_write`), read client cost sheets (`excel_read`), or export formatted multi-page A4/Letter reports (`pdf_generate`).
- **External Agent Discovery & Headless Tools**:
  - Skill Guide & Manifest: `https://spatiocad.com/help/agent-skills` and `https://spatiocad.com/skills/index.json` (individual files at `https://spatiocad.com/skills/<slug>/SKILL.md` and `https://spatiocad.com/skills/scripts/`).
  - Edge MCP Server: `https://mcp.spatiocad.com/mcp` (or `npx -y @spatiocad/mcp`), exposing 14 live tools and `spatiocad://skills/{slug}` resources.
  - CLI Tooling: `npx -y -p @spatiocad/sdk-node spatiocad-cli` (`setup`, `read-pdf`, `read-image`, `inspect`, `export`, `new`, `exec`) and desktop/portable `cadcraft-cli` bundles via `https://spatiocad.com/api/downloads`.
