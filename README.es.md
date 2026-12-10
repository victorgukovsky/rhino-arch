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

[English](README.md) · **Español**

</div>

<br>

Skills de agentes de IA para flujos de trabajo arquitectónicos en Rhino 8/9, Grasshopper 1, V-Ray, Blender, Affinity, fabricación física, instalaciones MEP y bitácoras de diseño en Obsidian.

## Instalación

> **Prerrequisito:** Necesitas instalar y conectar la **[Rhino MCP Platform](https://mcneel.github.io/RhinoAI/)** oficial en **Rhino 8** o **Rhino 9** para que tu agente de IA pueda interactuar con Rhino y Grasshopper. Consulta la guía de conexión para Rhino 8 y Rhino 9 en [mcneel.github.io/RhinoAI](https://mcneel.github.io/RhinoAI/).

### Antigravity

```bash
agy plugin install https://github.com/victorgukovsky/rhino-arch
```

### Claude Code

En tu terminal:

```bash
claude plugin marketplace add victorgukovsky/rhino-arch
claude plugin install rhino-arch@rhino-arch
```

O dentro de una sesión activa de Claude Code:

```text
/plugin marketplace add victorgukovsky/rhino-arch
/plugin install rhino-arch@rhino-arch
```

### Codex

```bash
npx skills add victorgukovsky/rhino-arch
```

*(O clona el repositorio y copia `skills/` en `~/.codex/skills/` o `.agents/skills/`.)*

### OpenCode

```bash
npx skills add victorgukovsky/rhino-arch
```

*(O clona el repositorio y copia `skills/` en `~/.config/opencode/skills/` o `.opencode/skills/`.)*

### Cursor

```bash
npx skills add victorgukovsky/rhino-arch
```

*(O instala como plugin de Cursor desde este repositorio / copia `skills/` en `~/.cursor/skills/` o `.cursor/skills/`.)*

### Gemini CLI

```bash
gemini extensions install https://github.com/victorgukovsky/rhino-arch
```

## Requisitos

Las skills de Rhino y Grasshopper están diseñadas para **Rhino 8 o Rhino 9** (modelos arquitectónicos en metros) y requieren tener conectada la **[Rhino MCP Platform](https://mcneel.github.io/RhinoAI/)** oficial con tu cliente de IA para ejecutar comandos de Rhino/Grasshopper e inspeccionar viewports.

- **Grasshopper**: `grasshopper-native-nodes` apunta a **Grasshopper 1** usando componentes visuales nativos y plugins instalados (sin bloques de script en Python/C#).
- **MEP**: `rhino-mep-installations` lee normativas locales (`.md` o `.pdf`) y librerías opcionales de bloques (`.3dm` o `.dxf`) desde `references/` o tu proyecto activo antes de dimensionar tuberías, pendientes, circuitos o breakers.
- **2D / Diagramas / Fabricación / Render**: `rhino-2d-layouts`, `rhino-diagram-generator`, `rhino-fab-prep` y `rhino-render-prep` preparan geometría y exportaciones para planos ISO, postproducción en Affinity, impresión 3D FDM / corte láser, V-Ray para Rhino y Blender.
- **Obsidian**: `obsidian-arch-log` genera bitácoras arquitectónicas en español y registro de opciones descartadas (`OPT1`–`OPT5`) en un vault local de Obsidian vinculado a archivos `.3dm`.

## Referencias locales (`references/`)

Algunas skills —especialmente [`rhino-mep-installations`](skills/rhino-mep-installations/SKILL.md)— dependen de normativas técnicas que varían según el país o municipio, por lo que **no se incluyen en el repositorio**. Puedes agregar tus propios archivos en `skills/<skill>/references/` (o en `normativas/` / `docs/` dentro de tu proyecto):

- **Tablas de normativas en `.md` *(recomendado)*:** resúmenes estructurados en Markdown extraídos de tus PDFs normativos (por ejemplo: tablas de unidades de gasto/descarga, diámetros mínimos, pendientes, capacidad de breakers, calibres AWG y llenado de conduit, citando capítulo y tabla). Consumen muy pocos tokens y garantizan trazabilidad exacta.
- **Manuales normativos en `.pdf`:** admitidos como respaldo; el agente extrae únicamente las tablas o artículos necesarios sin cargar el manual completo al contexto.
- **Librerías de simbología y bloques en `.3dm` / `.dxf` *(opcional)*:** puedes incluir bloques locales MEP o arquitectónicos (válvulas, tableros, luminarias, tomacorrientes, piezas sanitarias) para insertar bloques reales en lugar de simbología esquemática. En Rhino se recomienda `.3dm` porque conserva unidades en metros, capas RSSA, colores y grosores de impresión.

## Skills incluidas

| Skill | Descripción | Referencias |
| --- | --- | --- |
| [`rhino-rss-architecture`](skills/rhino-rss-architecture/SKILL.md) | Organiza geometría 2D/3D, materiales, referencias, anotaciones y opciones de diseño bajo el estándar de capas RSSA v1.0 (`AUX`, `2D`, `3D`). | — |
| [`grasshopper-native-nodes`](skills/grasshopper-native-nodes/SKILL.md) | Construye definiciones paramétricas en Grasshopper 1 usando componentes visuales nativos y plugins instalados. | — |
| [`rhino-site-cleanup`](skills/rhino-site-cleanup/SKILL.md) | Limpia planos de emplazamiento importados (DWG/DXF, QGIS, Cadmapper, OpenTopography), reubica coordenadas a `(0,0,0)` y genera terreno 3D. | — |
| [`rhino-2d-layouts`](skills/rhino-2d-layouts/SKILL.md) | Automatiza plantas, secciones, alzados dinámicos y acotado arquitectónico en Layout (`ARCH-ISO-Layout`) con Clipping Sections/Drawings y láminas ISO escaladas (A3–A0). | [`references/`](skills/rhino-2d-layouts/references/) (`dimensioning-standards.md`) |
| [`rhino-mep-installations`](skills/rhino-mep-installations/SKILL.md) | Diseña, valida y traza instalaciones de aguas blancas, aguas negras y electricidad según normativas locales `.md`/`.pdf` bajo el estándar de capas RSSA. | [`references/`](skills/rhino-mep-installations/references/) (normativas locales `.md`/`.pdf` + bloques `.3dm`/`.dxf`) |
| [`rhino-diagram-generator`](skills/rhino-diagram-generator/SKILL.md) | Genera diagramas isométricos, axonométricos explotados, lleno/vacío y zonificación con vectores Make2D y bases PNG alineadas. | — |
| [`rhino-scene-optimizer`](skills/rhino-scene-optimizer/SKILL.md) | Optimiza escenas pesadas mediante bloques instanciados, reducción de mallas, limpieza de objetos duplicados/dañados y purga. | — |
| [`rhino-render-prep`](skills/rhino-render-prep/SKILL.md) | Prepara modelos NURBS para render nativo con V-Ray en Rhino y exportación limpia de mallas hacia Blender. | — |
| [`rhino-fab-prep`](skills/rhino-fab-prep/SKILL.md) | Valida sólidos cerrados y tolerancias escaladas para impresión 3D FDM y prepara archivos 2D codificados por color para corte láser. | — |
| [`obsidian-arch-log`](skills/obsidian-arch-log/SKILL.md) | Estandariza bitácoras de diseño arquitectónico, opciones descartadas (`OPT1`–`OPT5`) y listas de revisión en Obsidian. | — |

## Alcance

Este plugin contiene únicamente skills, sin servidor MCP integrado, hooks ni procesos en segundo plano. Cuando se usa junto con un servidor MCP de Rhino o herramientas de archivos locales, los metadatos del modelo, capturas de viewport o notas del vault que consultes se envían al modelo de IA que estés utilizando.

## Contribuir

Las contribuciones son bienvenidas. Consulta [CONTRIBUTING.md](CONTRIBUTING.md) para ver cómo agregar o mejorar una skill, las convenciones del estándar RSSA y el flujo de pull requests.

## Licencia

Distribuido bajo la licencia [MIT](LICENSE).

Fuente: https://github.com/victorgukovsky/rhino-arch
