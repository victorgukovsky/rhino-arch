---
name: rhino-mep-installations
description: Designs, validates, and routes potable water (aguas blancas), sanitary drainage (aguas negras), and electrical installations in meter-based Rhino 9 models aligned with the RSSA (AUX, 2D, 3D) template. Reads local .md or .pdf regulatory codes before sizing pipes, slopes, circuits, or breakers. Use when planning MEP layouts, sizing networks, or checking code compliance in Rhino.
---

# Rhino MEP Installations & Code Compliance (RSSA)

Validate hydraulic, sanitary, and electrical calculations against local regulatory documents (`.md` or `.pdf`) before creating or modifying geometry in Rhino (modeled in **meters**). Route all outputs strictly inside the `AUX`, `2D`, and `3D` hierarchy from `rhino-rss-architecture`.

## 1. Regulatory Code Lookup (`.md` & `.pdf`)
Before sizing pipes, slopes, fixture units, circuits, or wire gauges, search for local standards in this priority order:
1. **Skill References**: `rhino-mep-installations/references/` (`.md` and `.pdf` files).
2. **Active Project Workspace**: `docs/`, `normativas/`, or project root.
3. **Token-Efficient Reading**:
   - Prefer structured `.md` summary tables first.
   - For `.pdf` codes (e.g., Gaceta Oficial 4.044, COVENIN 200, NEC), extract only the specific tables/articles needed—never load entire manuals into context.
4. **Traceability & Fallback**:
   - Cite the exact filename, article, or table used for every sizing decision before running Rhino commands.
   - **Never fabricate code articles.** If no reference file is found, label baseline defaults explicitly as `[E]` (estimate/baseline) and ask the user to add their `.md`/`.pdf` code to `references/` for strict verification.

## 2. System Engineering Rules

### Potable Water (Aguas Blancas)
- Compute fixture units (Hunter method) per branch/riser from the loaded table before sizing (`1/2"`, `3/4"`, `1"`, etc.).
- Separate cold and hot water lines cleanly; include shut-off valves (`llaves de paso`) at each wet-room entry.
- Check daily water demand and storage tank/pump sizing when requested.

### Sanitary Drainage & Venting (Aguas Negras)
- Size horizontal branches and vertical stacks by accumulated drainage fixture units from the loaded code.
- Apply minimum slopes by diameter (baseline: `2%` for `2"`–`3"`, `1%` for `4"+`, unless overridden by code).
- **Hydraulic Geometry**: Prohibit `90°` horizontal bends and sanitary tees on horizontal runs; use `45°` wyes (`Y`), cleanouts (`tapones de limpieza`), and inspection boxes (`tanquillas`) at direction changes and code-mandated spacing.
- Include parallel vent stacks (`reventilación`) to protect trap seals.

### Electrical (Iluminación y Tomacorrientes)
- Separate lighting, general receptacles, and dedicated high-load circuits (HVAC, water heater, kitchen appliances).
- Respect per-circuit load/outlet limits, breaker ratings (`15A` lighting, `20A` outlets), AWG gauges (`#14`, `#12`, `#10`), and `40%` max conduit fill.
- Standard mounting heights (in `m`): switches `1.10–1.20 m`, general outlets `0.30–0.40 m`, wet-area GFCI outlets `1.10 m`; verify clearances from water sources.

## 3. RSSA Layer Routing (Exact Paths)
Never create new root layers. Use full `Root::Parent::Layer` paths (`::` nesting):
- **2D Plan Linework (`2D::PLAN` — Title-Case MEP extensions)**:
  - `2D::PLAN::PLAN-Mep-Water` (`#0077CC`, `0.25`): Potable water lines (solid = cold, dashed = hot).
  - `2D::PLAN::PLAN-Mep-Sanitary` (`#2E8B57`, `0.25`): Drainage pipes, slope arrows, and vents.
  - `2D::PLAN::PLAN-Mep-Elec` (`#D9381E`, `0.18`): Circuit arcs (`Arc 3Pt`) linking switches, luminaires, and outlets.
- **3D Piping & Conduits (`3D::MATERIAL`, `DEFAULT` print width)**:
  - Route 3D runs to `3D::MATERIAL::MATL-Metal` (`#797979`) or open Title-Case extension `3D::MATERIAL::MATL-PVC` (`#C8D6E5`). Use Rhino **Groups** to bundle multi-part MEP assemblies by system instead of creating extra layers.
- **Symbols (`AUX::SYMBOLS`, `DEFAULT`)**:
  - Check `references/` or the active project for local `.3dm` (preferred, preserves meter units and RSSA layers) or `.dxf` block libraries first; insert matching reusable blocks (valves, cleanouts, panels, switches, outlets, luminaires) on `AUX::SYMBOLS::Symbols-MEP` (`#000000`), keeping block internals clean. If no block library is present, draw clean schematic symbols as fallback.
- **Annotations (`AUX::ANNOTATION`, `#1C7ED6`, `0.13`)**:
  - Pipe diameters, slopes, circuit IDs, and load schedules → `AUX::ANNOTATION::ANNO-TEXT` and `AUX::ANNOTATION::ANNO-SYMB`.
- **Construction Guides (`AUX::REFERENCES`, `NO PRINT`)**:
  - Centerlines and Grasshopper routing curves → `AUX::REFERENCES::REF-CNST` (`#000000`, `NO PRINT`).

## 4. Execution Workflow
1. Inspect the active Rhino plan/model and check `references/` for local `.md`/`.pdf` codes.
2. Output a concise compliance summary (fixture units, pipe diameters, slopes, circuit breakdown, cited sources, and any violations).
3. Create/route geometry in Rhino on the exact `::` paths above, grouping multi-part assemblies with Rhino Groups.
