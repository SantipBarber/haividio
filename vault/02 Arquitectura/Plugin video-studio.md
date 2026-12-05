---
type: arquitectura
status: vigente
tags: [plugin, skills, distribución]
aliases: [video-studio]
summary: El plugin video-studio 0.5.0 del marketplace haividio - seis skills y cómo llega a cada agente.
updated: 2026-12-05
---

# Plugin video-studio

Volver a [[Arquitectura general]] · Skills: [[Funcionalidades]] · Distribución: [[Distribución]]

**Identidad.** Marketplace `haividio` (`.claude-plugin/marketplace.json`) con el plugin `video-studio` 0.5.0, MIT (`plugins/video-studio/.claude-plugin/plugin.json`). La versión se sube en los dos ficheros a la vez.

**Skills (6).** [[choose-video-tool]] · [[talking-video]] · [[faceless-video]] · [[visual-identity]] · [[publish-youtube]] · [[pencil-to-hyperframes]] (desde la 0.3.0). Cuerpo en inglés y activación bilingüe ([[Skills en inglés con activación bilingüe]]).

**Cómo llega a cada agente.**
| Dónde | Cómo |
|---|---|
| Dentro del repo | `.claude/skills` y `.agents/skills` → `plugins/video-studio/skills` (enlaces) |
| Claude Code fuera | `claude plugin marketplace add SantipBarber/haividio` + `claude plugin install video-studio@haividio` |
| pi fuera | `pi install git:github.com/SantipBarber/haividio` (campo `pi.skills` de `package.json`) |
| Codex, OpenCode, Cursor fuera | enlaces en `~/.agents/skills` |

**Validación.** `claude plugin validate .` desde la raíz antes de fusionar. Activación: `claude -p … --plugin-dir plugins/video-studio` con el plugin instalado desactivado y buscar la llamada a `Skill` (2026-11-08).

**Versiones.** Ver [[Hitos]].

## Fuentes
- `.claude-plugin/marketplace.json`, `plugin.json`, `package.json`, `docs/other-agents.md`, `memory/learnings.md` (2026-11-08)
