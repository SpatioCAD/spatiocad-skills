# Semantic Placement & `surface_snap` JSON Recipes

Reference for `furniture-and-surface-staging`. Use these exact parameter shapes when calling SpatioCAD tools.

## 1. Kitchen Sink Under Window + Flush Dishwasher

```json
// 1. Center sink under window (sillMm >= 850)
{
  "tool": "spatio_place_asset",
  "args": {
    "catalogId": "kuch_zlew_60",
    "nearOpeningHandle": "<window_handle>",
    "alignToWall": "nearest",
    "faceRoomInterior": true
  }
}

// 2. Place dishwasher flush to the right of the sink
{
  "tool": "spatio_place_asset",
  "args": {
    "catalogId": "kuch_zmywarka_60",
    "adjacentToHandle": "<sink_handle>",
    "adjacentSide": "right",
    "gapMm": 0,
    "matchAnchorAngle": true
  }
}
```

## 2. Living Room TV -> Sofa -> Coffee Table Chain

```json
// 1. TV stand on solid wall perpendicular to windows
{
  "tool": "spatio_place_asset",
  "args": {
    "catalogId": "szafka_rtv_tv65",
    "point": [3000, 4800],
    "alignToWall": "north",
    "faceRoomInterior": true
  }
}

// 2. Sofa facing TV at ~2800 mm distance
{
  "tool": "spatio_place_asset",
  "args": {
    "catalogId": "<sofa_id>",
    "point": [3000, 2000],
    "faceHandle": "<tv_handle>"
  }
}

// 3. Coffee table 450 mm in front of sofa
{
  "tool": "spatio_place_asset",
  "args": {
    "catalogId": "<coffee_table_id>",
    "adjacentToHandle": "<sofa_handle>",
    "adjacentSide": "front",
    "gapMm": 450,
    "matchAnchorAngle": true
  }
}
```

## 3. Dining Chairs Tucked Under Table (`<= 180 mm`)

```json
{
  "tool": "spatio_place_asset",
  "args": {
    "catalogId": "<chair_id>",
    "adjacentToHandle": "<table_handle>",
    "adjacentSide": "front",
    "lateralOffsetMm": -340,
    "gapMm": -80,
    "faceHandle": "<table_handle>"
  }
}
```

## 4. Repairing Misaligned Assets (`spatio_move_asset`)

```json
{
  "tool": "spatio_move_asset",
  "args": {
    "handle": "<armchair_handle>",
    "faceHandle": "<coffee_table_handle>"
  }
}
```

## 5. `surface_snap` Staging on Host Countertop / Table

```json
// Step 1: Resolve surface height & free spot
{
  "tool": "spatio_surface_resolve",
  "args": { "hostHandle": "<table_handle>", "sizeMm": [240, 240] }
}

// Step 2: Place lamp on resolved surface
{
  "tool": "spatio_place_asset",
  "args": {
    "catalogId": "<table_lamp_id>",
    "point": [2950, 2000],
    "autoSurface": true
  }
}

// Step 3: Re-drop moved decor cleanly onto new host elevation
{
  "tool": "spatio_surface_drop",
  "args": { "handles": ["<lamp_handle>", "<vase_handle>"], "toFloor": false }
}
```
