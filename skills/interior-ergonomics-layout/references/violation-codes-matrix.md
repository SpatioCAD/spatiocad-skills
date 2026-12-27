# `spatio_validate_layout` ViolationCode -> Remediation Matrix

Reference for `interior-ergonomics-layout`.

| `ViolationCode` | Severity | Owner Rule | Deterministic Repair (`spatio_*`) |
|---|---|---|---|
| `OutOfRoomBounds` | `Error` | `SPATIO-OVLP-01` | Move/shrink (`spatio_move_asset` / `spatio_replace_asset`) inside `room.polygonMm` |
| `WallPenetration` | `Error` | `SPATIO-OVLP-01` | Pull inward via `spatio_move_asset(..., alignToWall, faceRoomInterior: true)` |
| `WindowBlockedByHood` | `Error` | `KIT-WIN-01` | Move hob + hood to solid `walls[].freeSpansMm` or island |
| `WindowBlockedByTallCabinet` | `Error` | `KIT-WIN-02` | Move tall unit/fridge (`z1 > sillMm`) to solid wall or swap for low unit |
| `DoorSwingBlocked` | `Error` | `SPATIO-CIRC-02` | Clear door `clearanceZoneMm` or `spatio_place_opening(action: "flip")` |
| `FurnitureOverlap` | `Error` | `SPATIO-OVLP-01` | Separate colliding footprints (`> 2 mm`) or `spatio_surface_drop` onto host |
| `ImpermissibleTouching` | `Error` | `SPATIO-TOUCH-01` | Separate freestanding items to `>= 120 mm` or align kitchen run flush (`gapMm: 0`) |
| `AisleClearance` | `Error` | `SPATIO-CIRC-01` / `KIT-AISLE-01` | Widen paths to `>= 900 mm` (`>= 1000–1200 mm` kitchen) |
| `SeatingFacingWall` | `Error` | `SPATIO-ALIGN-01` / `LIV-WALL-01` | Orient front (`-Y`) inward via `alignToWall` + `faceRoomInterior` or `faceHandle` |
| `DiningChairMisaligned` | `Error` | `DIN-01` | Anchor chair (`adjacentToHandle`, `gapMm: -80..20`, `faceHandle`), `>= 450 mm` back |
| `SanitaryFrontClearance` | `Error` | `BATH-WC-01` / `BATH-BASIN-01` | Clear `>= 550 mm` front of WC and `>= 600 mm` front of basin |
| `RegionalIncompatibility` | `Error` | `REG-ELEC-01` | Swap foreign appliance via `spatio_library_search(worldZone=...)` + `spatio_replace_asset` |
| `AccessibleTurningCircle` | `Error` *(acc.)* | `WT26-OZN-01` | Clear `1500 × 1500 mm` square inside room polygon (`accessibleMode: true`) |
| `AccessibleCorridorWidth` | `Error` *(acc.)* | `WT26-OZN-03` | Widen corridors / wall-to-furniture paths to `>= 1200 mm` (`accessibleMode: true`) |
| `SinkWindowRelation` / `Suboptimal` | `Warning` | `KIT-SINK-01` | Center under window (`nearOpeningHandle`) or face window (`dot >= 0.5`) |
| `DishwasherSinkAdjacency` | `Warning` | `KIT-DW-01` | Move DW flush beside sink (`<= 900 mm`, `gapMm: 0`) |
| `KitchenPrepZone` | `Warning` | `KIT-PREP-01` | Leave `>= 450 mm` (`600–1200` ideal) continuous prep counter between sink & hob |
| `KitchenWorkTriangle` | `Warning` | `KIT-TRI-01` | Tune fridge/sink/hob legs to `1200–2700 mm`, perimeter `<= 8000 mm` |
| `SofaTvMisaligned` | `Warning` | `LIV-WALL-01` | Aim sofa at TV (`faceHandle`, `dot >= 0.55`, `1600–4500 mm`) |
| `TvWindowGlare` | `Warning` | `LIV-GLARE-01` | Move TV to wall perpendicular to large windows (`>= 1400 mm`) |
| `SpaceUtilization` | `Warning` | `SPATIO-UTIL-01` | Keep coverage in `30%–55%` (max `62%`) |
| `DuplicateFixtureWarning` | `Warning` | `KIT-DUP-01` | Remove extra wall hob/sink when `kuch_wyspa_180` is placed |
