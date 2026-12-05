---
type: hito
status: hecho
fecha: 2026-12-05
pr: "#45"
tags: [plugin, skills, contexto]
summary: Plugin 0.5.2 - las cabeceras de las seis skills bajan de 3.290 a 2.037 caracteres con la misma activación; se descarta la CLI.
updated: 2026-12-05
---

# H11 Cabeceras cortas y plugin 0.5.2

Volver a [[Hitos]] · Anterior: [[H10 Fase 1 y plugin 0.5.1]] · Decisión: [[Cabeceras cortas en vez de una CLI]]

**Qué.** Que instalar el plugin cueste menos contexto: las descripciones de las seis skills, lo único que el agente carga en cada sesión, pasan de 3.290 a 2.037 caracteres (−38 %, de unos 850 a unos 520 tokens).

**Probado.** Claude Code (Sonnet), carpetas vacías, 18 encargos en español sin nombrar la skill: 36 de 36 con las cabeceras nuevas y 18 de 18 con las anteriores; dos encargos ajenos al vídeo no cargan ninguna ([[Pruebas pendientes]]).

**Queda.** La misma prueba con pi y OpenCode.

## Fuentes
- `CHANGELOG.md` (Sin publicar, 0.5.2), `docs/testing.md` («Cabeceras cortas de las seis skills»), `memory/learnings.md`
