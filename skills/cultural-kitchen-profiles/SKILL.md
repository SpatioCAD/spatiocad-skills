---
name: cultural-kitchen-profiles
description: "6 cultural profiles: Asian Wet/Dry, Gulf Show/Dirty/Majlis, Japanese LDK, Indian Vastu, Nordic, Mediterranean — plus Kosher exclusion. (wet kitchen, dry kitchen, majlis, dirty kitchen, ldk, vastu, nordic, mediterranean, srodziemnomorska, japonska, kosher)"
license: Apache-2.0
spatio-context:
  - spatial
  - locale
skill-tier: specialized
---

# Cultural Kitchen Layout Profiles (6 Profiles)

Pair with `room-kitchen-ergonomics` (`KIT-*`, `NKBA-*`, `BLUM-*`) and `regional-standards-compliance` (`REG-ELEC-01`).

## 1. Non-Fabrication Boundary (Kosher Exclusion)

- **EXPLICIT EXCLUSION — KOSHER KITCHENS**: Kosher halachic layouts (dual meat/dairy sinks, separate dishwashers/ovens, separation counters) are **excluded** from SpatioCAD's built-in profiles.
- On any **Kosher** (*koszerna*) request, state that halachic dual-zone layouts require separate authoritative halachic guidance and **must NOT be fabricated** from general heuristics; model only explicit user-provided specs.

## 2. Six Profiles

1. **Asian Wet / Dry**: Sealed high-CFM **Wet** cooking room (wok, floor drain, tile/stainless, sliding door) + open **Dry** island/pantry.
2. **Gulf Show / Dirty / Majlis**: Back-of-house **Dirty** service kitchen + **Show** island + buffer to **Majlis**.
3. **Japanese LDK**: `910/1820 mm` LDK volume, sightline peninsula, `hikido` sliding pantry, `washitsu` link (`100V`).
4. **Indian Vastu**: South-East (`Agni`) kitchen; cook faces **East**; sink **North-East** `>= 600–900 mm` from fire; storage **South/West**.
5. **Nordic**: `LRV >= 70` daylight walls, pale ash/birch, zero uppers on window walls, **Fika** island/table, `2700–3000K` (`CRI >= 90`).
6. **Mediterranean**: Central family table, terracotta/limestone/zellige, cross-ventilation & `>= 900 mm` flow to terrace (`door_balcony`/`window_hs`).

## References

- `activate_skill(name="cultural-kitchen-profiles", reference="six-cultural-profiles.md")`: Zoning, palettes, and Kosher exclusion boundary.
