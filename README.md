<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" alt="Rhino - Arch — AI Skills for architecture" width="650">
</picture>

<br>

[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Release: v0.3-beta](https://img.shields.io/badge/release-v0.3--beta-D97706?style=flat-square)](https://github.com/victorgukovsky/rhino-arch/releases)
![Rhino 8 / 9](https://img.shields.io/badge/Rhino-8%20%2F%209-18181B?style=flat-square)
![Grasshopper 1](https://img.shields.io/badge/Grasshopper-1-18181B?style=flat-square)
![Skills: 10](https://img.shields.io/badge/skills-10-D61F1F?style=flat-square)
![Agent Skills](https://img.shields.io/badge/Agent_Skills-compatible-18181B?style=flat-square)

<br>

**English** · [Español](README.es.md)

</div>

<br>

Agent skills for architectural workflows in Rhino 8/9, Grasshopper 1, V-Ray, Blender, Affinity, physical fabrication, MEP compliance, and Obsidian design logs.

## Install

> **Prerequisite:** You need to install and connect the official **[Rhino MCP Platform](https://mcneel.github.io/RhinoAI/)** in **Rhino 8** or **Rhino 9** so your AI client can interact with Rhino and Grasshopper. See the setup guide for Rhino 8 and Rhino 9 at [mcneel.github.io/RhinoAI](https://mcneel.github.io/RhinoAI/).

### Antigravity

```bash
agy plugin install https://github.com/victorgukovsky/rhino-arch
```

### Claude Code

In your terminal:

```bash
claude plugin marketplace add victorgukovsky/rhino-arch
claude plugin install rhino-arch@rhino-arch
```

Or inside an active Claude Code session:

```text
/plugin marketplace add victorgukovsky/rhino-arch
/plugin install rhino-arch@rhino-arch
```

### Codex

```bash
npx skills add victorgukovsky/rhino-arch
```

*(Or clone the repository and copy `skills/` into `~/.codex/skills/` or `.agents/skills/`.)*

### OpenCode

```bash
npx skills add victorgukovsky/rhino-arch
```

*(Or clone the repository and copy `skills/` into `~/.config/opencode/skills/` or `.opencode/skills/`.)*

### Cursor

```bash
npx skills add victorgukovsky/rhino-arch
```

*(Or install as a Cursor plugin from this repository / copy `skills/` into `~/.cursor/skills/` or `.cursor/skills/`.)*

### Gemini CLI

```bash
gemini extensions install https://github.com/victorgukovsky/rhino-arch
```

## Requirements

The Rhino and Grasshopper skills are designed for **Rhino 8 or Rhino 9** (meter-based architectural models) and require the official **[Rhino MCP Platform](https://mcneel.github.io/RhinoAI/)** connected to your AI client so it can run Rhino/Grasshopper commands and inspect viewports.

- **Grasshopper**: `grasshopper-native-nodes` targets **Grasshopper 1** using native visual components and installed plugins (no Python/C# script blocks).
- **MEP**: `rhino-mep-installations` reads local regulatory codes (`.md` or `.pdf`) and optional block libraries (`.3dm` or `.dxf`) from `references/` or your active project before sizing pipes, slopes, circuits, or breakers.
- **2D / Diagrams / Fabrication / Rendering**: `rhino-2d-layouts`, `rhino-diagram-generator`, `rhino-fab-prep`, and `rhino-render-prep` prepare geometry and exports for ISO layouts, Affinity post-production, FDM 3D printing / laser cutting, V-Ray for Rhino, and Blender.
- **Obsidian**: `obsidian-arch-log` writes Spanish architectural design logs and discarded option records (`OPT1`–`OPT5`) to a local Obsidian vault linked to `.3dm` project files.

## Local References (`references/`)

Some skills — especially [`rhino-mep-installations`](skills/rhino-mep-installations/SKILL.md) — rely on technical standards that vary by country or municipality, so **local codes are not bundled in the repository**. You can add your own files inside `skills/<skill>/references/` (or in `normativas/` / `docs/` inside your project):

- **Regulatory code tables in `.md` *(recommended)*:** structured Markdown summaries extracted from your regulatory PDFs (for example: fixture/drainage unit tables, minimum pipe diameters and slopes, breaker ratings, AWG wire gauges, and conduit fill tables with chapter/table citations). This minimizes token usage and ensures exact traceability.
- **Regulatory manuals in `.pdf`:** supported as a fallback; the agent extracts only the specific tables or articles needed without loading entire manuals into context.
- **Symbol & block libraries in `.3dm` / `.dxf` *(optional)*:** you can place local MEP or architectural block libraries (valves, panels, luminaires, outlets, fixtures) so the agent inserts real blocks instead of drawing schematic fallback symbols. `.3dm` is preferred in Rhino because it preserves meter units, RSSA layers, colors, and print widths cleanly.

## Included skills

| Skill | Description | References |
| --- | --- | --- |
| [`rhino-rss-architecture`](skills/rhino-rss-architecture/SKILL.md) | Route 2D/3D geometry, materials, references, annotations, and design options to the RSSA Layer Standard v1.0 (`AUX`, `2D`, `3D`). | — |
| [`grasshopper-native-nodes`](skills/grasshopper-native-nodes/SKILL.md) | Build parametric Grasshopper 1 definitions using native visual components and installed plugins. | — |
| [`rhino-site-cleanup`](skills/rhino-site-cleanup/SKILL.md) | Clean imported DWG/DXF, QGIS, Cadmapper, and OpenTopography site plans, relocate coordinates to `(0,0,0)`, and build 3D terrain. | — |
| [`rhino-2d-layouts`](skills/rhino-2d-layouts/SKILL.md) | Automate dynamic plans, sections, elevations, and Layout architectural dimensioning (`ARCH-ISO-Layout`) with Clipping Sections/Drawings and scaled ISO Layouts (A3–A0). | [`references/`](skills/rhino-2d-layouts/references/) (`dimensioning-standards.md`) |
| [`rhino-mep-installations`](skills/rhino-mep-installations/SKILL.md) | Design, validate, and route potable water, sanitary drainage, and electrical installations against local `.md`/`.pdf` regulatory codes under RSSA layers. | [`references/`](skills/rhino-mep-installations/references/) (local codes `.md`/`.pdf` + blocks `.3dm`/`.dxf`) |
| [`rhino-diagram-generator`](skills/rhino-diagram-generator/SKILL.md) | Generate isometric, exploded axonometric, mass/void, and zoning diagrams with Make2D vector linework and aligned PNG underlays. | — |
| [`rhino-scene-optimizer`](skills/rhino-scene-optimizer/SKILL.md) | Optimize heavy scenes via block instancing, mesh reduction, bad/duplicate object cleanup, and purging. | — |
| [`rhino-render-prep`](skills/rhino-render-prep/SKILL.md) | Prepare NURBS models for native V-Ray rendering in Rhino and clean mesh export to Blender. | — |
| [`rhino-fab-prep`](skills/rhino-fab-prep/SKILL.md) | Validate watertight solids and scaled tolerances for FDM 3D printing and prepare color-coded 2D files for laser cutting. | — |
| [`obsidian-arch-log`](skills/obsidian-arch-log/SKILL.md) | Standardize architectural design logs, discarded options (`OPT1`–`OPT5`), and review checklists in Obsidian. | — |

## Scope

This plugin contains skills only, with no bundled MCP server, hooks, or background processes. When used with a Rhino MCP server or local file tools, model metadata, viewport captures, or vault notes you ask about are sent to the AI model you use.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding or updating skills, RSSA conventions, and pull requests.

## License

Licensed under the [MIT License](LICENSE).

Source: https://github.com/victorgukovsky/rhino-arch
