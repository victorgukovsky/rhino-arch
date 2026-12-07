---
name: rhino-render-prep
description: Prepares Rhino 3D architectural models (in meters) for native V-Ray rendering inside Rhino and clean NURBS-to-mesh export to Blender without shading artifacts, flipped normals, or exploded geometry. Keeps 3D::ENTOURAGE visible and maps materials cleanly by RSSA MATL-* layers. Use before rendering in V-Ray or exporting to Blender.
---

# Rhino Render Prep (Native V-Ray & Blender Export)

Prepare meter-based Rhino architectural models for **native V-Ray inside Rhino** (no export needed) or **clean mesh export to Blender**, keeping `3D::ENTOURAGE` visible and preserving `rhino-rss-architecture` material organization.

## 1. Common Scene Prep (V-Ray & Blender)
1. **Layer Visibility**: Hide `AUX::*`, `2D::*`, and retired `OPT1…OPT5` layers. Keep `3D::MASSING` (if needed), `3D::MATERIAL`, and `3D::ENTOURAGE` visible.
2. **Origin & Scale**: Verify model is in **meters** and positioned near `(0,0,0)` to avoid floating-point shading/clipping artifacts.
3. **Normals & Coplanar Faces**: Join open wall/slab surfaces (`Join`), unify normals outward (`Dir` / `UnifyMeshNormals`), and flag overlapping coplanar faces that cause Z-fighting.
4. **Materials & UV Mapping**: Assign one distinct material **By Layer** for every active `3D::MATERIAL::MATL-*` layer, and apply consistent **Box Mapping** (`1 × 1 × 1 m` world-scale) so textures scale evenly.

## 2. Native V-Ray Inside Rhino (In-Scene Checklist)
- Verify `MATL-Glass` uses closed solid thickness (not single planes) for accurate refraction.
- Verify `MATL-Light` geometry is separated from fixtures and has clean outward normals.
- Keep repetitive `3D::ENTOURAGE` as Block Instances or convert ultra-heavy meshes (`> 100k` faces) to V-Ray Proxies (`.vrmesh`).

## 3. Clean NURBS-to-Mesh Export for Blender (NPR-Ready)
Work on a **duplicated export copy** so master NURBS stay intact:
1. **Convert NURBS to Clean Meshes (`Mesh` detailed controls, model in meters)**:
   - `Maximum angle`: `15°–20°`
   - `Maximum aspect ratio`: `4–6` *(prevents skinny, shading-breaking triangles)*
   - `Maximum distance, edge to surface`: `0.005–0.01 m` (`5–10 mm` for architecture; `0.002 m` for close-up details)
   - `Simple planes`: **On** *(critical for NPR—keeps flat walls/slabs clean so Line Art/Freestyle does not draw unwanted triangulation lines)*
   - `Refine mesh`: **On** | `Jagged seams`: **Off** *(prevents cracked silhouettes/exploded seams)*
2. **NPR & Post-Mesh Check**:
   - Run `Weld` (`30°–45°` on curved surfaces so crease detection stays clean in Line Art/Freestyle), `UnifyMeshNormals`, and `Check` (remove degenerate/non-manifold edges that break outlines).
   - Resolve overlapping/intersecting solids where crisp intersection lines are needed for NPR linework.
3. **Export Settings**:
   - Prefer **`.fbx`** (keeps hierarchy/layers, materials, UVs, and instances) or **`.obj`** (simple, reliable).
   - **Keep `Z-up`**: Both Rhino and Blender are Z-up—**disable** *"Map Rhino Z to OBJ Y"* on OBJ export.
   - Export organized by **Layer/Material** (`MATL-*`, `MATL-Focus`, `ENTG-*`) so Blender collections/material slots can drive per-material NPR shaders and line weights.
