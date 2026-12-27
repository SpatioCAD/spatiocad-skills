# Getty AAT 10 Canonical Interior Styles Matrix

Reference for `interior-styles-taxonomy`.

| Style (Getty AAT) | Legs & Silhouette | Materials & Palette (Munsell / LRV) | Lighting & `spatio_*` Mapping | Avoid |
|---|---|---|---|---|
| **1. Mid-Century Modern** | Tapered dowel/hairpin/tulip; low horizontal curves | Walnut, teak, leather, brass; `10YR 9/1`, walnut `7.5YR 3/4`, mustard `2.5Y 7/10`, teal `5BG 5/8` | `2700–3000K` brass/opal pendants; `spatio_floor_paint(finish: "oak", pattern: "panele")` | Ornate carving, heavy drapes, `5000K` LEDs |
| **2. Scandinavian** | Splayed blonde oak/ash; airy rounded craft | Ash, oak, bouclé, linen; `N 9.5/` (`LRV 80`), `10YR 8/4`, black `N 1/` | Multi-point `2700K` + bare daylight windows; `spatio_floor_paint(pattern: "jodelka_klasyczna", finish: "oak")` | Dark mahogany, valances, single overhead |
| **3. Japandi** | Low plinth/sled; calm asymmetric *Ma* | Oak/hinoki, travertine, ceramic, paper; `5Y 9/2`, `N 3/`, `5GY 6/2` sage | Diffused paper lanterns `2700K`; `spatio_wall_segment_set(finishKind: "lamele"\|"microcement")` | Gloss chrome, neon, clutter (`> 45%`) |
| **4. Minimalist** | Concealed plinth/cantilever; handleless monolith | Microcement, limestone, matte lacquer (`r=0.75`); `N 9/`–`N 5/` (`sRGB 215–235`) | Concealed `led_strip` coves `3000K`; `spatio_floor_paint(pattern: "mikrocement")` | Exposed pulls, patterned wallpaper, `> 2` textures |
| **5. Art Deco** | Fluted/stepped ziggurat; symmetrical geometry | Lacquered walnut, Calacatta, velvet, brass; emerald `5G 3/6`, obsidian, gold | Frosted sconces + chandeliers `2700–3000K`; `spatio_floor_paint(finish: "cal")` | Rustic distressed pine, exposed conduit |
| **6. Industrial** | Steel tube/flat bar; boxy exposed frame | Steel, reclaimed wood, brick, concrete (`cg`); `N 5/`, rust `10R 4/8`, `N 2/` | Factory pendants + warm `2700K`; `spatio_wall_segment_set(finishKind: "brick")` | All-hard surfaces w/o rugs or plants |
| **7. Contemporary** | Slim inset metal/block; curved seating + crisp storage | Smoked oak, bouclé, travertine, bronze; `10YR 8/2` (`LRV 60`), taupe | Track `downlight_30` + floor lamp `3000K`; `spatio_apply_wizard_step` | Matchy sets, `255` clinical white |
| **8. Traditional** | Turned/cabriole; paneled symmetry | Oak, walnut, wool rug, brass, linen; `2.5Y 9/2`, navy `5PB 3/6`, sage | Symmetrical table lamps + chandelier `2700K`; `spatio_wall_segment_set(finishKind: "wallpaper")` | Frameless acrylic, raw concrete |
| **9. Maximalist** | Mixed turned/brass/lacquer; layered eclectic hierarchy | Velvet, lacquer, mixed patterns (`<= 3–4`), art; jewel tones + `N 1.5/` | Gallery spots + warm lamps `2700K` | Unanchored chaos, identical pattern scales |
| **10. Mediterranean** | Turned timber/iron; `arch` niches, indoor-outdoor | Terracotta, limestone, zellige, linen; `2.5YR 5/6`, `10YR 9/2`, olive | Warm iron/linen `2700K` + shaded daylight; `spatio_place_opening(kind: "arch"\|"door_balcony")` | High-gloss synthetic laminate, cold gray |

**Mixing (70/20/10)**: Pair Mid-Century+Scandinavian, Japandi+Minimalist, Industrial+Mid-Century, Traditional+Contemporary; avoid Maximalist+Minimalist or Industrial+Coastal.
