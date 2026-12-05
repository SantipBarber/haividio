---
type: decisión
status: vigente
fecha: 2026-11-12
pr: "#33"
tags: [proceso, changelog]
summary: Cada cambio va en su PR, que añade su línea a los dos changelogs y quita de «Pendiente» lo que resuelve.
updated: 2026-12-05
---

# Un PR por tema con su línea de changelog

Volver a [[Decisiones]] · Proceso: [[Flujo de desarrollo]]

**Elección.** Un PR por tema, fusionado con squash según se prueba. Desde el PR #33, cada PR añade su línea a `CHANGELOG.md` y `CHANGELOG.en.md` en «Sin publicar»; al subir la versión del plugin, esa sección pasa a la versión con fecha.

**Por qué.** La lista viva de pendientes queda en un sitio visible (changelog y `docs/testing.md`) y cada versión dice qué trae.

## Fuentes
- PR #33, `AGENTS.md` («Changelog»), `CONTRIBUTING.md`
