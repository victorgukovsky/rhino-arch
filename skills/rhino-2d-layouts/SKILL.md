---
name: rhino-2d-layouts
description: Automates dynamic architectural plans, sections, elevations, and Layout architectural dimensioning in Rhino 8/9 using Clipping Sections and Clipping Drawings, and configures scaled ISO Layouts (A3–A0 landscape) from meter-based 3D models. Use when generating 2D architectural drawings, dimensioning plans/sections, updating drawings, or setting up deliverable sheets.
---

# Rhino 2D Drawings & Layouts (Clipping Drawings)

Generate and update dynamic 2D architectural drawings from 3D models (modeled in **meters**) and organize them onto scaled ISO Layouts (in **millimeters**), aligned with `rhino-rss-architecture` layers.

## 1. Layer Integration (RSSA Standard)
- **Clipping Planes**: Place all section/plan/elevation clipping planes on `AUX::REFERENCES::REF-CLIP` (`NO PRINT`).
- **Detail Viewports**: Place all Layout Detail frames on `AUX::ANNOTATION::ANNO-DETL` (`NO PRINT`).
- **Sheet & Annotations**: `ANNO-TITL` (titleblock), `ANNO-LOGO`, `ANNO-DIMS`, `ANNO-TEXT`, `ANNO-SYMB`.
- **2D Output Drawings**: Route/map generated 2D linework and hatches to `2D::PLAN`, `2D::SECTION`, or `2D::ELEVATION` (respecting RSSA print widths).

## 2. Dynamic Clipping Drawings Workflow
1. **Create Named Clipping Planes**:
   - **Plans**: Horizontal clipping plane cutting at `~1.20 m` above finished floor level, looking down (name: `PLAN_L0`, `PLAN_L1`, etc.).
   - **Sections**: Vertical clipping plane through key spaces (name: `SECT_AA`, `SECT_BB`).
   - **Elevations**: Vertical clipping plane positioned just outside the building facade looking inward (name: `ELEV_N`, `ELEV_S`, `ELEV_E`, `ELEV_W`).
   - Configure clipping depth/custom depth to exclude unwanted background context when needed.
2. **Generate Drawings**: Run `ClippingDrawings` with `AddBackground=Yes`, `AddHidden=No` (unless requested), `ShowLabel=Yes`, and section hatches/styles enabled. Place 2D outputs cleanly on `Z = 0` outside the 3D model footprint.
3. **Update Dynamically**: Whenever the 3D model changes, run `UpdateClippingDrawings` instead of redrawing manually.

## 3. ISO Layouts & Scale Configuration
- **Paper Sizes (Landscape default, in `mm`)**:
  - `A3`: `420 × 297` | `A2`: `594 × 420` | `A1`: `841 × 594` | `A0`: `1189 × 841` (occasional).
- **Scale Formula (`Model: meters` → `Layout: mm`)**:
  - For scale `1:S` (range `1:20` to `1:500`), set Detail scale to **`1000 / S` mm on page = `1` m in model**:
    - `1:20` → `50 mm = 1 m` | `1:50` → `20 mm = 1 m` | `1:100` → `10 mm = 1 m` | `1:200` → `5 mm = 1 m` | `1:500` → `2 mm = 1 m`.
- **Detail Setup**:
  - Set `Top` view for 2D `ClippingDrawings` details; keep Display Mode flexible (`Wireframe` for crisp vector 2D linework, or `Technical`/`Monochrome`/`Arctic` if shaded views are requested).
  - Lock each Detail (`Detail.IsProjectionLocked = True`) immediately after framing and scaling.
  - Enable `PrintDisplay` to preview RSSA lineweights and export sheets to **Vector PDF** (or Raster only if shaded/rendered Details require it).

## 4. Architectural Dimensioning (Layout / Paper Space)
- Place all dimensions on `AUX::ANNOTATION::ANNO-DIMS` (`#1C7ED6`, `0.13 mm`).
- Always **lock the Detail** before dimensioning in Layout space so paper-space dimensions stay aligned with model geometry.
- Before creating or auditing dimensions, read `references/dimensioning-standards.md` for the exact `AnnotationStyle` parameters (45° architectural tick, meters with 2 decimals, paper-space `mm` sizing) and 3-chain exterior/interior dimensioning rules.
