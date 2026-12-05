---
type: decisión
status: vigente
tags: [publicar, youtube, seguridad]
summary: Nunca se sube a YouTube sin confirmación explícita, y siempre como privado u oculto salvo que se pida otra cosa.
updated: 2026-12-05
---

# Subir como privado u oculto

Volver a [[Decisiones]] · Skill: [[publish-youtube]]

**Regla.** Ningún agente sube sin confirmación; por defecto, privado u oculto. Antes de subir se revisa qué se ve en pantalla (datos personales, de clientes, claves, rutas): un enlace oculto se reenvía sin control (PR #17).

**Por qué.** Un proyecto de Google Cloud sin auditar puede dejar los vídeos subidos por la API privados y bloqueados; se prueba antes con un vídeo corto. Y publicar es difícil de deshacer.

**Comprobación.** [[check_publishing]] `result` avisa si YouTube dejó otra visibilidad.

## Fuentes
- `AGENTS.md` («Reglas»), `docs/tools.md` §3, PR #17
