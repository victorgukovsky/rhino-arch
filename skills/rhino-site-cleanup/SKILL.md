---
name: rhino-site-cleanup
description: Cleans imported site plans and terrain from AutoCAD (DWG/DXF), QGIS, and web terrain exporters (e.g., Cadmapper, OpenTopography), relocates far-from-origin coordinates to (0,0,0), routes 2D site layers to RSSA 2D::SITE, and builds either continuous or stepped 3D terrain models. Use when importing or preparing site/topography data in Rhino.
---

# Rhino Site & Topography Cleanup

Clean and standardize site geometry imported from **AutoCAD**, **QGIS**, or **web terrain exporters** into a meter-based Rhino model aligned with `rhino-rss-architecture`.

## 1. Units & Origin Relocation (Critical for QGIS / CAD)
1. **Verify Units & Scale**: Confirm document units are **meters (`m`)** and sanity-check a known dimension (road width or parcel edge) after import.
2. **Fix Far-From-Origin Geometry**: If geometry sits `> 1,000 m` from `(0,0,0)` (typical in QGIS/UTM exports), record the translation offset `(dx, dy, dz)` as a reference point/text on `AUX::REFERENCES::REF-CNST` (in case re-georeferencing is needed later), then move all site geometry so the project anchor sits near `(0,0,0)`.
3. **Preserve Raw Reference**: Keep original aerial images or untouched reference imports on `AUX::REFERENCES::REF-IMAG` or `AUX::REFERENCES::REF-PREV`.

## 2. 2D Site Linework Cleanup (AutoCAD / QGIS)
1. Remove exact duplicates (`SelDup`), stray points, and unneeded CAD hatches/garbage layers.
2. **Flatten Selectively**: Run `ProjectToCPlane` (`Z = 0`) on 2D plan elements (roads, parcels, footprints), **never** on 3D contour lines that carry elevation `Z`.
3. Join fragmented polylines (`Join`, `SimplifyCrv`) and rebuild overly dense GIS contours only when vertex counts cause lag.
4. **Route to RSSA `2D::SITE`**:
   - Property boundary & project footprint → `2D::SITE::SITE-OUTL`
   - Major site edges & adjacent buildings → `2D::SITE::SITE-THCK`
   - Streets, curbs, driveways, context → `2D::SITE::SITE-MEDM`
   - 2D contour lines, landscape, paving, labels → `2D::SITE::SITE-THIN`

## 3. 3D Terrain Generation (Two Modes)
Ask or infer which terrain mode is needed and route finished 3D terrain/context volumes to `3D::MASSING::MASS-BASE` (or appropriate `3D::MATERIAL` layer):

### Mode A — Continuous Terrain (Surface / Mesh)
- **From 3D Contours**: Use `MeshPatch` (fast, accurate for large sites) or `Patch` (smooth NURBS; keep U/V spans reasonable). Trim cleanly to the rectangular/polygonal site boundary and optionally extrude a closed base skirt for sections/printing.
- **From Web Terrain Meshes**: Run `UnifyMeshNormals`, `FillMeshHoles`, `Check`, and `ReduceMesh` if polygon density is excessive (`> 100k` faces).

### Mode B — Stepped Terrain (Contour / Maquette Style)
- Confirm contour interval `dz` (e.g., `0.5 m`, `1.0 m`, `2.0 m`, or scaled laser-cut wood thickness).
- If starting from a continuous mesh/surface, generate contours via `Contour` along `Z`.
- Close each contour loop against the site boundary perimeter and extrude solid strata (`ExtrudeCrv`, `Solid=Yes`, height `dz`) so layers stack cleanly for architectural diagrams or laser cutting (`rhino-fab-prep`).
