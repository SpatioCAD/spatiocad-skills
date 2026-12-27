---
name: interior-styles-taxonomy
description: "Getty AAT 10 canonical styles (Mid-Century, Scandinavian, Japandi, Minimalist, Art Deco, Industrial, Contemporary, Traditional, Maximalist, Mediterranean) mapped to SpatioCAD. (Getty AAT, styl, skandynawski, japandi, minimalizm, art deco, industrialny)"
license: Apache-2.0
spatio-context:
  - rooms
  - wizard
  - locale
skill-tier: specialized
---

# Interior Styles Taxonomy (Getty AAT — SSOT)

Controlled **Getty AAT** style vocabulary mapped to `spatio_library_search`, `spatio_floor_paint`, `spatio_wall_segment_set`, and `spatio_apply_wizard_step`.

## 1. Ten Canonical Styles (70% Primary / 20% Secondary / 10% Accent)

1. **Mid-Century Modern**: Tapered dowel/hairpin legs, low curves, walnut/teak/leather/brass, mustard/teal/olive (`2700–3000K`).
2. **Scandinavian**: Splayed blonde oak/ash, matte `LRV 70+` white + wool/linen, `2700–3000K` *hygge*, bare windows.
3. **Japandi**: Low plinths, *wabi-sabi* oak/travertine/paper + *Ma* negative space, cream/charcoal/sage (`2700K`).
4. **Minimalist**: Concealed plinths, handleless planes, microcement/limestone/matte lacquer, `led_strip` coves (`3000K`).
5. **Art Deco**: Fluted/stepped forms, walnut + Calacatta + velvet + brass, jewel tones, frosted sconces.
6. **Industrial**: Blackened steel, boxy scale, reclaimed wood + brick + concrete (`cg`), factory pendants (`2700K`) + rugs/plants.
7. **Contemporary**: Curved upholstery + crisp storage, smoked oak + stone + bronze, `60-30-10` neutrals (`sRGB 215–235`).
8. **Traditional**: Turned/cabriole legs, paneled millwork, oak/mahogany + linen + brass, symmetrical lamps (`2700K`).
9. **Maximalist**: Eclectic curated hierarchy, jewel velvet/lacquer, `<= 3–4` varied-scale patterns anchored by black/neutrals.
10. **Mediterranean**: Turned wood/iron, `arch` niches, terracotta/limestone/zellige, linen, terrace flow.

## References

- `activate_skill(name="interior-styles-taxonomy", reference="getty-aat-styles.md")`: Full 10-style matrix (legs, silhouette, materials, Munsell/LRV, lighting, avoid-lists).
