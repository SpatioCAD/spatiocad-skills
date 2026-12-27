---
name: regional-standards-compliance
description: "WT 2026 (Dz.U. 2026 poz. 1579, OzN § 92, AQ-0, PN-B-02151-3), 230V/120V/100V Schuko/NEMA, IP44/GFCI, metric/imperial. (normy, wt2026, akustyka, dostepnosc, napiecie, gniazdko)"
license: Apache-2.0
spatio-context:
  - locale
  - spatial
skill-tier: core_foundation
---

# Regional Standards, WT 2026 & Electrical Compliance (SSOT)

Enforce `<user_locale>` / `[SpatioContext:locale]` in catalog search, placement, and validation.

## 1. Locale & Electrical (`REG-LOCALE-01`, `REG-ELEC-01`, `REG-WET-01`)

- Lock `spatio_library_search(source: "both")` to `country_iso2` and `world_zone`; never mix `120V` NEMA into `230V` EU/UK/GCC/AU rooms or vice versa (`RegionalIncompatibility`).
- `eu`/`nordics`/`eastern_eu` `230V/50Hz` Schuko (`IP44` + RCD); `uk`/`gcc` `230V` Type `G`; `us_na` `120V/60Hz` NEMA (`GFCI <= 1800 mm`); `jp` `100V` JIS; `au_nz` `230V` Type `I`. Keep outlets `> 600 mm` from tub/shower.

## 2. Polish WT 2026 (`Dz.U. 2026 poz. 1579`, `OzN § 92`, `AQ-0`) & Modules

- **`WT26-OZN`**: `>= 1500×1500 mm` turning circle (`accessibleMode: true`); doors `>= 900` (`<= 20` threshold, `>= 500` latch); corridors `>= 1200` (`1500` pass); WC transfer `>= 900`, level shower `>= 900×900`, `840–915` blocking; `ΔLRV >= 30`.
- **`WT26-AQ0` (`PN-B-02151-3`)**: Party walls `R'A1 >= 50–52 dB`, slabs `L'nT,w <= 53–55 dB`, bed-living `>= 35–40`, bath `>= 38–42 dB`, night noise `<= 25–30 dB(A)`, staggered outlets.
- **`REG-MOUNT/MOD`**: Outlets `300 mm` EU (`300–450` US), switches `1050–1100`, ceiling `>= 2500` EU (`>= 2134` US); EU `300–900 mm` (`600` D, `850–900` H) vs US `12"–36"` (`24"` D, `36"` H).

## References

- `activate_skill(name="regional-standards-compliance", reference="wt-2026-poland.md")`
- `activate_skill(name="regional-standards-compliance", reference="electrical-and-wet-zones.md")`
- `activate_skill(name="regional-standards-compliance", reference="global-accessibility-norms.md")`
