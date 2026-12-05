---
type: proceso
status: vigente
tags: [agentes, instalación]
summary: Cómo usar Haividio con Codex, OpenCode, pi y Cursor, dentro y fuera del repo, y qué se ha probado.
updated: 2026-12-05
---

# Otros agentes

Volver a [[Mapa del proyecto]] · Plugin: [[Plugin video-studio]] · Alcance: [[Alcance e idiomas]]

**Dentro del repo** basta abrir el agente en la raíz: lee `AGENTS.md` y encuentra las skills por `.agents/skills` o `.claude/skills`. pi pide confiar en el proyecto (`pi --approve`).

**Fuera del repo:** plugin de Claude Code, `pi install git:github.com/SantipBarber/haividio` o enlaces en `~/.agents/skills`. Los scripts con dependencias necesitan `uv`.

**Probado.** Claude Code (repo y plugin), pi 1.3 y OpenCode 2.2 encuentran las skills; con las skills autónomas, los tres ejecutan los scripts y paran si faltan (2026-11-24 y 25). **Sin probar:** Codex y Cursor (según su documentación leen `.agents/skills`). **Un vídeo completo solo se ha hecho con Claude Code.**

**Diferencias.** Los MCP los configura cada agente a su manera; las CLI funcionan igual. En Windows, los enlaces simbólicos pueden clonarse como texto ([[Windows]]).

## Fuentes
- `docs/other-agents.md`, PR #40–#42
