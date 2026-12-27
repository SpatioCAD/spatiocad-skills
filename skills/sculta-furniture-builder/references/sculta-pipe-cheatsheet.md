# Sculta-Pipe Cheatsheet & Live `.glb` Modification Patterns

Reference for `sculta-furniture-builder`. All coordinates use SpatioCAD local millimeters (`+Z`-up, `-Y` front, `+Y` back, centered XY `(0, 0)`, resting at `z = 0`).

## 1. Parametric Seating Template (Live UI Sliders + `assert`)

```sculta
units("mm")

// Top-level slider parameters exposed in SpatioCAD chat widget
seats = 2
seat_width = 650
depth = 850
height = 820
arm_width = 140
seat_h = 420
leg_h = 150

total_w = seats * seat_width + 2 * arm_width

// Build frame, cushions, backrest (+Y), and legs (z = 0..leg_h)
// ...

// Structural & ergonomic invariants
assert grounded()
assert connected()
assert clearance(min_mm: 50)
// For cabinetry/drawers also use swing_clear(...) and slide_clear(...)
```

## 2. Hybrid Direct `.glb` Repair Pattern (`strict: false`)

Use when preserving an organic sculpted catalog `.glb` silhouette:

```sculta
units("mm")

base = load("source.glb", strict: false) | repair()
// Apply scale / bisect / mirror / boolean ops
// Keep original material names so Hook 1 restores normalTexture,
// metallicRoughnessTexture, and occlusionTexture automatically.
```

## 3. Inspection & Visual Review Tool Payloads

- **Lint geometry** (never pass `view` or `mode` to `sculta_3d__inspect`):
  `{ "tool": "sculta_3d__inspect", "args": { "lint": true } }`
- **Quad shaded overview**:
  `{ "tool": "sculta_3d__render", "args": { "view": "quad", "mode": "shaded" } }`
- **Section cut for joinery / clearances**:
  `{ "tool": "sculta_3d__render", "args": { "view": "quad", "mode": "section" } }`
- **Attach in-memory `artifactId` on Web (`wasm32`) / Cloud MCP**:
  `{ "tool": "spatio_import_custom_glb", "args": { "artifactId": "<id>", "handles": ["<target_handle>"], "dimensionsMm": [1580, 850, 820], "title": "Two-Seater Loveseat" } }`
