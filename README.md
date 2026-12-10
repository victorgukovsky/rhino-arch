<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" alt="Rhino - Arch — AI Skills for architecture" width="650">
</picture>

<br>

[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Release: v0.2-beta](https://img.shields.io/badge/release-v0.2--beta-D97706?style=flat-square)](https://github.com/victorgukovsky/rhino-arch/releases)
![Rhino 8 / 9](https://img.shields.io/badge/Rhino-8%20%2F%209-18181B?style=flat-square)
![Grasshopper 1](https://img.shields.io/badge/Grasshopper-1-18181B?style=flat-square)
![Skills: 10](https://img.shields.io/badge/skills-10-D61F1F?style=flat-square)
![Agent Skills](https://img.shields.io/badge/Agent_Skills-compatible-18181B?style=flat-square)

<br>

**English** · [Español](README.es.md)

</div>

<br>

Agent skills for architectural workflows in Rhino 8/9, Grasshopper 1, V-Ray, Blender, Affinity, physical fabrication, and Obsidian design logs.

## Install

> **Prerequisite:** You need to install and connect the official **[Rhino MCP Platform](https://mcneel.github.io/RhinoAI/)** in **Rhino 8** or **Rhino 9** so your AI client can interact with Rhino and Grasshopper. See the setup guide for Rhino 8 and Rhino 9 at [mcneel.github.io/RhinoAI](https://mcneel.github.io/RhinoAI/).

In **Antigravity**, run:

```bash
agy plugin install https://github.com/victorgukovsky/rhino-arch
```

In **Claude Code**, **Cursor**, **Codex**, or any [Agent Skills](https://agentskills.io)-compatible client, install with the `skills` CLI:

```bash
npx skills add victorgukovsky/rhino-arch
```

Or install manually by cloning this repository and copying `skills/` into your agent's skills directory:

- **Antigravity**: `~/.gemini/config/plugins/rhino-arch/` (full repo) or `~/.gemini/antigravity/skills/`
- **Claude Code**: `~/.claude/skills/` or `.claude/skills/`
- **Cursor**: `~/.cursor/skills/` or `.cursor/skills/`
- **Codex**: `~/.codex/skills/` or `.agents/skills/`

## Requirements

The Rhino and Grasshopper skills are designed for **Rhino 8 or Rhino 9** (meter-based architectural models) and require the official **[Rhino MCP Platform](https://mcneel.github.io/RhinoAI/)** connected to your AI client so it can run Rhino/Grasshopper commands and inspect viewports.

- **Grasshopper**: `grasshopper-native-nodes` targets **Grasshopper 1** using native visual components and installed plugins (no Python/C# script blocks).
- **2D / Diagrams / Fabrication / Rendering**: `rhino-2d-layouts`, `rhino-diagram-generator`, `rhino-fab-prep`, and `rhino-render-prep` prepare geometry and exports for ISO layouts, Affinity post-production, FDM 3D printing / laser cutting, V-Ray for Rhino, and Blender.
- **Obsidian**: `obsidian-arch-log` writes Spanish architectural design logs and discarded option records (`OPT1`–`OPT5`) to a local Obsidian vault linked to `.3dm` project files.

## Included skills

| Skill | Description |
| --- | --- |
| [`rhino-rss-architecture`](skills/rhino-rss-architecture/SKILL.md) | Route 2D/3D geometry, materials, references, annotations, and design options to the RSSA Layer Standard v1.0 (`AUX`, `2D`, `3D`). |
| [`grasshopper-native-nodes`](skills/grasshopper-native-nodes/SKILL.md) | Build parametric Grasshopper 1 definitions using native visual components and installed plugins. |
| [`rhino-site-cleanup`](skills/rhino-site-cleanup/SKILL.md) | Clean imported DWG/DXF, QGIS, Cadmapper, and OpenTopography site plans, relocate coordinates to `(0,0,0)`, and build 3D terrain. |
| [`rhino-2d-layouts`](skills/rhino-2d-layouts/SKILL.md) | Automate dynamic plans, sections, elevations, and Layout architectural dimensioning (`ARCH-ISO-Layout`) with Clipping Sections/Drawings and scaled ISO Layouts (A3–A0). |
| [`rhino-mep-installations`](skills/rhino-mep-installations/SKILL.md) | Design, validate, and route potable water, sanitary drainage, and electrical installations against local `.md`/`.pdf` regulatory codes under RSSA layers. |
| [`rhino-diagram-generator`](skills/rhino-diagram-generator/SKILL.md) | Generate isometric, exploded axonometric, mass/void, and zoning diagrams with Make2D vector linework and aligned PNG underlays. |
| [`rhino-scene-optimizer`](skills/rhino-scene-optimizer/SKILL.md) | Optimize heavy scenes via block instancing, mesh reduction, bad/duplicate object cleanup, and purging. |
| [`rhino-render-prep`](skills/rhino-render-prep/SKILL.md) | Prepare NURBS models for native V-Ray rendering in Rhino and clean mesh export to Blender. |
| [`rhino-fab-prep`](skills/rhino-fab-prep/SKILL.md) | Validate watertight solids and scaled tolerances for FDM 3D printing and prepare color-coded 2D files for laser cutting. |
| [`obsidian-arch-log`](skills/obsidian-arch-log/SKILL.md) | Standardize architectural design logs, discarded options (`OPT1`–`OPT5`), and review checklists in Obsidian. |

## Scope

This plugin contains skills only, with no bundled MCP server, hooks, or background processes. When used with a Rhino MCP server or local file tools, model metadata, viewport captures, or vault notes you ask about are sent to the AI model you use.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding or updating skills, RSSA conventions, and pull requests.

## License

Licensed under the [MIT License](LICENSE).

Source: https://github.com/victorgukovsky/rhino-arch
