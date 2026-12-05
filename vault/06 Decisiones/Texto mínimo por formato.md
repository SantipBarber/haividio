---
type: decisión
status: vigente
fecha: 2026-11-11
pr: "#26"
tags: [legibilidad, diseño]
summary: El texto que importa va a 32 px o más en 1080p, el subtítulo explicativo a 40 px; 28 px es el mínimo de hyperframes check, no un objetivo.
updated: 2026-12-05
---

# Texto mínimo por formato

Volver a [[Decisiones]] · Calidad: [[Legibilidad]]

## Contexto
`hyperframes check` exige texto ≥ 28 px en 1080p. En un móvil en vertical, 28 px se ven a unos 6 px (crítica de diseño del vídeo de RAG, 2026-11-10).

## Elección
Unificado en el PR #26: 32 px para lo que importa, 40 px para el pie explicativo y 28 px como suelo.

## Por qué
La mayor parte del público ve los vídeos en el móvil, y el OCR no sirve para probar la legibilidad (lee mejor que una persona).

## Fuentes
- PR #26, `docs/style/identity.md` (tabla D, «Texto mínimo»), `memory/learnings.md` (2026-10-31 [legibilidad], 2026-11-10 [diseño])
