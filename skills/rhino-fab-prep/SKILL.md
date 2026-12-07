---
name: rhino-fab-prep
description: Validates 3D models for FDM 3D printing and prepares 2D files for laser cutting wood architectural models (scales 1:20 to 1:500). Checks watertight solids, scaled wall thicknesses, assembly tolerances, color-coded laser layers, and exports STL, DXF, AI, or PDF. Use before exporting geometry for physical fabrication.
---

# Rhino Fabrication Prep (3D Print FDM & Wood Laser Cut)

Prepare architectural models (typically `1:20` to `1:500`) for physical fabrication. **Never** modify the master `1:1` model—always work on a duplicated fabrication copy scaled to physical millimeters (`mm`).

## 1. Pre-Check & Scaling Workflow
1. Confirm target scale (e.g., `1:50`, `1:100`, `1:200`, `1:500`) and fabrication method (`FDM 3D Print` or `Wood Laser Cut`).
2. Duplicate target geometry to a dedicated fabrication group/layer (or temporary copy) and scale to physical `mm` before running DFM checks.
3. Verify document units are in `mm` before export.

## 2. FDM 3D Printing (Filament) — DFM Checks
Run checks on the **scaled physical geometry** (assumes standard `0.4 mm` nozzle unless specified):
- **Watertight Integrity**: Verify closed solids/meshes (`ShowEdges` for naked/non-manifold edges, `SelBadObjects`, `Check`). Unify normals (`Dir` / `UnifyMeshNormals`) and cap/repair open Breps before meshing.
- **Minimum Wall Thickness** *(at physical scale)*: Flag walls or thin elements `< 0.8 mm` (recommend `≥ 1.2 mm` for structural/tall elements, `≥ 0.4–0.6 mm` for surface relief). At small scales (`1:200–1:500`), flag mullions, railings, and glazing that fall below printable limits and propose thickening or simplifying.
- **Assembly Clearances**: Apply `0.2–0.3 mm` clearance for sliding/removable parts and `0.15 mm` for snug fits.
- **Overhangs & Orientation**: Flag overhangs `> 45°` or floating parts; orient flattest base on `Z = 0`.
- **Export**: Mesh cleanly (no degenerate/self-intersecting faces) and export as `.stl` in `mm`.

## 3. Wood Laser Cutting — 2D Prep & Color Coding
- **2D Cleanliness**: Flatten all geometry to `Z = 0` (`ProjectToCPlane`), remove duplicates (`SelDup`), join continuous paths (`Join`), simplify/explode overlapping lines (`Overkill`/curve cleanup), and verify closed contours where needed.
- **Standard Color-Coded Layers** *(by RGB color, hairline print width `0.001–0.01 mm`)*:
  - `FAB-CUT` — **Red** `RGB(255, 0, 0)`: Full-through vector cuts (cut inner holes before outer perimeters).
  - `FAB-SCORE` — **Blue** `RGB(0, 0, 255)`: Vector engraving / fold / score lines.
  - `FAB-ENGRAVE` — **Black** `RGB(0, 0, 0)`: Raster engraving / solid fills / hatches.
  - `FAB-BED` — **Green** `RGB(0, 255, 0)`: Sheet boundary / nesting reference (no-cut).
- **Material Thickness & Kerf**: Match slot widths to actual measured wood thickness. For tight press-fit wood joints, account for ~`0.1–0.2 mm` kerf if requested.
- **Export**: Arrange parts within sheet bounds and export `1:1` (at physical model scale in `mm`) to `.dxf`, `.ai`, or `.pdf`.
