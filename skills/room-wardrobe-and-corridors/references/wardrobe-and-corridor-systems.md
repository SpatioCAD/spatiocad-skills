# Wardrobe, Walk-In Closet & Corridor Systems Reference

Reference for `room-wardrobe-and-corridors`. Grounded in `System 32` / `DIN 68901`, NAPO storage zoning, and Polish `WT 2026 OzN § 92` / `DIN 18040` / `ADA` corridor dimensions.

## 1. `System 32` Wardrobe & Closet Component Dimensions

| Component | Recommended Depth (`mm`) | Width / Span (`mm`) | Height / Spacing (`mm`) | Notes |
|---|---|---|---|---|
| **Standard Hanging (`WARD-DEPTH-01`)** | `600 mm` (`550 mm` min w/o doors) | `600–1000 mm` per bay | `1000 / 2000 mm` double rod; `1500–1700 mm` coat drop | Rods `300 mm` from back wall; max `1000 mm` unsupported rod span |
| **Shallow Pull-Out Hanging** | `380–450 mm` | `450–600 mm` | `1050–1700 mm` | Front-facing pull-out rail when hallway depth `< 550 mm` |
| **Folded Shelves & Drawers** | `350–400 mm` (`450–500 mm` drawers) | `450 / 600 / 800 / 900 mm` | `256–320 mm` shelf pitch (`8 × 32 mm` / `10 × 32 mm`) | Full-extension drawers up to `1300 mm` AFF; open shelves above |
| **Shoe Storage** | `350 mm` (angled `300–350 mm`) | `600–900 mm` | `160–192 mm` flats/sneakers; `384–448 mm` tall boots | Ventilated bottom plinth or slotted shelves |
| **Sliding Track Allowance** | `+90–100 mm` front of carcass | `700–1200 mm` per leaf | Floor-to-ceiling or `2400–2600 mm` | Saves door-swing space in narrow corridors/bedrooms |

## 2. Walk-In Closet Layout Archetypes (`WARD-AISLE-01`)

| Archetype | Minimum Room Width (`mm`) | Clear Center Aisle (`mm`) | Configuration |
|---|---|---|---|
| **Single-Wall Reach-In / Galley** | `1500–1600 mm` | `900–1000 mm` | `600 mm` hanging run + `900–1000 mm` dressing/door aisle |
| **Two-Wall Parallel Walk-In** | `2100–2300 mm` | `900–1100 mm` (`1200 mm` 2-person) | `600 mm` hanging one wall + `400–600 mm` opposite |
| **Accessible Walk-In (`OzN § 92`)** | `2700 mm` (or `2100 mm` single-wall) | **`>= 1500 × 1500 mm` turning circle** | Lower rod at `1200–1400 mm` AFF; `>= 900 mm` clear pocket/out-swing door |
| **Center Island Walk-In** | `>= 3600–4000 mm` | `>= 900 mm` perimeter all 4 sides | Island `900 × 600` to `1500 × 800 mm`, height `850–900 mm` |

## 3. Access Height Zoning & `80%` Rule (`WARD-HEIGHT-01`, `WARD-CAP-01`)

- **Daily Reach (`450–1675 mm` AFF)**: Everyday shirts, trousers, underwear/sock drawers (`700–1200 mm`), shoes (`150–700 mm`).
- **Weekly Reach (`150–450 mm` & `1675–2050 mm` AFF)**: Suitcases, gym bags, folded knits, infrequently worn jackets.
- **Seasonal / Top Mezzanine (`> 2050 mm` AFF)**: Vacuum-sealed bedding, winter coats, luggage (`depth 500–600 mm`).
- **Expansion Margin**: Plan `20%` open rod/shelf capacity (`80%` initial fill) so shared households never create floor overflow blocking circulation.

## 4. Corridor & Passage Geometry (`CORR-01`)

- **Primary Accessible Corridor**: **`>= 1200 mm`** clear width between finished wall faces/handles (`>= 1500 mm` at passing bays, elevator lobbies, or `90°` wheelchair turns).
- **Turning Circle Clearance**: Ensure a **`1500 × 1500 mm`** unobstructed circle at front entry landing, corridor intersections, and accessible room thresholds (`spatio_validate_layout` with `accessibleMode: true`).
- **Door Swing & Wall Storage**: Keep hinged wardrobe doors and entry doors out of each other's `clearanceZoneMm` (`DoorSwingBlocked`); along `1200 mm` corridors, restrict storage to `<= 350 mm` slim shoe cabinets only where corridor remains `>= 1200 mm` clear (otherwise recess wardrobe into niche).
