---
name: furniture-and-surface-staging
description: "Catalog search, semantic furniture placement/moves/swaps, and surface_snap decor staging. (katalog mebli, wstaw mebel, przesun mebel, podmien mebel, surface_snap, place, move)"
license: Apache-2.0
allowed-tools:
  - spatio_list_rooms
  - spatio_list_furniture
  - spatio_get_scene_3d
  - spatio_query_entities
  - spatio_library_search
  - spatio_place_asset
  - spatio_move_asset
  - spatio_replace_asset
  - spatio_delete_entities
  - spatio_surface_resolve
  - spatio_surface_drop
  - spatio_execute
  - spatio_view_mode
  - spatio_undo
  - spatio_redo
spatio-context:
  - rooms
  - scene3d
skill-tier: specialized
---

# Furniture Placement & `surface_snap` Staging

Search SpatioCAD's library, place/move/swap furniture semantically, and stage decor onto host surfaces. Cite `interior-architecture-general` (`SPATIO-*`) and `room-*-ergonomics`.

## 1. Search, Semantic Placement & Edits

- **Search (`spatio_library_search`)**: Lock to `worldZone` (`REG-LOCALE-01`), pass `query`, `kind` (`model|block|material|all`), `room`, `limit: 5..15`, or `similarToId` + `matchDimensions: true`. Check `dimensionsMm` and composite flags (`isCompositeSet`; avoid duplicating `kuch_wyspa_180` `KIT-DUP-01`; prefer bare `stol_pro_paged_140` over `stol_pro_szyszka_180`).
- **Place / Move (`spatio_place_asset`, `spatio_move_asset`)**: Prefer `alignToWall`, `faceRoomInterior: true`, `nearOpeningHandle`, `adjacentToHandle` (`adjacentSide`, `gapMm`, `lateralOffsetMm`, `matchAnchorAngle`), `faceHandle`/`facePoint`.
- **Inspect / Swap / Delete**: `spatio_list_furniture`, `spatio_replace_asset`, `spatio_delete_entities` (undoable via `spatio_undo`).

## 2. `surface_snap` Staging (`SPATIO-STAGE-01`)

1. `spatio_surface_resolve` (`point` or `hostHandle`, `sizeMm`) -> read `defaultHit.zRelMm` / `freeSpot`.
2. `spatio_place_asset(..., autoSurface: true)` (`autoSurfaceLayer` for shelves).
3. After moving/resizing a host, run `spatio_surface_drop({ handles, toFloor: false })` and verify `elevation_z_mm` via `spatio_get_scene_3d(compact: true)`.

## 3. External Edge MCP Catalog Discovery

- Outside the desktop/web app, query the live regional catalog via Edge MCP (`https://mcp.spatiocad.com/mcp` or `npx -y @spatiocad/mcp`) using `hybrid_search_assets`, `browse_assets`, `list_catalog_facets`, `get_asset`, and `list_asset_packs`.

## References

- `activate_skill(name="furniture-and-surface-staging", reference="semantic-placement-examples.md")`: JSON recipes for semantic anchors & `surface_snap`.
