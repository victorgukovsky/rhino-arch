---
name: rhino-scene-optimizer
description: Optimizes Rhino 3D scenes for viewport performance and rendering (D5, V-Ray, Blender) by instancing repetitive geometry into blocks, reducing heavy meshes, fixing bad/duplicate objects, and purging orphaned definitions without harming RSSA template layers or design options. Use when a model slows down or before rendering/exporting.
---

# Rhino Scene Optimizer

Audit and optimize heavy Rhino scenes before rendering or exporting. Always run a **non-destructive audit first** and report findings (polygon counts, duplicates, heavy objects, unused definitions) before modifying or deleting anything.

## 1. Safety Guardrails
- **Never Delete Design Data**: Never delete hidden geometry, `OPT1…OPT5` sublayers, `AUX::REFERENCES::REF-PREV`, or `REF-CNST` without explicit user approval.
- **Preserve RSSA Template Layers**: When purging unused layers, **never** purge the standard `AUX`, `2D`, and `3D` hierarchy from `rhino-rss-architecture` unless explicitly requested.
- **Save Check**: Recommend saving an incremental backup (`SaveSmall` or `_pre-opt.3dm`) before heavy mesh reduction or block conversion.

## 2. Diagnostic Audit (Run First)
Inspect and report:
1. Total object count by type (Breps, Meshes, Block Instances, Curves) and top 10 heaviest meshes by polygon/vertex count.
2. Exact duplicates (`SelDup`), bad objects (`SelBadObjects`), and stray/far-from-origin geometry (`> 10,000 m` from `0,0,0`).
3. Repetitive non-block geometry candidates (especially under `3D::ENTOURAGE` and modular facade/structural elements).
4. Unused block definitions, materials, hatches, and linetypes.

## 3. Optimization Actions
1. **Block Instancing**: Convert repetitive geometry (furniture, trees, cars, columns, mullions, fixtures) into **Block Instances** with clean base points (bottom-center). Keep block internals on proper RSSA `3D::MATERIAL` or `3D::ENTOURAGE` layers.
2. **Heavy Mesh Reduction**: Target high-poly entourage/imported meshes (e.g., `> 50k` faces) using `ReduceMesh` (preserve boundaries/normals, target 50–80% reduction while keeping silhouette intact). For NURBS with bloated display meshes, adjust render mesh settings or run `ClearAllMeshes` before saving.
3. **Geometry Cleanup**: Remove verified exact duplicates (`SelDup`), repair or isolate `SelBadObjects`, and join loose coplanar surfaces where appropriate.
4. **Selective Purge**: Run `Purge` on unused **BlockDefinitions, Materials, HatchPatterns, Linetypes, and AnnotationStyles** (set `Layers=No` by default to protect the RSSA template).
5. **Summary Report**: Output before/after metrics (object count, total mesh faces, and purged items).
