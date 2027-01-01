---
name: openings-and-collisions
description: "Doors, windows, HS sliders, arches, niches: jamb clearances, WT 2026 OzN door width, swing collision checks. (drzwi, okno, balkonowe, hs, luk, wneka, otwor, swing)"
license: Apache-2.0
allowed-tools:
  - spatio_list_rooms
  - spatio_get_scene_3d
  - spatio_inspect_drawing
  - spatio_query_entities
  - spatio_place_opening
  - spatio_edit_wall
  - spatio_view_mode
  - spatio_undo
  - spatio_redo
spatio-context:
  - rooms
  - scene3d
skill-tier: specialized
---

# Openings & Collision Checks in SpatioCAD

## 1. Inspect & Place (`spatio_place_opening`)

1. Inspect `spatio_get_scene_3d(compact: true)` and `spatio_query_entities` for host wall handles, thickness, height, and nearby furniture.
2. Call `spatio_place_opening`: `kind` (`door|door_entrance|door_double|door_sliding|door_barn|door_portal|open_passage|window|door_balcony|balcony_door|window_hs|arch|wall_niche`, where `balcony_door` normalizes to `door_balcony` on `PROJEKT_ARCHITEKTURA_OKNA`), `action` (`update|move|reposition|flip`), `point` `[x, y]` mm, `width` (`300–6000`), `height` (`300–5000`), `sillHeight` (`0–3500`), `swingLeft`/`swingInward`, or `swing` string (`"left"`, `"right"`, `"inward"`, `"outward"`, `"left_inward"`, `"left_outward"`, `"right_inward"`, `"right_outward"`, `"lewe"`, `"prawe"`, `"do_wewnatrz"`, `"na_zewnatrz"`).

## 2. Sizing & 4 Collision Rules (`mm`)

- **Doors**: Interior `800–900 × 2050–2100`, entrance `900–1000` (`sill 0`); accessible (`WT26-OZN-02`) clear **`>= 900 mm`**, threshold **`<= 20 mm`**, latch **`>= 500 mm`**.
- **Windows / Niches**: Std `sill 850–900, H 1400–1500`; kitchen counter **`sill >= 950–1050`**; bath `1200–1400`; balcony/HS `sill 0, H 2300–2450, W 1800–3600`; `wall_niche` depth `<= wall_thickness - 40`.
- **Clearances**: `>= 150 mm` (`200+`) from corners; center-to-center `>= (w1+w2)/2 + 150`; `sillHeight + height <= wall_height - 150`; keep `swingInward` arc clear (`SPATIO-CIRC-02`).

## References

- `activate_skill(name="regional-standards-compliance", reference="wt-2026-poland.md")`: `WT26-OZN-02`; `interior-architecture-general` (`SPATIO-CIRC-02`).
