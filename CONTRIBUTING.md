# Contributing to Rhino Arch

Contributions are welcome! This repository maintains reusable architectural AI skills for Rhino 8/9, Grasshopper 1, visualization, fabrication, and project documentation.

> **Privacy reminder:** Never include client data, proprietary project `.3dm` files, local credentials, or personal vault paths/secrets in a pull request. Project-specific overrides belong in your local workspace.

## Adding or updating a skill

1. Fork or branch from `main` using a focused branch name (e.g., `feat/rhino-structural-grids` or `fix/fab-prep-tolerances`).
2. Add or edit the skill directory under `skills/<skill-name>/SKILL.md`.
3. Follow the [Agent Skills](https://agentskills.io) format:
   - Include valid YAML frontmatter with `name` (lowercase, hyphenated, matching the folder name) and a clear `description` explaining both *what* the skill does and *when* the agent should invoke it.
   - Keep instructions deterministic, concise, and verifiable in **meter-based Rhino 8/9** workflows.
   - Respect the **RSSA Layer Standard v1.0** (`AUX`, `2D`, `3D`) whenever creating or routing geometry.
   - For Grasshopper skills, prefer native Grasshopper 1 visual components and installed plugins over Python/C# script blocks.
4. Update the skill catalog table in both [`README.md`](README.md) and [`README.es.md`](README.es.md).
5. If adding new plugin metadata or assets, update [`plugin.json`](plugin.json) accordingly.
6. Open a pull request describing:
   - What workflow or issue the change addresses
   - Which Rhino / Grasshopper / downstream tools were tested
   - Any breaking changes to layer naming, export settings, or skill triggers

## Documentation ownership

- [`README.md`](README.md) / [`README.es.md`](README.es.md): overview, installation across AI clients, requirements, and skill catalog.
- [`skills/<name>/SKILL.md`](skills/): authoritative instructions executed by the AI agent.
- [`plugin.json`](plugin.json): Antigravity plugin manifest (name, version, description, logo).
- [`LICENSE`](LICENSE): MIT License terms.

Avoid duplicating detailed procedural rules across multiple files — link to the owning `SKILL.md` instead.
