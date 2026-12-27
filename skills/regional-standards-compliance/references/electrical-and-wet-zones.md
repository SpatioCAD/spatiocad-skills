# Global Electrical, Plug & Wet-Zone Reference

Reference for `regional-standards-compliance` (`REG-ELEC-01`, `REG-WET-01`, `REG-MOUNT-01`).

## 1. World Zone Electrical Matrix

| `worldZone` | Regions | Voltage / Freq | Plugs | Protection |
|---|---|---|---|---|
| `eastern_eu` | PL, CZ, SK, HU, Baltic | `230V / 50Hz` | Type `E` / `F` | `30 mA` RCD; `400V` 3-phase hobs |
| `eu` | DE, FR, ES, IT, NL, AT, BE | `230V / 50Hz` | `F` / `E` / `L` | `30 mA` RCD |
| `nordics` | SE, NO, DK, FI, IS | `230V / 50Hz` | `F` / `K` | `30 mA` RCD; `IP44` wet/outdoors |
| `uk` | UK, IE | `230V / 50Hz` | Type `G` (BS 1363) | `30 mA` RCD; no `230V` sockets `< 3000 mm` from bath/shower (shaver only Zone 2) |
| `gcc` | AE, SA, QA, KW, BH, OM | `230V / 50Hz` | Type `G` | Heavy AC/wet circuits; `30 mA` RCD |
| `us_na` | US, CA, MX | `120V / 60Hz` (`240V` range) | `A` / `B` (NEMA) | `GFCI` `<= 1800 mm` (`6 ft`) of water; `AFCI` habitable |
| `jp` | JP | `100V / 50–60Hz` | `A` / `B` (JIS) | Grounding terminal + `GFCI` wet |
| `au_nz` | AU, NZ | `230V / 50Hz` | Type `I` | `30 mA` RCD; switched outlets |

## 2. Wet Zones (`IEC 60364-7-701` / `NEC`) & Mounting Heights

- **Zone 0 (inside basin/tub)**: `12V` SELV **`IPX7`** only. **Zone 1 (above tub/shower to `2250 mm`)**: `12V` SELV or fixed `IPX4/IPX5` on RCD. **Zone 2 (`600 mm` outside Zone 1/basin)**: **`IPX4/IP44`** luminaires, isolated shaver only. **Outside (`> 600 mm`)**: RCD / `GFCI` splash outlets.
- **Heights (AFF)**: General outlets `300 mm` EU / `300–450 mm` US; switches `1050–1100 mm` EU (`1050–1200 mm` US); kitchen backsplash `1100–1200 mm` (`>= 600 mm` from sink/hob); built-in appliance feeds `300–450 mm` in adjacent bay; vanity sconces `1650–1850 mm`; terrace `IP65` at `300–450 mm`.
