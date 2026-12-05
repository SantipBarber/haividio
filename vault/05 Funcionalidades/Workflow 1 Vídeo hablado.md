---
type: funcionalidad
status: hecho
fecha: 2026-10-31
tags: [workflow, tomas]
aliases: [01-talking-video]
summary: Quitar errores, silencios y muletillas de tomas a cámara con video-use; sale edit/final.mp4.
updated: 2026-12-05
---

# Workflow 1 Vídeo hablado

Volver a [[Funcionalidades]] · Skill: [[talking-video]] · Componente: [[video-use]]

**Pasos (video-use).** Transcribir con ElevenLabs Scribe → empaquetar (~12 KB de texto) → razonar (el agente lee texto, no ve vídeo) → EDL → render con cortes en límites de palabra y fundidos de 30 ms → subtítulos → autorrevisión (hasta 3 correcciones). Salida en `edit/final.mp4` y memoria en `edit/project.md`.

**Límites.** Muy bueno con contenido hablado, menos fino en montajes puramente visuales; depende de ElevenLabs para transcribir (la transcripción local está en el [[Backlog]]). Ver [[detect_glitches]] para buscar microcortes después.

**Estado.** Documentado; no hay un vídeo hablado hecho con él en `videos/` (a 2026-12-05).

## Fuentes
- `docs/workflows/01-talking-video.md`, `docs/tools.md`
