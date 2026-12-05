---
type: decisión
status: vigente
fecha: 2026-11-09
pr: "#14"
tags: [skills, idioma, plugin]
summary: Las skills se llaman y se escriben en inglés, y su descripción lleva frases de activación en español; el agente responde en el idioma de quien escribe.
updated: 2026-12-05
---

# Skills en inglés con activación bilingüe

Volver a [[Decisiones]] · Arquitectura: [[Plugin video-studio]]

## Contexto
Las cinco skills se llamaban en español (`elegir-herramienta-video`, `identidad-visual`, `publicar-youtube`, `video-hablado`, `video-sin-cara`).

## Opciones
Duplicar cada skill por idioma, o una sola en inglés con frases de activación en los dos idiomas.

## Elección
Una sola: `choose-video-tool`, `visual-identity`, `publish-youtube`, `talking-video`, `faceless-video`. Plugin 0.2.0.

## Por qué
Vale para los dos públicos sin duplicar. Probado con `claude -p --plugin-dir`: seis peticiones (cinco en español, una en inglés) activaron la skill correcta.

## Consecuencias
Rompió a quien las invocaba por el nombre antiguo o las enlazaba a mano; el README lo avisa.

## Fuentes
- PR #14 (2026-11-09), `memory/learnings.md` (2026-11-08 [plugin])
