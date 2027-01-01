---
name: interior-architecture-general
description: "Core mm frame (-Y front/+Y back), phase loop, clearances, wall alignment, surface_snap staging, validation. (aranzacja, meble, uklad, komunikacja, kolizje, rozmiesc, urzadz)"
license: Apache-2.0
spatio-context:
  - spatial
  - locale
skill-tier: core_foundation
---

# Interior Architecture General Principles (SSOT Core)

## 1. Coordinate Frame (`SPATIO-COORD-01`)

- Units: **`mm`** (`+X` East, `+Y` North, `+Z` Up `elevationZMm`); reply in `displayUnit`.
- Local furniture: **`-Y` Front**, **`+Y` Back**; `angleDeg` CCW (`0`=-Y, `90`=+X, `180`=+Y, `270`=-X).

## 2. Phase Loop (`SPATIO-PHASE-01`)

1. **Inspect**: Read `<user_locale>` + `spatio_get_spatial_context` (`rooms`, `walls[].freeSpansMm`, `openings`, `objects`). If `<current_uploads>` includes a `Floorplan` (PDF/PNG/JPG/WebP), inspect it first with `spatio_read_pdf_plan` or `spatio_read_image_plan` before modeling.
2. **Zone & Search**: Plan circulation/zones; `spatio_library_search` locked to `worldZone`.
3. **Place & Stage**: Anchors (`alignToWall`, `nearOpeningHandle`, `adjacentToHandle`, `faceHandle`) -> pairs -> `surface_snap` (`autoSurface: true` or `spatio_surface_resolve` + `spatio_surface_drop`).
4. **Validate & Fix**: `spatio_validate_layout` + `spatio_capture_viewport_3d`; loop via `spatio_move_asset`/`spatio_replace_asset`/`spatio_delete_entities` until `errorCount == 0`.

## 3. Universal Invariants

- **`SPATIO-OVLP-01`**: `cornersMm` inside room polygon (`OutOfRoomBounds`), zero `WallPenetration`, zero `FurnitureOverlap` (`<= 2 mm` tol).
- **`SPATIO-CIRC-01` / `02`**: Main paths `>= 900 mm`, primary corridors `>= 1200 mm`; door arcs & `clearanceZoneMm` clear (`DoorSwingBlocked`).
- **`SPATIO-TOUCH-01`**: `>= 120 mm` between freestanding items (`ImpermissibleTouching`), except functional pairs (`Chair`-`Table`/`Island`/`Desk`, `Nightstand`-`Bed`, flush kitchen runs).
- **`SPATIO-ALIGN-01` / `STAGE-01`**: Flush `+Y` wall-backed; never face walls (`SeatingFacingWall`); stage decor via `spatio_surface_resolve` + `spatio_surface_drop`.
- **`SPATIO-UTIL-01` / `PAL-01`**: Coverage `30%–55%` (max `62%`); 60-30-10 palette.

## 4. Deliverables & External Agent Discovery

- **Post-Design Deliverables**: Export client PDF briefs/schedules via `pdf_generate`, generate `.xlsx` BOQs and room schedules with formulas via `excel_write`, and inspect existing spreadsheets via `excel_read`.
- **External / Headless Setup**: Discover all 25 skills, 15 references, and ready-to-run `.mjs`/`.py` scripts at `https://spatiocad.com/help/agent-skills`, `https://spatiocad.com/skills/index.json`, `https://spatiocad.com/skills/scripts/`, `spatiocad-cli` (`npx -y -p @spatiocad/sdk-node spatiocad-cli`), and Edge MCP (`https://mcp.spatiocad.com/mcp`, `npx -y @spatiocad/mcp`, resource `spatiocad://skills/{slug}`).

## References

- `activate_skill(name="interior-architecture-general", reference="phase-discipline-and-review.md")`: 6-phase workflow, anchor tiers, deliverables, external discovery, adversarial QA.
