# IES & EN 12464-1 Lighting Reference Tables

Reference for `colorimetry-lrv-and-ies-lighting` (`IES-*`). Pair with `interior-lighting` and `lighting-hdri-camera-render` when configuring `spatio_adjust_lights` and `spatio_set_environment`.

## 1. Illuminance (`lux`), Uniformity & Quality Targets

| Space / Task | Ambient (`lx`) | Task / Plane (`lx`) | Recommended CCT (`K`) | Min `CRI` | Notes |
|---|---|---|---|---|---|
| **Living / Lounge** | `150–300 lx` | `300–500 lx` (reading) | `2700–3000K` | `>= 90` | Layered floor/table lamps + cove/wall wash |
| **Kitchen General & Prep** | `200–300 lx` | **`300–750 lx`** (counter) | `3000–4000K` | `>= 90` | Continuous under-cabinet `led_strip` avoids body shadow |
| **Dining Room** | `100–200 lx` | `250–350 lx` (tabletop) | `2700–3000K` | `>= 90` | Dimmable pendant `700–850 mm` above top |
| **Bathroom Vanity** | `150–200 lx` | **`300–500 lx`** (vertical face) | `3000–4000K` | `>= 90` | Vertical sconces at mirror eye level (`1650–1850 mm`) |
| **Home Office (`EN 12464-1`)** | `300 lx` | **`500 lx`** (desk plane) | `4000K` | `>= 90` | Uniformity `U0 >= 0.60` (`Max:Min < 3:1`), `UGR <= 19` |
| **Bedroom** | `50–150 lx` | `300–400 lx` (bedside) | `2700K` (`<= 3000K`) | `>= 90` | Avoid `> 3000K` blue light after evening |
| **Corridors & Stairs** | `50–100 lx` | `150 lx` (stair treads) | `2700–3000K` | `>= 80` | Grazing step/wall wash reveals riser edges cleanly |

## 2. Lumen Sizing & 3-Layer Budget

- **Lumen Formula**: `Total Lumens = (Area_m² × Target_Lux) / (CU × MF)`, where typical residential Utilization Factor `CU ≈ 0.55–0.75` and Maintenance Factor `MF ≈ 0.80`.
- **3-Layer Ratios (`IES-LAY-01`)**:
  - **Ambient (`60–70%`)**: Global sky/HDRI bounce + wide ceiling downlights (`downlight_45` / `downlight_60`) or linear cove (`led_strip`).
  - **Task (`2–3×` ambient)**: Kitchen under-cabinet `led_strip`, office desk lamp, dining pendant, vertical vanity sconces.
  - **Accent (`3–5×` ambient)**: Narrow spot (`10°–15°`) on artwork/sculpture, `wall_washer` (`50°–60°`) on textured stone/brick/lamele.
- **CCT Consistency**: Keep all simultaneously visible fixtures inside one open-plan zone within **`ΔCCT <= 200K`** (e.g., `2700K`–`2900K` or `3000K`–`3200K`) so walls do not split into competing yellow/blue patches.

## 3. Circadian Programming & SpatioCAD `MAX_LOCAL_LIGHTS_3D = 12`

- **Daytime Scene (`spatio_set_environment`)**: Cool sky IBL (`5500–6500K`), warm practicals dimmed (`2700–3000K`) for sculptural contrast.
- **Evening Scene**: Lower `envPreset` to `"night"` / `"sunset"` and tune local lights (`<= 12` total per scene) to `2700–3000K` with `AE_TARGET_MEDIAN = 0.46`.
