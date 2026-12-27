---
name: colorimetry-lrv-and-ies-lighting
description: "Munsell, NCS, LRV (ΔLRV 30+), metamerism, 60-30-10, 3-layer IES / EN 12464-1 lux, CRI 90+, CCT. (kontrast, kolorymetria, kolorymetrii, oswietlenie)"
license: Apache-2.0
spatio-context:
  - lights
  - wizard
  - scene3d
skill-tier: specialized
---

# Colorimetry, LRV & 3-Layer IES / EN 12464-1 Lighting (SSOT)

Pair with `interior-lighting` (`MAX_LOCAL_LIGHTS_3D = 12`) and `material-pbr-tuning` (`sRGB 215–235`).

## 1. Colorimetry, LRV & Contrast (`COL-*`)

- **Munsell / NCS**: `Hue Value/Chroma` (`10YR 8/2`) or `NCS S xxxx-XyyZ` (`S 0502-Y`).
- **LRV**: Ceilings `75–85` (`sRGB 215–235`); walls `55–75` (`40–60` accents); floors `20–45`.
- **Contrast & Metamerism**: **`ΔLRV >= 30`** on doors/frames, grab bars, stair nosings (`WT26-OZN-05`); check daylight (`5500–6500K`) vs evening (`2700–3000K`) in `spatio_capture_viewport_3d`; `60-30-10` balance.

## 2. 3-Layer IES / EN 12464-1 Lighting (`IES-*`)

- **Lux**: Living `150–300`; Dining `100–200`; Bed/Corridor `50–150`; Kitchen counters `300–750`; Office desk (`EN 12464-1`) **`500 lx`**; Bath vanity `300–500 lx` vertical.
- **Layers & Quality**: Ambient `60–70%`, Task `2–3×`, Accent `3–5×` (`10°–15°` / `50°–60°`). `Max:Min < 3:1`, **`CRI >= 90`**, intra-room **`ΔCCT <= 200K`**, `<= 3000K` evening bedrooms (`spatio_adjust_lights` `<= 12`).

## References

- `activate_skill(name="colorimetry-lrv-and-ies-lighting", reference="colorimetry-lrv-tables.md")`
- `activate_skill(name="colorimetry-lrv-and-ies-lighting", reference="ies-en12464-lighting.md")`
