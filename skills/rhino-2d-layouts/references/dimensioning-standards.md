# Architectural Dimensioning Standards (Layout Space)

Standard rules for dimensioning meter-based Rhino models directly in **Layout (Paper Space)** in `mm`.

## 1. Layer & Pre-Conditions
- **Layer**: `AUX::ANNOTATION::ANNO-DIMS` (`#1C7ED6`, `0.13 mm`).
- **Detail Lock**: Lock every Detail (`Detail.IsProjectionLocked = True`) and confirm its scale before placing dimensions.
- **History**: Keep Rhino History enabled when snapping to Detail geometry so dimensions track updates cleanly.

## 2. Annotation Style (`ARCH-ISO-Layout`)
Configure one single Paper-Space `AnnotationStyle` (no per-scale duplicates needed):
- **Model space scale**: `1.0` *(Layout space sizes are literal `mm` on paper)*
- **Length units**: **Meters (`m`)**, **2 decimal places** (`0.00`), no unit suffix (e.g., `3.45`). Suppress leading zeros: **Off** (show `0.85`, not `.85`).
- **Arrowhead / Tick**: **Architectural Tick (45° diagonal)**, size `1.5 mm`.
- **Text**: Clean sans-serif (e.g., Arial / Inter / Helvetica), height `2.2 mm` (range `2.0–2.5 mm`), centered **above** dimension line, text gap `0.8–1.0 mm`, aligned with dimension line (readable from bottom and right).
- **Extension lines**: Offset from object `1.5 mm`, extension beyond dim line `1.5 mm` (use fixed-length extension lines `4–5 mm` when interior space is tight).

## 3. Plan Dimensioning Hierarchy (Exterior 3-Chain Rule)
Offset the first chain `10–12 mm` (paper) outside the building outline, and space consecutive chains `8–10 mm` apart:
1. **Chain 1 (Innermost)**: Openings (windows, doors) and wall segments (centerlines or jamb-to-jamb, consistent across the project).
2. **Chain 2 (Middle)**: Structural grid axes (`ANNO-GRID`) and major bay/volume breaks.
3. **Chain 3 (Outermost)**: Overall building length and width.

## 4. Interior, Section & Elevation Dimensions
- **Interior Plans**: Run continuous interior chains along major circulation/room axes; avoid redundant closed loops and keep text clear of walls, doors, and room labels (`ANNO-TEXT`).
- **Sections & Elevations**:
  - Vertical chains on the outside showing floor-to-floor heights, sill/lintel heights, and total ridge/parapet height.
  - Place **elevation level markers** (`±0.00`, `+3.20`, `-1.50`) on `AUX::ANNOTATION::ANNO-SYMB` + `ANNO-TEXT` at finished floor levels (FFL), slabs, and roof peaks.
