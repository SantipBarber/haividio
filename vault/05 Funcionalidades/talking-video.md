---
type: funcionalidad
status: hecho
fecha: 2026-10-31
pr: "#14"
tags: [skill, tomas]
aliases: [video-hablado]
summary: Skill que edita vídeos de alguien hablando con video-use - silencios, errores, muletillas, color, subtítulos y animaciones.
updated: 2026-12-05
---

# talking-video

Volver a [[Funcionalidades]] · Flujos: [[Workflow 1 Vídeo hablado]] · [[Workflow 2 Animaciones]] · Componente: [[video-use]]

**Qué hace.** Edita tomas a cámara o en voz en off (talking-head, tutoriales, entrevistas): quita silencios, errores, muletillas y repeticiones, corrige color, pone subtítulos y animaciones sincronizadas con lo que se dice.

**Se activa con** «edita mis tomas», «quita los silencios», «quita las muletillas», «ponle subtítulos», «vídeo hablando a cámara».

**Lleva.** [[detect_glitches]] en `scripts/` desde la 0.5.0. Es la única skill sin `references/`.

## Fuentes
- `plugins/video-studio/skills/talking-video/SKILL.md`, PR #42
