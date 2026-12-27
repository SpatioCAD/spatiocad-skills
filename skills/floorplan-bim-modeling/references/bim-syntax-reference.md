# Floorplan & BIM `spatio_execute` Syntax Reference

Reference for `floorplan-bim-modeling` (`1 unit = 1 mm`).

## 1. 2D CAD & Dimensions (`spatio_execute`)

- **`line`**: `{ "points": [[x1, y1], [x2, y2]], "closed": false }`
- **`pline`**: `{ "vertices": [[x, y], ...], "closed": true, "width": 0 }` (`bulge` for arcs)
- **`circle`**: `{ "center": [x, y], "radius": 500 }` | **`rect`**: `{ "p1": [x1, y1], "p2": [x2, y2] }` | **`polygon`**: `{ "center": [x, y], "sides": 6, "radius": 500 }`
- **`arc`**: `{ "p1": [x1,y1], "p2": [x2,y2], "p3": [x3,y3] }` or `{ "center", "radius", "start", "end" }`
- **`text` / `mtext`**: `{ "point": [x, y], "text": "Salon 24.5 m2", "height": 150 }`
- **`dimlinear` / `dimaligned`**: `{ "p1": [x1,y1], "p2": [x2,y2], "at": [dx,dy], "rotation": 0 }`
- **`dimangular` / `dimradius` / `dimdiameter` / `dimarc` / `dimordinate`**
- **`spatio.autodim`**: `{ "point": [x, y] }` or `{ "all": true }`

## 2. BIM Rooms & Dedicated Tools

- **`spatio.room`**: `{ "shape": "rect|l_shape|polygon|circle", "origin": [x, y], "widthMm": 4500, "depthMm": 3600, "thicknessMm": 200, "heightMm": 2750, "refMode": "LICO_WEW", "withFloor": true, "withZone": true, "roomName": "Salon", "roomNumber": "01" }`
- **`spatio.room_separator`**: `{ "points": [[x1, y1], [x2, y2]] }` | **`spatio.zone`** | **`spatio.floor`**
- **`spatio_create_floor`**: `{ "points": [[x, y], ...], "pattern": "gres_60x60|gres_120x60|panele|jodelka_klasyczna|jodelka_francuska|mikrocement", "thickness"?, "z0"?, "withZone"?, "roomName"? }`
- **`spatio_create_stairs`**: `{ "point": [x, y], "style": "stairs_straight|stairs_l|stairs_u|stairs_spiral|stairs_winder", "width": 1000, "stepCount": 16, "floorHeight": 2900 }`
- **`spatio_create_roof`**: `{ "points": [[x, y], ...], "kind": "gable|hip|flat|shed", "pitchDeg": 35, "overhangMm": 600, "eaveHeightMm": 2750 }`
- **`spatio_create_balcony`**: `{ "points": [[x,y],...] }` or `{ "point": [x,y], "width": 3000, "depth": 1400, "z0": 0, "railingKind": "glass|vertical|horizontal" }`
- **`spatio_create_railing`**: `{ "points": [[x, y], ...], "heightMm": 1050, "z0": 0, "closed": false }`
