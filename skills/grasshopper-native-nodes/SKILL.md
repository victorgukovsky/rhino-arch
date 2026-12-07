---
name: grasshopper-native-nodes
description: Builds parametric definitions in Grasshopper 1 using optimal native visual components and installed plugins, strictly avoiding Python/C# script blocks. Use whenever creating, editing, or automating Grasshopper definitions.
---

# Grasshopper Native Nodes (GH1)

Build clean, visually editable Grasshopper 1 (`g1_*`) definitions using the most optimal native components and installed plugins. **Never** use Python, C#, or VB script components unless the user explicitly asks for code.

## 1. Target Environment & Installed Plugins
- **Engine**: Grasshopper 1 (`g1_start`, `g1_search_components`, `g1_place_component`, `g1_place_slider`, `g1_connect`, `g1_apply_graph`, `g1_solve_graph`).
- **Installed Plugins** *(prefer these whenever they solve a task more simply or with fewer nodes than native components)*:
  - **Pufferfish**: Tweening, blending, advanced curve/surface/mesh transformations.
  - **Kangaroo**: Physics, form-finding, relaxation, constraints.
  - **LunchBox**: Paneling, grids, structural/architectural subdivisions, math surfaces.
  - **Weaverbird**: Mesh subdivision, thickening, smoothing, duals.
  - **Ladybug**: Environmental, solar, radiation, and climate analysis.
  - **Sunglasses**: Canvas display/readability helper (never required for geometry logic).

## 2. Canvas & Graph Construction Rules
1. **Optimal Component Selection**: Choose the most direct, minimal-node native (or installed plugin) components for the task rather than over-complicating with basic primitives.
2. **Visual Parameters First**: Expose key inputs on the left using `Number Slider` (with realistic min/max/decimals) and `Value List` for discrete options.
3. **Document with Panels**: Use `Panel` components for constants, labels, section headers, and intermediate inspection outputs.
4. **Data Trees**: Manage lists and trees explicitly using native tree/list nodes (`Flip Matrix`, `Graft`, `Flatten`, `Shift List`, `Weave`, `Dispatch`, etc.)—verify tree matching before connecting downstream geometry.
5. **Left-to-Right Flow**: Arrange `Inputs` → `Logic/Math` → `Geometry Generation` → `Outputs/Panels` cleanly from left to right.
6. **Verify Before Solving**: Use `g1_describe_component` to check exact input/output parameter names before wiring with `g1_connect` or `g1_connect_many`, then run `g1_solve_graph`.
