---
name: rhino-rss-architecture
description: Automatically routes 2D geometry, 3D models, materials, references, annotations, and design options to the exact layer hierarchy (AUX, 2D, 3D) with exact colors and print widths based on Rhino Studio Series Architecture (RSSA) Layer Standard v1.0. Use whenever creating, modifying, or organizing architectural geometry in Rhino.
---

# Rhino RSS Architecture — Layer Routing & Organization

Route all architectural geometry in Rhino to the 3-root hierarchy (`AUX`, `2D`, `3D`) using full `Root::Parent::Layer` paths (`::` denotes parent/sublayer nesting). Create missing layers with their exact **layer color (`#HEX`)** and **print width (`mm`)** if not present in the document.

## 1. Layer Hierarchy, Colors & Print Widths

### `AUX` (References, Annotation & Symbols)
- **`AUX::REFERENCES`** *(Inherited, external, or scaffolding)*
  - `REF-IMAG` (`#000000`, `NO PRINT`): Reference images & geometry
  - `REF-PREV` (`#BEBEBE`, `0.13`): Previous iterations or existing geometry
  - `REF-CLIP` (`#000000`, `NO PRINT`): Clipping planes
  - `REF-CNST` (`#000000`, `NO PRINT`): Construction/locator geometry; retained Boolean cutting solids
- **`AUX::ANNOTATION`** *(All `#1C7ED6`)*
  - `ANNO-DETL` (`#1C7ED6`, `NO PRINT`): Layout Detail viewports (never print)
  - `ANNO-DIMS` (`#1C7ED6`, `0.13`): All dimensions
  - `ANNO-GRID` (`#1C7ED6`, `0.13`): Grids, modules, reference geometry
  - `ANNO-LOGO` (`#1C7ED6`, `0.13`): Logos, imported titleblock graphics
  - `ANNO-SYMB` (`#1C7ED6`, `0.13`): Elevation/section markers, north arrow, labels
  - `ANNO-TEXT` (`#1C7ED6`, `0.13`): Text and room labels
  - `ANNO-TITL` (`#1C7ED6`, `0.13`): Titleblock lines and labels
- **`AUX::SYMBOLS`** *(Block & symbol internals, all `DEFAULT`)*
  - `Symbols-Curves` (`#000000`), `Symbols-Hatch` (`#000000`), `Symbols-Mask` (`#FFFFFF`, solid mask), `Symbols-Outline` (`#000000`), `Symbols-Text` (`#000000`)

### `2D` (Linework governed by print width)
- **`2D::SITE`**:
  - `SITE-OUTL` (`#000000`, `0.70`, footprint/property), `SITE-THCK` (`#000000`, `0.50`, major edges/adjacent bldgs), `SITE-MEDM` (`#00FF00`, `0.25`, streets/curbs/context/cars), `SITE-THIN` (`#00FFFF`, `0.18`, landscape/planting/paving/labels), `SITE-SHAD` (`#E6E6E6`, `0.18`, faint shading/ground cover).
- **`2D::PLAN`**:
  - `PLAN-WALL` (`#000000`, `0.50`), `PLAN-DOOR` (`#00FF00`, `0.25`), `PLAN-GLAZ` (`#00FFFF`, `0.18`, windows/curtain walls), `PLAN-FLOR` (`#696969`, `0.18`, cabinets/appliances/fixtures), `PLAN-CEIL` (`#696969`, `0.18`, ceilings/soffits/skylights/overhead), `PLAN-ROOF` (`#000000`, `0.18`), `PLAN-STRS` (`#000000`, `0.18`, stairs/handrails/balconies), `PLAN-FURN` (`#696969`, `0.18`, movable furniture), `PLAN-SHAD` (`#BEBEBE`, `0.18`, hatches/textures).
- **`2D::ELEVATION`**:
  - `ELEV-GRND` (`#FFFFFF`, `1.00`), `ELEV-OUTL` (`#0000FF`, `0.70`), `ELEV-THCK` (`#000000`, `0.50`, close to viewer), `ELEV-MEDM` (`#00FF00`, `0.25`, regular/unsorted), `ELEV-THIN` (`#00FFFF`, `0.18`, far), `ELEV-SHAD-25` (`#E6E6E6`, `0.18`), `ELEV-SHAD-50` (`#BEBEBE`, `0.18`), `ELEV-SHAD-75` (`#696969`, `0.18`, faint/interior/context).
- **`2D::SECTION`**:
  - `SECT-GRND` (`#FFFFFF`, `1.00`), `SECT-CUT` (`#000000`, `0.70`, cut profile), `SECT-THCK` (`#0000FF`, `0.50`), `SECT-MEDM` (`#00FF00`, `0.25`), `SECT-THIN` (`#00FFFF`, `0.18`), `SECT-PEOP` (`#FFFF00`, `0.25`, people), `SECT-SHAD-25` (`#E6E6E6`, `0.18`), `SECT-SHAD-50` (`#BEBEBE`, `0.18`), `SECT-SHAD-75` (`#696969`, `0.18`, poché).

### `3D` (Modeled geometry, `DEFAULT` print width)
- **`3D::MASSING`** *(All `#000000`)*: `MASS-BASE` (primary volume), `MASS-VOID` (design-intent void: entry recess, courtyard), `MASS-LINE`, `MASS-SHAD`.
- **`3D::MATERIAL`** *(Open Title-Case vocabulary)*:
  - `MATL-Brick` (`#D89793`), `MATL-Concrete` (`#DBDBDB`), `MATL-Fabric` (`#B5A897`), `MATL-Floor` (`#E0D3C0`), `MATL-Focus` (`#EBB1ED`, project accent), `MATL-Frame` (`#C9A87C`), `MATL-Glass` (`#BBE1FF`), `MATL-Light` (`#FFFAB2`), `MATL-Metal` (`#797979`), `MATL-Plaster` (`#FFFFFF`), `MATL-Vegetation` (`#8AB180`), `MATL-Water` (`#A3C5E0`), `MATL-Wood` (`#F0D7B4`).
- **`3D::ENTOURAGE`** *(Open Title-Case vocabulary)*:
  - `ENTG-People` (`#000000`), `ENTG-Trees` (`#8AB180`, matched to `MATL-Vegetation`), `ENTG-Cars` (`#000000`), `ENTG-Furniture` (`#000000`).

## 2. Routing Rules

1. **Closed vs. Open Naming**: UPPERCASE 4-char codes (`WALL`, `GLAZ`, `CUT`, `DIMS`, `BASE`, `VOID`, `THIN`) are a closed set—never invent new ones. Title-Case names (`MATL-*`, `ENTG-*`, `Symbols-*`) are extensible (e.g., `3D::MATERIAL::MATL-Cork`).
2. **Layers = Material, Groups = Assembly**: Assign each material part to its `MATL-*` layer and `Group` them as one assembly (e.g., `MATL-Plaster` faces + `MATL-Frame` studs grouped as a wall). Never create layers for selection convenience.
3. **Void Intent**: Design-intent subtractions go to `3D::MASSING::MASS-VOID`; retained Boolean cutting solids go to `AUX::REFERENCES::REF-CNST`.
4. **Design Options (`OPT1…OPT5`)**: Place as sublayers under `2D` or `3D` (e.g., `3D::OPT1::MATERIAL::MATL-Wood`), never as root suffixes. Resolved design stays in plain families; retire (hide/lock) options instead of deleting.
