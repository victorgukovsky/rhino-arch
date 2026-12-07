---
name: obsidian-arch-log
description: Standardizes Spanish architectural design logs, discarded option records (OPT1–OPT5), and review checklists in the user's Obsidian vault, linked to Rhino (.3dm) files following PARA/Zettelkasten conventions. Use when documenting Rhino design decisions, iterations, or project reviews in Obsidian.
---

# Obsidian Architectural Design Log

Create and update architectural design logs, option comparisons, and review checklists in the user's local Obsidian vault, linked to Rhino (`.3dm`) files.

## 1. Vault Path & Safety (Mandatory)
- **Ask for Vault Path First**: Never assume or hardcode a local vault path. If the user has not provided their Obsidian vault path in the conversation or workspace configuration, ask for the vault path (and preferred project folder) before creating or editing any notes.
- **Respect Existing Vault Conventions**: If the vault includes its own conventions guide or frontmatter schema, read and follow it without overriding the user's established structure.
- **Propose Before Writing**: Always show the proposed note path, frontmatter, and content for approval before creating or modifying notes.
- **Language**: Write note content in **Spanish** by default (or match the user's language if requested), using concise prose and lists only when helpful.
- **Do Not Touch**: Never alter existing note content unless explicitly asked; never auto-clean, delete, or reorganize empty/unfinished notes; never modify `.obsidian/` configuration files while Obsidian is open.
- **Checklists**: Use standard Markdown checklists (`- [ ]`) inside project notes for design review lists.
- **Verify**: Read back any created/edited file to confirm accuracy.

## 2. Location, Naming & Frontmatter
- **Location**: Place inside the active project folder within the user's vault (e.g., `<Vault>/Proyectos/<Proyecto>/` or `<Vault>/Proyectos/<Semestre>/<Materia>/<Proyecto>/` for academic projects).
- **Naming & Type**:
  - Design log / review note: **No prefix** (e.g., `Bitácora de Diseño - <Proyecto>.md` or `Revisión DD-MM-YYYY.md`), `tipo: proyecto`.
  - Formal design alternative: prefix `PRO - `, `tipo: propuesta`.
- **Dates**: `YYYY-MM-DD` in YAML properties; `DD-MM-YYYY` in filenames; `DD/MM/YYYY` in prose.
- **YAML Frontmatter**:
  ```yaml
  ---
  tipo: proyecto
  proyecto: <Proyecto>
  estado: en curso
  fecha: YYYY-MM-DD
  rhino_file: <Archivo.3dm>
  ---
  ```
  *(Optional academic fields: `materia`, `semestre`. Valid `estado`: `borrador`, `en curso`, `pendiente`, `archivado`.)*

## 3. Standard Log Structure (in Spanish)
Structure each architectural log with:
1. **`# Decisiones de diseño`**: Date (`DD/MM/YYYY`), linked Rhino file/layer state, rationale, and source tags for normative data (`[N]` norma, `[G]` guía, `[E]` estimación).
2. **`# Opciones evaluadas y descartadas`**: Map directly to Rhino `OPT1…OPT5` sublayers (`rhino-rss-architecture`)—state what changed, why an option was retired (not deleted), and what carried forward.
3. **`# Lista de revisión`**: Actionable checklist (`- [ ]`) covering geometry, layers, layouts, and fabrication readiness before critiques/deliveries.
4. **`# Posibles notas atómicas (Zettelkasten)`**: Optional bullet list of reusable architectural insights worth extracting later into the vault's evergreen/Zettelkasten folder (never create separate cards without approval).
