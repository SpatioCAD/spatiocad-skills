# Global Accessibility Norms Comparison

Reference for `regional-standards-compliance`. Compares universal residential & accessible interior geometry across Poland (`WT 2026 OzN § 92`), Germany (`DIN 18040-2`), UK (`Approved Document M / BS 8300`), and USA (`ADA 2010 / ICC A117.1`).

| Parameter | Poland `WT 2026` (`OzN § 92`) | Germany `DIN 18040-2` (`R` Barrier-Free) | UK `Part M4(2)/M4(3)` & `BS 8300` | USA `ADA 2010` / `Fair Housing` |
|---|---|---|---|---|
| **Turning circle** | **`1500 × 1500 mm`** | `1500 × 1500 mm` (`R` wheelchair) / `1200 × 1200 mm` (walker) | `1500 × 1500 mm` | `1525 mm` (`60"`) circle or `T`-turn |
| **Door clear width** | **`>= 900 mm`** | `>= 900 mm` | `>= 850–900 mm` (Part M4(3) `850+`) | `>= 815 mm` (`32"`) clear (`36"` leaf) |
| **Max threshold** | **`<= 20 mm`** (`0 mm` ideal) | `<= 20 mm` (only if technically unavoidable, `0 mm` std) | `<= 15 mm` level access | `<= 6.4 mm` (`1/4"`), `13 mm` beveled 1:2 |
| **Latch-side pull clearance** | **`>= 500 mm`** | `>= 500 mm` pull side | `>= 300 mm` (`500 mm` BS 8300) | `>= 460 mm` (`18"`) front pull / `610 mm` (`24"`) side |
| **Corridor min width** | **`>= 1200 mm`** (`1500 mm` passing) | `>= 1200 mm` (`1500 mm` passing) | `>= 1200 mm` (`1500 mm` M4(3)) | `>= 915 mm` (`36"`), `1525 mm` (`60"`) passing |
| **WC lateral transfer** | **`>= 900 mm`** (`centerline >= 450–500 mm`) | `>= 900 mm` one side (`>= 300 mm` other) | `>= 1000 mm` (`centerline 500 mm`) | `>= 1525 mm` (`60"`) wide stall (`16"–18"` wall to CL) |
| **Level-access shower** | **`>= 900 × 900 mm`** (`1200 × 1200 mm` rec) | `>= 1200 × 1200 mm` (`1500 × 1500 mm` `R`) | `>= 1200 × 1200 mm` wet floor | `915 × 915 mm` transfer / `760 × 1525 mm` roll-in |
| **Visual contrast** | **`ΔLRV >= 30`** | `k >= 0.4` Michelson / `ΔLRV >= 30` | `ΔLRV >= 30` (BS 8300) | `70%` contrast on tactile/egress signage |
| **Switch / Handle height** | `850–1100 mm` | `850 mm` handles / switches | `750–1200 mm` (`900–1100 mm` rec) | `380–1220 mm` (`15"–48"` reach) |

## Design Takeaways

- Designing to **`1500 mm` turning zones, `900 mm` clear doors, `1200 mm` corridors, flush thresholds, and `ΔLRV >= 30` contrast** satisfies Polish **WT 2026 (`OzN § 92`)** and closely aligns with **DIN 18040-2 (R)** and **UK BS 8300** simultaneously.
- Remember: in `spatio_validate_layout`, pass `accessibleMode: true` whenever designing accessible or universal-design rooms (`OzN § 92` / `DIN 18040-2` / `ADA`).
