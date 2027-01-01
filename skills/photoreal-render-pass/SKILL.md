---
name: photoreal-render-pass
description: "Local Path Tracer + OIDN 2.3 first, Cloudflare AI task routing (draft, photoreal, refine, region_edit, cutout, moodboard_text, final_4k/8k), Inventory Lock, HITL. (fotorealizm, path tracer, 4K)"
license: Apache-2.0
allowed-tools:
  - spatio_list_rooms
  - spatio_validate_camera
  - spatio_get_scene_3d
  - spatio_capture_viewport_3d
  - spatio_adjust_lights
  - spatio_set_environment
  - spatio_enqueue_render
  - spatio_get_render_job_status
  - spatio_ai_postprocess_render
spatio-context:
  - camera
  - lights
skill-tier: specialized
---

# Photoreal Render Pass & Cloudflare AI Refinement (SSOT)

## 1. Local-First Anchor

1. `spatio_list_rooms` -> exact `roomId`/`roomName`; `spatio_validate_camera` -> `is_valid == true`, `wall_occluded == false`.
2. `spatio_get_scene_3d` -> local lights `<= 12` (`LGT-BUD-01`), IBL active.
3. `spatio_enqueue_render` -> **`>= 8 spp` Desktop / `>= 4 spp` Web** (or `Done`) Path Tracer + OIDN 2.3 anchor.

## 2. Cloudflare AI Routing (`spatio_ai_postprocess_render`, `mode: "spatioCadCloud"`, `model: "auto"`)

- `draft`: `@cf/black-forest-labs/flux-2-klein-4b` (ZDR, fast 1K/2K check).
- `photoreal`: `google/nano-banana-2.1` (ZDR, CAD-preserving photorealism).
- `refine`: `google/nano-banana-3` (`nano-banana-2.1` ZDR; PL/EN edits, `<= 14` refs).
- `region_edit`: `black-forest-labs/flux-3-image-klein` (`@cf/black-forest-labs/flux-2-klein-9b` ZDR).
- `cutout` / `moodboard_text`: `google/nano-banana-3` (`@cf/leonardo/lucid-origin` ZDR text; cutout non-ZDR RGBA).
- `final_4k` / `final_8k`: `google/nano-banana-3` (`nano-banana-2.1` 4K ZDR; 8K non-ZDR).

## 3. Strict Inventory Lock & HITL

Preserve **ONLY** walls, openings, mirrors, lamps, and furniture in the anchor (zero hallucinated additions). Pass `sourceJobId` or `sourceResultId` (`fidelityStrength: 0.82–0.92`) and summarize `task`, `model`, `imageSize`, `editInstructions` for HITL approval.

## 4. External Edge MCP Photoreal Tools

- External agents connected to `https://mcp.spatiocad.com/mcp` (`npx -y @spatiocad/mcp`) can call `list_ai_image_models`, `generate_photoreal_image`, and `refine_photoreal_image`, and read the full Edge MCP photoreal guide at resource URI `spatiocad://skills/photoreal-render`.

## References

- Light budget (`<= 12`): see `interior-lighting`; camera framing: see `camera-framing`.
