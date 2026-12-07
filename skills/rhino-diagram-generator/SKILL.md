---
name: rhino-diagram-generator
description: Generates architectural diagrams (isometrics, exploded axonometrics, mass/void, and zoning studies) in Rhino with Make2D vector linework and optional transparent PNG underlays aligned by NamedView for post-production in Affinity. Use when creating presentation diagrams from a 3D Rhino model.
---

# Rhino Architectural Diagram Generator (Affinity Workflow)

Produce crisp, layered architectural diagrams from 3D models ready for **Affinity** (Designer/Publisher) using synchronized `Make2D` vectors and optional transparent raster underlays.

## 1. Non-Destructive Setup & Layer Isolation
- **Never Alter Master Geometry**: For exploded axonometrics or step-by-step massing sequences, always duplicate target geometry to a temporary diagram copy (shifted cleanly outside the model footprint) before moving levels/parts along `Z`.
- **RSSA Visibility**: Hide `AUX::*` and `2D::*`. Isolate only the layers relevant to the diagram's story (e.g., `3D::MASSING::MASS-BASE` + `MASS-VOID` for mass/void, `3D::MATERIAL::MATL-Focus` for accent elements, or structural `MATL-Frame`/`MATL-Concrete`).
- **Exploded Guides**: Add vertical dashed alignment lines connecting exploded tiers on a dedicated guide layer when showing assembly/program separation.

## 2. Locked Camera (`NamedView`)
- Use **Parallel / Isometric** projection (`Isometric` NE, NW, SE, or SW) unless a specific perspective is requested.
- Save the camera as a **`NamedView`** (e.g., `DIAG_ISO_01`, `DIAG_EXPLODED`) **before** running `Make2D` or `ViewCaptureToFile` so vector linework and raster renders register identically in Affinity.

## 3. Vector Output (`Make2D` → Affinity)
1. Run `Make2D` from the saved `NamedView`:
   - `Projection`: **View**
   - `Object properties`: **Maintain source layers** *(preserves `MATL-*`, `MASS-BASE`, `MASS-VOID`, `MATL-Focus` separation inside Affinity)*
   - `Scene silhouette`: **On** *(gives a clean outer diagram contour)*
   - `Tangent edges`: **Off** (enable only for curved forms) | `Hidden lines`: **Off** (enable only for X-ray/structural diagrams)
2. Clean up output curves (`SelDup`, `Join` where useful) and export as **`.svg`** or **Vector `.pdf`** (Affinity opens both natively with layer hierarchy intact).

## 4. Optional Transparent Underlay (`ViewCaptureToFile`)
When shaded shadows, ambient occlusion, or flat color fills are needed beneath the vectors:
- Restore the exact same `NamedView`, switch to `Arctic`, `Monochrome`, or `Rendered` display mode, and run `ViewCaptureToFile` with **`TransparentBackground=Yes`** at high resolution (`3000–4000 px` wide) as `.png`.
- Place the `.png` directly beneath the `.svg`/`.pdf` vector layer in Affinity for instant alignment.
