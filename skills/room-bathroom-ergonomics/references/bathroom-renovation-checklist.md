# Bathroom Renovation & Detailing Checklist

Reference for `room-bathroom-ergonomics`. Use before finalizing fixture relocations, waterproofing zones, tile specs, or ventilation in SpatioCAD.

## 1. Plumbing Rough-In Decision Order (`BATH-PLUMB-01`)

1. **Audit Existing Rough-Ins First**: Measure wall-to-centerline of WC drain (`305 mm` / `12"` standard US rough-in; `180–230 mm` wall-hung frame depth EU), supply lines, soil stack, and subfloor condition before moving fixtures.
2. **Three-Tier Cost & Disruption Order**:
   - **Keep in place (swap fixtures only)**: Lowest risk and cost; maintain drain geometry.
   - **Rotate `90°` on same drain**: Moderate cost; reroutes supply stops within same wall/chase.
   - **Relocate to a different wall**: High cost; requires floor/slab trenching (`>= 2%` slope for `40–50 mm` basin/shower waste, `1–2%` for `100–110 mm` WC branch).

## 2. Accessibility & Grab-Bar Blocking (`BATH-SAFE-01`)

- Install solid timber or plywood wall blocking between studs/framing at **`840–915 mm` (`33"–36"`)** AFF around WC (`>= 900 mm` lateral transfer side per `WT26-OZN-04`) and inside shower/tub walls before tiling.
- Keep level-access shower thresholds **`<= 20 mm`** (`0 mm` flush linear drain preferred) with `1:50` (`2%`) floor pitch toward drain.

## 3. Tile, Grout & Slip Resistance (`BATH-TILE-01`)

- **Floor Slip Rating**: Require **`DCOF >= 0.42` wet** (ANSI A326.3) or **`R10` / `R11` (`Class B/C` barefoot)** for wet shower floors.
- **Format vs Slope**: Use smaller mosaic/tiles (`<= 100×100 mm`) or single-plane linear-drain cuts on sloped shower pans; larger porcelain slabs (`600×600` / `600×1200 mm`) require flat leveled substrates and `spatio_library_search(kind: "material")` real-mm UV scale.
- **Grout**: Prefer epoxy or modified polymer grout on shower floors (`>= 2 mm` joint) and avoid bright stark-white grout on floor zones.

## 4. 3-Zone Lighting & Ventilation (`BATH-VENT-01`)

- **Lighting (`300–500 lx` at face)**:
  - **Ambient**: `IP44` recessed ceiling downlight(s) outside Zone 0 (`3000K` evening / `4000K` morning, `CRI >= 90`).
  - **Vanity Task**: Vertical sconces flanking the mirror at eye level (`1650–1850 mm` AFF, `~700–900 mm` apart) eliminate under-eye shadows caused by single overhead downlights.
  - **Accent**: Low-wattage LED strip in shower niche or under floating vanity (`2700K`, `IP65` / `12V` SELV in wet zone).
- **Ventilation**: Exhaust fan minimum **`>= 50 CFM` (`85 m³/h`)** intermittent or **`>= 1 CFM/ft²`** (`80–110 CFM` recommended for steam-heavy showers; EU residential `50–70 m³/h` continuous/boost extract with `15–20 mm` door undercut).
