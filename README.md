# SpatioCAD Agent Skills

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](./LICENSE)
[![Built-in Skills](https://img.shields.io/badge/Skills-25%20Built--In-emerald.svg)](#25-built-in-skills-inventory)
[![Reference Docs](https://img.shields.io/badge/References-15%20Markdown%20Files-teal.svg)](#15-progressive-disclosure-referencesmd-files)

Public, Apache-2.0 specification repository for **SpatioCAD's 25 built-in AI Agent Skills** (**4 new** + **21 refactored**) and **15 progressive-disclosure `references/*.md` files** used across SpatioCAD Studio, Desktop, Mobile, and MCP workflows.

- **Full Interactive Guide**: [https://spatiocad.com/help/agent-skills](https://spatiocad.com/help/agent-skills)
- **SpatioCAD MCP Server & Docs**: [https://spatiocad.com/mcp](https://spatiocad.com/mcp) · Endpoint: [`https://mcp.spatiocad.com/mcp`](https://mcp.spatiocad.com/mcp)
- **SpatioCAD Studio (WebGPU / WebAssembly)**: [https://spatiocad.com/studio/](https://spatiocad.com/studio/)

---

## Overview

SpatioCAD Agent Skills encode deterministic architectural, ergonomic, regional code, lighting, material, and 3D modeling standards into compact, modular Markdown instructions (`SKILL.md` + optional `references/*.md`).

Instead of bloating a model's context window with thousands of lines of building codes and CAD schemas on every turn, SpatioCAD uses a **3-tier progressive disclosure** system so agents load only the exact domain knowledge needed for the active task.

This repository contains **documentation-only Markdown skill definitions** (25 `SKILL.md` + 15 `references/*.md` = 40 skill files) with zero proprietary engine source code.

---

## 3-Tier Progressive Disclosure Workflow

1. **Tier 0 — `<skill_index>` (Always-On Compact Index)**
   Every session injects a compact `<skill_index>` listing each skill's slug and one-line trigger description (minimal token overhead).
2. **Tier 1 — L1 `SKILL.md` (On-Demand Skill Activation)**
   A skill is activated explicitly via `/skill-name` or `activate_skill(name="<slug>")`, or automatically by `SkillActivationMiddleware` when the user prompt matches trigger keywords (`domain_room` priority + `core_foundation` anchor; skipped in `compact_local` unless explicitly requested). Activating Tier 1 injects `<active_skills>` rules, promotes `allowed-tools`, and lists `[Available references: ...]`.
3. **Tier 2 — L2 `references/*.md` (On-Demand Deep Reference)**
   Heavy tables, 22-row violation matrices, code-compliance checklists, and JSON syntax recipes live in `references/*.md` and are loaded **only when needed**:
   ```text
   activate_skill(name="regional-standards-compliance", reference="wt-2026-poland.md")
   ```
   (`references/` prefix is optional; works even when the skill is already active; path traversal is rejected.)

---

## How to Browse & Use These Skills

### 1. Built-In Inside SpatioCAD (Zero Setup)
All 25 skills and 15 reference files are bundled natively inside **SpatioCAD Studio** ([https://spatiocad.com/studio/](https://spatiocad.com/studio/)), **SpatioCAD Desktop**, and **SpatioCAD Mobile**.
- Mention a room or workflow naturally (e.g., *"Design an accessible WT 2026 kitchen and validate clearances"*), or
- Trigger a specific skill directly with `/room-kitchen-ergonomics`, `/regional-standards-compliance`, `/photoreal-render-pass`, or `/sculta-furniture-builder`.

### 2. Connect External Agents via SpatioCAD MCP
Point Claude, Cursor, Windsurf, ChatGPT, or custom MCP clients at [`https://mcp.spatiocad.com/mcp`](https://mcp.spatiocad.com/mcp) to access SpatioCAD's live MCP tools alongside the `spatiocad://skills/index` and `spatiocad://skills/photoreal-render` MCP resources. See [https://spatiocad.com/mcp](https://spatiocad.com/mcp) for setup snippets.

### 3. Use Locally in Claude Code, Cursor, Codex, or Antigravity
You can clone this repository and copy any skill folder under `skills/<skill-slug>/` (including its `references/` subfolder) into your coding or design agent's skill directory:

```bash
git clone https://github.com/SpatioCAD/spatiocad-skills.git

# Example: install all 25 skills into a local .agents/skills/ or .claude/skills/ directory
cp -r spatiocad-skills/skills/* .agents/skills/
```

Each `SKILL.md` uses standard YAML frontmatter (`name`, `description`, `license: Apache-2.0`, `allowed-tools`, `spatio-context`, `skill-tier`) compatible with progressive-disclosure agent runners.

---

## 25 Built-In Skills Inventory

### 4 New Skills

| # | Skill Slug (`name`) | Tier | `spatio-context` | `references/*.md` | Core Standards, Parameters & Scope |
|---|---|---|---|---|---|
| 1 | [`room-wardrobe-and-corridors`](./skills/room-wardrobe-and-corridors/SKILL.md) | `domain_room` | `spatial`, `locale` | [`wardrobe-and-corridor-systems.md`](./skills/room-wardrobe-and-corridors/references/wardrobe-and-corridor-systems.md) | `System 32` hanging (`600 mm`, pull-out `380–450 mm`) vs folded (`350–400 mm`), double-rod (`1000 / 2000 mm` AFF, `1500–1700 mm` coats), daily reach `450–1675 mm`, `80%` capacity rule, hinged (`>= 800–900 mm`) / sliding (`>= 700–800 mm`, `+90–100 mm` track) / walk-in (`>= 900–1100 mm`) aisles, primary corridors `>= 1200 mm` (`1500 mm` turns/passing), `1500 x 1500 mm` turning circle (`accessibleMode: true`). |
| 2 | [`cultural-kitchen-profiles`](./skills/cultural-kitchen-profiles/SKILL.md) | `specialized` | `spatial`, `locale` | [`six-cultural-profiles.md`](./skills/cultural-kitchen-profiles/references/six-cultural-profiles.md) | 6 profiles: **Asian Wet/Dry**, **Gulf Show/Dirty/Majlis** (`worldZone: "gcc"`), **Japanese LDK** (`worldZone: "jp"`, `910/1820 mm` grid), **Indian Vastu Shastra** (SE `Agni`, East-facing `angleDeg: 270`), **Nordic** (`LRV >= 70`, **Fika** table/island), **Mediterranean** (terrace flow `>= 900 mm`). **Kosher exclusion**: Kosher (*koszerna*) halachic dual-zone kitchens are excluded and never fabricated. |
| 3 | [`colorimetry-lrv-and-ies-lighting`](./skills/colorimetry-lrv-and-ies-lighting/SKILL.md) | `specialized` | `lights`, `wizard`, `scene3d` | [`colorimetry-lrv-tables.md`](./skills/colorimetry-lrv-and-ies-lighting/references/colorimetry-lrv-tables.md), [`ies-en12464-lighting.md`](./skills/colorimetry-lrv-and-ies-lighting/references/ies-en12464-lighting.md) | Munsell & NCS notation, LRV bands (ceilings `75–85` / `sRGB 215–235`, walls `55–75`, floors `20–45`), `ΔLRV >= 30` contrast (`WT26-OZN-05`), metamerism (`5500–6500K` vs `2700–3000K`), `60-30-10` balance, IES / `EN 12464-1` lux (`500 lx` desk `U0 >= 0.60`, `UGR <= 19`), `CRI >= 90`, `ΔCCT <= 200K`, `MAX_LOCAL_LIGHTS_3D = 12`. |
| 4 | [`interior-styles-taxonomy`](./skills/interior-styles-taxonomy/SKILL.md) | `specialized` | `rooms`, `wizard`, `locale` | [`getty-aat-styles.md`](./skills/interior-styles-taxonomy/references/getty-aat-styles.md) | **Getty AAT** 10 canonical styles (Mid-Century Modern, Scandinavian, Japandi, Minimalist, Art Deco, Industrial, Contemporary, Traditional, Maximalist, Mediterranean) with `70/20/10` mixing rules mapped to `spatio_library_search`, `spatio_floor_paint`, `spatio_wall_segment_set`, `spatio_place_opening`, and `spatio_apply_wizard_step`. |

### Core Foundation Skills (`core_foundation` — 2 Refactored)

| # | Skill Slug (`name`) | `spatio-context` | `references/*.md` | Scope & Key Rules |
|---|---|---|---|---|
| 5 | [`interior-architecture-general`](./skills/interior-architecture-general/SKILL.md) | `spatial`, `locale` | [`phase-discipline-and-review.md`](./skills/interior-architecture-general/references/phase-discipline-and-review.md) | `SPATIO-COORD-01` (`mm`, `+X` East, `+Y` North, `+Z` Up; `-Y` front, `+Y` back, `angleDeg` CCW), 6-phase loop (`Inspect -> Zone -> Anchor -> Finish/Light -> Validate -> Visual QA`), Anchor Tiers 0–3, `SPATIO-OVLP-01`, `SPATIO-CIRC-01/02`, `SPATIO-TOUCH-01` (`>= 120 mm`), `SPATIO-ALIGN-01`, `SPATIO-STAGE-01`, `SPATIO-UTIL-01` (`30%–55%`, max `62%`), `60-30-10` palette. |
| 6 | [`regional-standards-compliance`](./skills/regional-standards-compliance/SKILL.md) | `locale`, `spatial` | [`wt-2026-poland.md`](./skills/regional-standards-compliance/references/wt-2026-poland.md), [`electrical-and-wet-zones.md`](./skills/regional-standards-compliance/references/electrical-and-wet-zones.md), [`global-accessibility-norms.md`](./skills/regional-standards-compliance/references/global-accessibility-norms.md) | `<user_locale>` / `worldZone` lock (`REG-LOCALE-01`, `REG-ELEC-01`, `REG-WET-01`), Polish **WT 2026** (`Dz.U. 2026 poz. 1579`, `OzN § 92` `WT26-OZN-01..05`, `WT26-HAB-01 >= 2500 mm`, `AQ-0` / `PN-B-02151-3`), `IEC 60364-7-701` wet zones `0/1/2`, EU `DIN 18040-2`, UK `Part M / BS 8300`, US `ADA 2010` / `NEC`, `jp` `100V` JIS, `au_nz` Type `I`. |

### Domain Room Skills (`domain_room` — 6 Refactored + 1 New above = 7 Total)

| # | Skill Slug (`name`) | `spatio-context` | `references/*.md` | Scope & Key Rules |
|---|---|---|---|---|
| 7 | [`room-kitchen-ergonomics`](./skills/room-kitchen-ergonomics/SKILL.md) | `spatial`, `locale` | [`nkba-and-blum-system32.md`](./skills/room-kitchen-ergonomics/references/nkba-and-blum-system32.md) | `KIT-WIN-01` (`WindowBlockedByHood >= 750 mm`), `KIT-WIN-02` (`WindowBlockedByTallCabinet`), `KIT-SINK-01` (`nearOpeningHandle` under `sillMm >= 850 mm`), `KIT-DW-01` (`<= 900 mm`, `gapMm: 0`), `KIT-DUP-01` (no duplicate wall hob/sink with `kuch_wyspa_180`), `KIT-AISLE-01` (`>= 1000 / 1200 mm`), `KIT-PREP-01` (`>= 450 mm`), `KIT-TRI-01` (`1200–2700 mm`, perim `<= 8000 mm`), **NKBA** (`NKBA-01..16`), **Blum DYNAMIC SPACE** 5 zones, **`System 32` / `DIN 68901`**. |
| 8 | [`room-bathroom-ergonomics`](./skills/room-bathroom-ergonomics/SKILL.md) | `spatial`, `locale` | [`bathroom-renovation-checklist.md`](./skills/room-bathroom-ergonomics/references/bathroom-renovation-checklist.md) | `BATH-WC-01` (`>= 550 mm` front, `CL >= 400 mm` / `450–500` acc.), `BATH-BASIN-01` (`850 mm` rim, `>= 600 mm` front, vertical sconces `1650–1850 mm`), `BATH-SHW-01` (`>= 900x900 mm`, `1200x900` ideal), `LAUNDRY-01` (`>= 800–900 mm` front), `BATH-PLUMB-01`, `BATH-SAFE-01` (`840–915 mm` grab-bar blocking), `BATH-TILE-01` (`DCOF >= 0.42` / `R10–R11`), `BATH-VENT-01` (`>= 50 CFM` / `85 m3/h`). |
| 9 | [`room-living-ergonomics`](./skills/room-living-ergonomics/SKILL.md) | `spatial`, `locale` | — | `LIV-WALL-01` TV (`szafka_rtv_tv65`) -> Sofa (`2200–3500 mm`, `faceHandle`) -> Coffee table (`400–500 mm`, `adjacentToHandle` `gapMm: 450`) -> Armchairs (`<= 3000 mm`), `LIV-GLARE-01` (`TvWindowGlare`), `PROP-01`, `RUG-01`, walkways `>= 900 mm`, `spatio_validate_layout`. |
| 10 | [`room-bedroom-ergonomics`](./skills/room-bedroom-ergonomics/SKILL.md) | `spatial`, `locale` | — | `BED-01/02` EU (`900/1400/1600/1800 x 2000`) & US (`Twin/Full/Queen/King`) bed sizes, `>= 600 mm` sides (`750` ideal), `>= 700–800 mm` foot, `+Y` headboard `alignToWall` + `faceRoomInterior`, nightstands `gapMm: 0..60`, `>= 800–900 mm` dresser clearance. |
| 11 | [`room-office-ergonomics`](./skills/room-office-ergonomics/SKILL.md) | `spatial`, `locale` | — | `OFF-01/02` desk (`>= 700 x 1200 mm`, `720–750 mm` H or `650–1250` sit-stand), `>= 900 mm` push-back (`1050–1200` with walkway/bookcase), perpendicular anti-glare window, `500 lx / 4000K / CRI >= 90` (`EN 12464-1`), `>= 750–800 mm` bookcase access. |
| 12 | [`room-hallway-dining-terrace`](./skills/room-hallway-dining-terrace/SKILL.md) | `spatial`, `locale` | — | `HALL-01` (`1500 x 1500 mm` entry landing, `240–350 mm` shoe cabinets), `DIN-01/02` (`600 x 400 mm`/person, bare tables, chairs `adjacentToHandle` `gapMm: -100..20` tuck `<= 180 mm` + `faceHandle` `dot >= 0.50` + `>= 450 mm` back clearance, pendant `700–850 mm` above top), `TER-01` (`>= 900 mm` patio path, `IP65` lights). |

### Specialized Skills (`specialized` — 13 Refactored + 3 New above = 16 Total)

| # | Skill Slug (`name`) | `spatio-context` | `references/*.md` | Scope & Key Rules |
|---|---|---|---|---|
| 13 | [`interior-ergonomics-layout`](./skills/interior-ergonomics-layout/SKILL.md) | `spatial` | [`violation-codes-matrix.md`](./skills/interior-ergonomics-layout/references/violation-codes-matrix.md) | Multi-room validation (`spatio_validate_layout`), semantic anchors (`alignToWall`, `faceRoomInterior`, `nearOpeningHandle`, `adjacentToHandle`, `faceHandle`/`facePoint`), and deterministic repair matrix for all **22 `ViolationCode`s**. |
| 14 | [`furniture-and-surface-staging`](./skills/furniture-and-surface-staging/SKILL.md) | `rooms`, `scene3d` | [`semantic-placement-examples.md`](./skills/furniture-and-surface-staging/references/semantic-placement-examples.md) | `spatio_library_search` (`worldZone` lock, `similarToId`, `matchDimensions`), `spatio_place_asset`, `spatio_move_asset`, `spatio_replace_asset`, `spatio_delete_entities`, `SPATIO-STAGE-01` (`spatio_surface_resolve`, `autoSurface: true`, `spatio_surface_drop`). |
| 15 | [`floorplan-bim-modeling`](./skills/floorplan-bim-modeling/SKILL.md) | `rooms`, `scene3d` | [`bim-syntax-reference.md`](./skills/floorplan-bim-modeling/references/bim-syntax-reference.md) | 2D CAD (`line`, `pline`, `circle`, `rect`, `arc`, `text`, `dim*`, `spatio.autodim`), closed CCW `spatio_draw_walls` (`240–380 mm` ext, `100–140 mm` int, `>= 2500 mm` H), `spatio_edit_wall`, `spatio.room`, `spatio.room_separator`, `spatio.zone`, `spatio_create_floor/stairs/roof/balcony/railing`. |
| 16 | [`openings-and-collisions`](./skills/openings-and-collisions/SKILL.md) | `rooms`, `scene3d` | — | `spatio_place_opening` (`door*`, `window*`, `door_balcony`, `window_hs`, `arch`, `wall_niche`), WT 2026 `OzN § 92` doors (`>= 900 mm` clear, `<= 20 mm` threshold, `>= 500 mm` latch), window sill rules (`>= 950–1050 mm` kitchen counter), `>= 150 mm` corner clearances, swing-arc check (`SPATIO-CIRC-02`). |
| 17 | [`dwg-audit`](./skills/dwg-audit/SKILL.md) | `rooms`, `scene3d` | — | Strictly read-only pre-render CAD audit (`DWG-AUD-01/02`): `spatio_inspect_drawing` (mm scale), `spatio_list_rooms` (`ZoneStamp > FloorPolygon > WallEnclosure > ManualBounds`), `spatio_find_text`, `spatio_query_entities`, `spatio_get_scene_3d`, inline `spatio_render_2d`. |
| 18 | [`drawing-edit-layers-qa`](./skills/drawing-edit-layers-qa/SKILL.md) | `rooms`, `scene3d` | — | Mutating CAD edits (`move`, `copy`, `rotate`, `scale`, `mirror`, `offset`, `trim`, `extend`, `fillet`, `chamfer`, `erase`), `spatio_manage_layers`, `spatio_undo`/`spatio_redo`, confirmation gate before bulk-destructive actions or disk writes. |
| 19 | [`materials-and-floor-finishes`](./skills/materials-and-floor-finishes/SKILL.md) | `rooms`, `wizard`, `scene3d` | — | `spatio_library_search(kind: "material")`, `spatio_floor_paint` (indoor/outdoor patterns & finishes), `spatio_wall_segment_set` (`finishKind`, `height` presets `standard|wc_120|walkin_210|balustrade_105`), `spatio_apply_wizard_step`. |
| 20 | [`material-pbr-tuning`](./skills/material-pbr-tuning/SKILL.md) | `wizard`, `scene3d` | — | 8-step Render Wizard (`PBR-WIZ-01`), `PBR-ALB-01` (`sRGB 215–235` white ceiling, `>= 22–32` darks), `PBR-RGH-01` roughness classes & metallic rules, `PBR-UV-01` real-mm tiling (`120–180 mm` planks, `600x600`/`600x1200` slabs). |
| 21 | [`interior-lighting`](./skills/interior-lighting/SKILL.md) | `rooms`, `lights` | — | GPU light-budget allocation (`LGT-BUD-01`: `MAX_LOCAL_LIGHTS_3D = 12`), exposure tuning (`LGT-EXP-01`: `AE_TARGET_MEDIAN = 0.40`, `±0.25–0.5 EV`), `spatio_adjust_lights`, `spatio_apply_wizard_step` (`7. Lampy`). |
| 22 | [`camera-framing`](./skills/camera-framing/SKILL.md) | `rooms`, `camera` | — | `InteriorCameraPreset` (`CornerWide`, `FrontElevation`, `OppositeCorner`, `EyeLevelCenter`), `1400–1600 mm` eye height, `CAM-2PT-01` (`|eye_mm[2] - target_mm[2]| <= 120 mm`), `CAM-FOV-01` (`42°–55°`, `58°–65°` compact, never `> 70°`), `CAM-CLR-01` (`>= 250–350 mm` wall clearance), `spatio_solve_camera`, `spatio_validate_camera`. |
| 23 | [`lighting-hdri-camera-render`](./skills/lighting-hdri-camera-render/SKILL.md) | `rooms`, `lights`, `camera`, `scene3d` | — | Unified pipeline combining `spatio_adjust_lights` (`point|spot|area|ies|led_strip`), `spatio_set_environment` (`envPreset`, `envHdriFile`, `toneMapping: agX|pbrNeutral|acesFilmic|linear`), camera framing, `spatio_capture_viewport_3d`, and `spatio_enqueue_render`. |
| 24 | [`photoreal-render-pass`](./skills/photoreal-render-pass/SKILL.md) | `camera`, `lights` | — | Local-first Path Tracer + Intel OIDN 2.3 anchor (`>= 8 spp` Desktop / `>= 4 spp` Web) -> `spatio_ai_postprocess_render` (`mode: "spatioCadCloud"`, `model: "auto"`) task routing (`draft`, `photoreal`, `refine`, `region_edit`, `cutout`, `moodboard_text`, `final_4k`, `final_8k`), **Strict Room Match**, **Strict Inventory Lock** (`fidelityStrength: 0.82–0.92`), HITL confirmation. |
| 25 | [`sculta-furniture-builder`](./skills/sculta-furniture-builder/SKILL.md) | `rooms`, `scene3d`, `spatial` | [`sculta-pipe-cheatsheet.md`](./skills/sculta-furniture-builder/references/sculta-pipe-cheatsheet.md) | Parametric 3D furniture & live `.glb` editing in **Sculta-Pipe** (`units("mm")`, `+Z` up, `-Y` front, `+Y` back, `assert grounded()/connected()/clearance()/swing_clear()/slide_clear()`, `load("source.glb", strict: false) | repair()`, `sculta_3d__inspect({ lint: true })`, `sculta_3d__render({ view: "quad", mode: "shaded"|"section" })`, in-memory `spatio_sculta_edit` / `spatio_import_custom_glb`). |

---

## 15 Progressive-Disclosure `references/*.md` Files

Load any Tier 2 reference on demand with `activate_skill(name="<skill-slug>", reference="<file>.md")`:

| # | Parent Skill | Reference File | Contents |
|---|---|---|---|
| 1 | `colorimetry-lrv-and-ies-lighting` | [`colorimetry-lrv-tables.md`](./skills/colorimetry-lrv-and-ies-lighting/references/colorimetry-lrv-tables.md) | Munsell/NCS palette notation, LRV bands, `ΔLRV >= 30` accessibility contrast, metamerism |
| 2 | `colorimetry-lrv-and-ies-lighting` | [`ies-en12464-lighting.md`](./skills/colorimetry-lrv-and-ies-lighting/references/ies-en12464-lighting.md) | IES & `EN 12464-1` lux/uniformity/UGR tables, 3-layer lumen formula, circadian CCT |
| 3 | `cultural-kitchen-profiles` | [`six-cultural-profiles.md`](./skills/cultural-kitchen-profiles/references/six-cultural-profiles.md) | Detailed specs for 6 cultural kitchen profiles & Kosher non-fabrication boundary |
| 4 | `floorplan-bim-modeling` | [`bim-syntax-reference.md`](./skills/floorplan-bim-modeling/references/bim-syntax-reference.md) | `spatio_execute` 2D/dim/BIM JSON schemas & `spatio_create_*` tools |
| 5 | `furniture-and-surface-staging` | [`semantic-placement-examples.md`](./skills/furniture-and-surface-staging/references/semantic-placement-examples.md) | Semantic placement JSON recipes (`nearOpeningHandle`, `adjacentToHandle`, `faceHandle`, `surface_snap`) |
| 6 | `interior-architecture-general` | [`phase-discipline-and-review.md`](./skills/interior-architecture-general/references/phase-discipline-and-review.md) | 6-phase workflow (`SPATIO-PHASE-01`), anchor tiers 0–3, 60-30-10 & adversarial QA |
| 7 | `interior-ergonomics-layout` | [`violation-codes-matrix.md`](./skills/interior-ergonomics-layout/references/violation-codes-matrix.md) | Full 22-row `ViolationCode` -> severity -> owner rule -> deterministic repair matrix |
| 8 | `interior-styles-taxonomy` | [`getty-aat-styles.md`](./skills/interior-styles-taxonomy/references/getty-aat-styles.md) | Getty AAT 10 canonical interior styles matrix & 70/20/10 mixing rules |
| 9 | `regional-standards-compliance` | [`electrical-and-wet-zones.md`](./skills/regional-standards-compliance/references/electrical-and-wet-zones.md) | Global world-zone voltage/frequency/plug matrix & `IEC 60364-7-701` / `NEC` wet zones |
| 10 | `regional-standards-compliance` | [`global-accessibility-norms.md`](./skills/regional-standards-compliance/references/global-accessibility-norms.md) | Cross-norm comparison: PL `WT 2026 (OzN § 92)`, DE `DIN 18040-2`, UK `Part M / BS 8300`, US `ADA 2010` |
| 11 | `regional-standards-compliance` | [`wt-2026-poland.md`](./skills/regional-standards-compliance/references/wt-2026-poland.md) | Polish WT 2026 (`Dz.U. 2026 poz. 1579`), `OzN § 92` (`WT26-OZN-01..05`, `WT26-HAB-01`), `AQ-0` / `PN-B-02151-3` (`WT26-AQ0-01..04`) |
| 12 | `room-bathroom-ergonomics` | [`bathroom-renovation-checklist.md`](./skills/room-bathroom-ergonomics/references/bathroom-renovation-checklist.md) | Plumbing rough-in order, `840–915 mm` grab-bar blocking, `DCOF >= 0.42` / `R10–R11`, 3-zone lighting & ventilation |
| 13 | `room-kitchen-ergonomics` | [`nkba-and-blum-system32.md`](./skills/room-kitchen-ergonomics/references/nkba-and-blum-system32.md) | NKBA metrics (`NKBA-01..16`), Blum DYNAMIC SPACE 5 zones, `System 32` / `DIN 68901` |
| 14 | `room-wardrobe-and-corridors` | [`wardrobe-and-corridor-systems.md`](./skills/room-wardrobe-and-corridors/references/wardrobe-and-corridor-systems.md) | `System 32` wardrobe component dimensions, walk-in archetypes, `80%` rule, corridor & turning geometry |
| 15 | `sculta-furniture-builder` | [`sculta-pipe-cheatsheet.md`](./skills/sculta-furniture-builder/references/sculta-pipe-cheatsheet.md) | Sculta-Pipe parametric template, `strict: false` `.glb` repair pattern, `sculta_3d__inspect` / `render` / `spatio_import_custom_glb` payloads |

---

## Core Engineering Standards & Workflows

### Polish WT 2026 (`Dz.U. 2026 poz. 1579`), `OzN § 92` & `AQ-0`
- **Accessible Housing (`OzN § 92`)**: Enable `accessibleMode: true` on `spatio_validate_layout` to enforce `1500 x 1500 mm` wheelchair turning circles (`AccessibleTurningCircle`), `>= 1200 mm` accessible corridors (`AccessibleCorridorWidth`), `>= 900 mm` clear door widths, `<= 20 mm` thresholds, `>= 500 mm` latch clearances, and `ΔLRV >= 30` visual contrast (`WT26-OZN-01..05`).
- **Room Heights & Acoustics**: Habitable room clear height `>= 2500 mm` (`WT26-HAB-01`) and `AQ-0` / `PN-B-02151-3` acoustic zoning (`WT26-AQ0-01..04`).
- **Global Norms**: Automatically adapts to `<user_locale>` and `worldZone` across EU `DIN 18040-2`, UK `Part M / BS 8300`, US `ADA 2010` / `NEC` (`120V/60Hz` NEMA `A/B`, `GFCI`), `IEC 60364-7-701` wet zones `0/1/2`, `gcc` Type `G`, `jp` `100V` JIS, and `au_nz` Type `I`.

### NKBA, Blum DYNAMIC SPACE & `System 32` / `DIN 68901`
- Kitchens enforce `NKBA-01..16` clearances, **Blum DYNAMIC SPACE** 5-zone workflows (Consumables, Non-Consumables, Cleaning, Preparation, Cooking), `System 32` (`DIN 68901`) cabinet grid ergonomics, window-sill sink rules (`>= 850–1050 mm`), hood/tall-cabinet window protection, and work triangle geometry (`1200–2700 mm` legs, `<= 8000 mm` perimeter).
- Wardrobes apply `System 32` hanging (`600 mm` / `380–450 mm` pull-out) vs folded (`350–400 mm`) depths, `450–1675 mm` daily reach zone, and the `80%` capacity rule.

### Deterministic Ergonomics Validation (`spatio_validate_layout`)
Every layout passes through `spatio_validate_layout`, returning `{ valid, errorCount, warningCount, violations[], roomCoverage[], accessibleMode }` and checking **22 `ViolationCode`s** (such as `ItemOverlap`, `DoorSwingBlocked`, `CorridorPinch`, `AccessibleTurningCircle`, `AccessibleCorridorWidth`, `WindowBlockedByHood`, `WindowBlockedByTallCabinet`, `TvWindowGlare`, `WallClip`, `FloatingAsset`, `SpaceUtilizationOutOfRange`).

### Semantic Placement Anchors
Rather than brittle raw coordinates, assets bind to architecture and sibling furniture using semantic parameters:
- `alignToWall` & `faceRoomInterior` for perimeter units, headboards, sofas, and wardrobes
- `nearOpeningHandle` for under-window sinks, perpendicular anti-glare desks, and terrace-facing seating
- `adjacentToHandle` (`adjacentSide`, `gapMm`, `lateralOffsetMm`, `matchAnchorAngle`) for dishwashers, nightstands, coffee tables, and tucked dining chairs
- `faceHandle` / `facePoint` for TV-sofa, dining chair-table, and conversation groupings

### Cultural Kitchen Profiles & Kosher Exclusion
`cultural-kitchen-profiles` covers 6 distinct architectural traditions (Asian Wet/Dry, Gulf Show/Dirty/Majlis, Japanese LDK, Indian Vastu Shastra, Nordic, Mediterranean) while enforcing an explicit non-fabrication boundary: Kosher (*koszerna*) halachic dual-zone kitchens are excluded and must never be fabricated from heuristics.

### Colorimetry, LRV, IES `EN 12464-1` & Getty AAT Styles
- `colorimetry-lrv-and-ies-lighting` pairs Munsell/NCS notation, `60-30-10` surface ratios, `ΔLRV >= 30` contrast, and metamerism checks with `EN 12464-1` illuminance (`500 lx` office desks, `U0 >= 0.60`, `UGR <= 19`, `CRI >= 90`, `ΔCCT <= 200K`) inside the GPU light budget (`MAX_LOCAL_LIGHTS_3D = 12`).
- `interior-styles-taxonomy` maps **Getty AAT's 10 canonical interior styles** and `70/20/10` mixing rules directly to SpatioCAD catalog searches and material/wizard tools.

### Sculta-Pipe Parametric 3D & `.glb` Repair
`sculta-furniture-builder` builds or modifies parametric 3D furniture in **Sculta-Pipe** (`units("mm")`, `+Z` up, `-Y` front / `+Y` back, `assert grounded()/connected()/clearance()/swing_clear()/slide_clear()`), repairs existing `.glb` assets via `load("source.glb", strict: false) | repair()`, verifies geometry with `sculta_3d__inspect({ lint: true })` and `sculta_3d__render({ view: "quad" })`, and hot-swaps assets in-memory via `spatio_sculta_edit` or `spatio_import_custom_glb`.

### AI Inventory Lock & Photoreal Rendering
`photoreal-render-pass` always renders a physically accurate local Path Tracer + Intel OIDN 2.3 anchor first, then routes optional `spatio_ai_postprocess_render` / Cloud AI refinement with **Strict Room Match** and **Strict Inventory Lock** (`fidelityStrength: 0.82–0.92`), guaranteeing zero hallucinated furniture, openings, or fixtures.

---

## License

All skill specifications in this repository are licensed under the **Apache License 2.0** — see [`LICENSE`](./LICENSE) for details.
