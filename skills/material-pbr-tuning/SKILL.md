---
name: material-pbr-tuning
description: "PBR calibration (sRGB 215-235 albedo ceiling, roughness classes, metallic, mm UV scale) and 8-step Render Wizard. (PBR, albedo, roughness, UV, kreator, wizard, fronty, blaty)"
license: Apache-2.0
allowed-tools:
  - spatio_get_wizard_state
  - spatio_get_scene_3d
  - spatio_list_rooms
  - spatio_capture_viewport_3d
  - spatio_apply_wizard_step
  - spatio_query_entities
spatio-context:
  - wizard
  - scene3d
skill-tier: specialized
---

# Material PBR Tuning & 8-Step Wizard (SSOT)

## 1. 8-Step Wizard (`PBR-WIZ-01`)

Inspect `spatio_get_wizard_state` (`1. flooring`, `2. furniture`, `3. cabinetFronts`, `4. countertops`, `5. faucets`, `6. mirrors`, `7. lamps`, `8. tiles`), cross-check `spatio_get_scene_3d`, `spatio_list_rooms`, `spatio_query_entities` (`WallTileZone`), and `spatio_capture_viewport_3d`, then apply via `spatio_apply_wizard_step` (HITL-approved).

## 2. PBR Calibration (`PBR-ALB-01`, `PBR-RGH-01`, `PBR-UV-01`)

- **Albedo**: Bright whites **`sRGB 215–235`** (`LRV 75–85`), darks **`>= sRGB 22–32`**.
- **Roughness**: Matte paint `0.72–0.90`; satin lacquer `0.25–0.42`; oiled oak `0.38–0.58`; honed stone `0.30–0.45` vs polished `0.08–0.18`; brushed brass/steel `metallic 1.0, roughness 0.20–0.36` (chrome `0.05–0.12`); mirrors `metallic ~1.0, roughness <= 0.03`.
- **UV & Restraint**: Real-mm tiling (`120–180 mm` planks, `600×600`/`600×1200` slabs), max 1–2 hero textures/room (`SPATIO-PAL-01`), verify in `spatio_capture_viewport_3d`.

## References

- `activate_skill(name="colorimetry-lrv-and-ies-lighting", reference="colorimetry-lrv-tables.md")`: LRV (`ΔLRV >= 30`), Munsell/NCS & metamerism; see `materials-and-floor-finishes`.
