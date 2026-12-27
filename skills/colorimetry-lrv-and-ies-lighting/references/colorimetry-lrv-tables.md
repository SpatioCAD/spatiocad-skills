# Colorimetry, Munsell/NCS & LRV Contrast Tables

Reference for `colorimetry-lrv-and-ies-lighting` (`COL-*`).

## 1. Munsell & NCS Architectural Palette Notation

- **Munsell (`Hue Value/Chroma`)**: Perceptually uniform across 10 major hues (`R, YR, Y, GY, G, BG, B, PB, P, RP`), `Value` `0` (black) to `10` (white), `Chroma` `0` (neutral `N`) to `14+`.
- **NCS (`S xxxx-XyyZ`)**: European architectural standard specifying Blackness (`xx`), Chromaticness (`xx`), and Hue (`Y, R, B, G` % mix).

| Architectural Role | Munsell Example | NCS Example | Approx. LRV | sRGB Range (PBR Safe) |
|---|---|---|---|---|
| **Warm Off-White Wall** | `10YR 9/1` / `5Y 9/2` | `S 0502-Y` / `S 0505-Y20R` | `76–82` | `222–235` (`#DEDEDE`–`#EBEBE3`) |
| **Matte Ceiling White** | `N 9.2/` | `S 0500-N` | `80–85` | `225–235` (`#E1E1E1`–`#EBEBEB`) |
| **Cashmere / Greige** | `10YR 7/2` | `S 2005-Y30R` | `45–55` | `180–200` |
| **Sage / Olive Accent** | `5GY 6/2` | `S 3010-G50Y` | `32–40` | `145–165` |
| **Warm Oak Timber** | `7.5YR 5/4` | `S 4020-Y30R` | `22–32` | `135–165` |
| **Charcoal / Anthracite** | `N 2.5/` | `S 8000-N` | `6–10` | `45–65` (never `< 25`) |

## 2. LRV (`Light Reflectance Value`) & `ΔLRV >= 30` Accessibility Contrast

- **Ceiling (`LRV 75–85`)**: Maximizes diffuse bounce without creating GI fireflies (`<= sRGB 235`).
- **Walls (`LRV 55–75`)**: Preserves perceived spaciousness in north-facing rooms; dark feature walls (`LRV 10–30`) require compensating task/wall-wash lighting (`IES-LAY-01`).
- **Floors (`LRV 20–45`)**: Grounding value contrast against walls (`ΔLRV >= 25–35`).
- **Accessibility Contrast (`ΔLRV >= 30`, `WT26-OZN-05`)**:
  - Light wall (`LRV 75`) + dark oak/anthracite door frame (`LRV 15–35`) -> `ΔLRV = 40–60` (Pass).
  - White sanitary wall (`LRV 78`) + brushed bronze/matte black grab bar (`LRV 8–28`) -> `ΔLRV = 50–70` (Pass).
  - Avoid white door on white wall (`ΔLRV < 10`) in `accessibleMode` projects.

## 3. Metamerism & Daylight Orientation Rules

- **North-facing rooms**: Receive cool (`6500K+`) indirect sky light—compensate with warmer wall undertones (`YR` / `Y` vs cool blue-grays) and `2700–3000K` practicals (`CRI >= 90`).
- **South-facing rooms**: Receive intense warm direct sun—neutralize glare with slightly cooler or muted low-chroma neutrals (`Chroma 1–3`) and matte roughness (`0.75–0.90`).
- **Color Constancy Traps**: High-chroma finishes adjacent to colored wood floors or green exteriors cast reflected tint onto white ceilings; inspect in `spatio_capture_viewport_3d` after `spatio_set_environment`.
