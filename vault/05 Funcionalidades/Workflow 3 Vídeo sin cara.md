---
type: funcionalidad
status: hecho
fecha: 2026-10-31
tags: [workflow, sin-cara]
aliases: [03-faceless-video]
summary: Explicativo animado con voz en off, de la investigación a la publicación; probado con el vídeo de RAG.
updated: 2026-12-05
---

# Workflow 3 Vídeo sin cara

Volver a [[Funcionalidades]] · Skill: [[faceless-video]] · Arquitectura: [[Pipeline de un vídeo sin cara]]

**Pasos.** Investigación y guion por escenas (`script.md`, voz + descripción visual) → **aprobación** → voz con [[ElevenLabs]] → escenas sincronizadas con la voz en `animations/` → render → SRT y capítulos con [[make_captions]] → miniatura, título y descripción (`publishing.md`) → [[Workflow 4 Publicar en YouTube]].

**Probado.** Con el [[Vídeo de RAG]] (v2 publicada el 2026-11-14, 6:17).

## Fuentes
- `docs/workflows/03-faceless-video.md`
