---
name: interior-lighting
description: "Interior lighting balance, MAX_LOCAL_LIGHTS_3D = 12 budget allocation, AE_TARGET_MEDIAN = 0.40 exposure tuning, and wizard lamps via spatio_adjust_lights. (oswietlenie wnetrza, swiatla, ekspozycja, IBL, lampy, interior lighting)"
license: Apache-2.0
allowed-tools:
  - spatio_list_rooms
  - spatio_get_scene_3d
  - spatio_get_wizard_state
  - spatio_capture_viewport_3d
  - spatio_adjust_lights
  - spatio_apply_wizard_step
spatio-context:
  - rooms
  - lights
skill-tier: specialized
---

# Interior Lighting & GPU Light-Budget Tuning (SSOT)

Balance SpatioCAD illumination within the GPU emitter budget. For IES / EN 12464-1 lux, CRI `>= 90`, and circadian CCT tables, see `colorimetry-lrv-and-ies-lighting`.

## 1. Discovery, Budget (`LGT-BUD-01`) & Exposure (`LGT-EXP-01`)

1. Inspect via `spatio_list_rooms`, `spatio_get_scene_3d`, `spatio_get_wizard_state` (`7. Lampy` / `lamps`), and `spatio_capture_viewport_3d`.
2. **`MAX_LOCAL_LIGHTS_3D = 12`**: Allocate `5–8` emitters to the active framed room + `1–2` fills in adjacent visible zones; consolidate downlight grids (`downlight_45`/`60`); layer 1 global sky/IBL + `2–4` key practicals + `3–5` task/accent lights (`IES-LAY-01`).
3. **`AE_TARGET_MEDIAN = 0.40`**: Keep `auto_exposure` enabled, tuning `exposure_ev` in `±0.25–0.5 EV` steps. Add missing luminaires via `spatio_apply_wizard_step`, adjust emitters via `spatio_adjust_lights`, and re-capture `spatio_capture_viewport_3d`.

## References

- `activate_skill(name="colorimetry-lrv-and-ies-lighting", reference="ies-en12464-lighting.md")`: EN 12464-1 / IES lux, `CRI >= 90`, `ΔCCT <= 200K`.
- Full HDRI/IES parameter schema: see `lighting-hdri-camera-render`.
