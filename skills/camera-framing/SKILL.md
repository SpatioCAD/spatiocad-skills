---
name: camera-framing
description: "Interior camera placement, wall-occlusion validation, InteriorCameraPreset selection, and 2-point framing via spatio_validate_camera & spatio_solve_camera. (kamera, ujecie, kadrowanie, perspektywa dwupunktowa, camera framing)"
license: Apache-2.0
allowed-tools:
  - spatio_list_rooms
  - spatio_get_scene_3d
  - spatio_validate_camera
  - spatio_solve_camera
  - spatio_capture_viewport_3d
spatio-context:
  - rooms
  - camera
skill-tier: specialized
---

# Interior Camera Framing in SpatioCAD (SSOT)

Position, validate, and refine interior cameras without wall clipping or perspective distortion.

## 1. Inspect, Solve & Validate

1. Inspect `spatio_list_rooms`, `spatio_get_scene_3d`, `spatio_validate_camera`, and `spatio_capture_viewport_3d`.
2. **Presets**: `CornerWide` (`naroznik`), `FrontElevation` (`elewacja`), `OppositeCorner` (`przeciwlegly`), `EyeLevelCenter` (`centrum`).
3. **Composition Rules**:
   - **Eye Height**: `1400–1600 mm` hero (`1150–1350 mm` intimate vignettes).
   - **2-Point Plumb (`CAM-2PT-01`)**: **`|eye_mm[2] - target_mm[2]| <= 120 mm`**.
   - **FOV (`CAM-FOV-01`)**: **`42°–55°`** std (`58°–65°` compact bath/corridor; never `> 70°`).
   - **Wall Clearance (`CAM-CLR-01`)**: **`min_wall_clearance_mm >= 250–350 mm`**.
4. Run `spatio_solve_camera`, confirm `spatio_validate_camera` (`is_valid == true`, `wall_occluded == false`), and verify via `spatio_capture_viewport_3d`.

## References

- Combined HDRI, lighting & render pipeline: see `lighting-hdri-camera-render`.
- Path tracer & cloud AI render handoff: see `photoreal-render-pass`.
