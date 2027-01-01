---
name: lighting-hdri-camera-render
description: "IES/LED/area lights (spatio_adjust_lights), HDRI sky & toneMapping (spatio_set_environment), 2-point cameras, viewports, path-traced renders. (IES, HDRI, toneMapping, ekspozycja, kamera, render)"
license: Apache-2.0
allowed-tools:
  - spatio_list_rooms
  - spatio_get_scene_3d
  - spatio_adjust_lights
  - spatio_set_environment
  - spatio_validate_camera
  - spatio_solve_camera
  - spatio_set_camera
  - spatio_view_mode
  - spatio_capture_viewport_3d
  - spatio_enqueue_render
  - spatio_get_render_job_status
  - spatio_ai_postprocess_render
  - spatio_undo
  - spatio_redo
spatio-context:
  - rooms
  - lights
  - camera
  - scene3d
skill-tier: specialized
---

# Lighting, HDRI, Camera & Progressive Render

Cite `interior-lighting` (`LGT-BUD-01` `<= 12` lights, `LGT-EXP-01` `AE_TARGET_MEDIAN = 0.46`), `colorimetry-lrv-and-ies-lighting` (`IES-*`), and `camera-framing` (`CAM-*`).

## 1. Local Lights (`spatio_adjust_lights`) & HDRI (`spatio_set_environment`)

- List first (`action: "list"`, `spatio_get_scene_3d`). `kind`: `point|spot|area|ies|led_strip`. Params: `posMm`, `dirXyz`, `iesProfile` (`none`, `sconce_up_down`, `downlight_24|30|45|60`, `wall_washer`), `areaSizeMm`, `colorTempK`/`colorRgb`, `intensity` (`0.05–4.0`), `radiusMm` (`500–15000`). Prefer `update`/`remove` over `clear`.
- `spatio_set_environment`: `envPreset` (`studioSoft|studioContrast|overcast|warehouse|night|sunset`), `envHdriFile` (`03_HDRI_Skies`), `envRotationDeg`, `envIntensity`, `exposureEv` (`±0.25–0.5`), `toneMapping` (`agX|pbrNeutral|acesFilmic|linear`).

## 2. Camera, Viewport & Render

- Frame via `spatio_solve_camera` or `spatio_set_camera` (`mode: "render"`, `twoPoint: true`, `CAM-2PT-01`, `CAM-FOV-01`, `CAM-CLR-01`) + `spatio_validate_camera`.
- Use `spatio_view_mode` (`2d|3d|render`), `spatio_capture_viewport_3d` (`draft|balanced|high`), `spatio_enqueue_render` (`720p|1080p|1440p`, `preview|high|production|infinite`, confirmation-gated), `spatio_get_render_job_status`.

## References

- `interior-lighting`, `camera-framing`, `photoreal-render-pass`, `activate_skill(name="colorimetry-lrv-and-ies-lighting", reference="ies-en12464-lighting.md")`.
