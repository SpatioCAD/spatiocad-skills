---
name: room-office-ergonomics
description: "Desk size, chair push-back clearance, perpendicular anti-glare window, 500 lx task light, bookcase access, outlets. (biuro, gabinet, biurko, fotel biurowy, regal, monitor, lampka, study)"
license: Apache-2.0
spatio-context:
  - spatial
  - locale
skill-tier: domain_room
---

# Home Office & Study Ergonomics (SSOT)

Inherit `SPATIO-COORD-01`, `SPATIO-PHASE-01`, `SPATIO-STAGE-01`, and `REG-LOCALE-01`.

## 1. Desk, Chair & Daylighting (`OFF-01`, `OFF-02`)

- **Desk**: Depth `>= 700 mm` (`700–800` rec), width `>= 1200 mm` (`1400–1600` ideal), height `720–750 mm` (sit-stand `650–1250`).
- **Clearances**: `>= 900 mm` push-back behind desk (`>= 1050–1200` if walkway/bookcase behind); knee well `>= 600–800 mm`.
- **Anti-Glare & Light**: Window **perpendicular (left/right)** to monitor; target **`500 lx` / `4000K` / `CRI >= 90`** (`IES-LUX-01`); stage monitors/lamps via `SPATIO-STAGE-01`.
- **Bookcases & Power**: `>= 750–800 mm` front access, off windows (`WindowBlockedByTallCabinet`), `worldZone` outlets (`300` or `800–850 mm`); verify via `spatio_validate_layout`.

## References

- `activate_skill(name="colorimetry-lrv-and-ies-lighting", reference="ies-en12464-lighting.md")`: `EN 12464-1` (`500 lx`) & CCT specs.
- `activate_skill(name="interior-architecture-general", reference="phase-discipline-and-review.md")`: Phase workflow.
