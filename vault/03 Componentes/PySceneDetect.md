---
type: componente
status: vigente
etapa: verificación
licencia: BSD-3
tags: [planos, verificación]
summary: Detector de cambios de plano para sacar un fotograma por escena en check_render.
updated: 2026-12-05
---

# PySceneDetect

Volver a [[Componentes]] · Script: [[check_render]]

`ContentDetector` (umbral 27) no vio cortes entre escenas oscuras del vídeo de RAG; `AdaptiveDetector(adaptive_threshold=1.5, min_content_val=5)` los vio todos (2026-11-11). v0.7.3 de noviembre de 2026 según la investigación. También sirve de base para los shorts ([[Backlog]]).

## Fuentes
- `memory/learnings.md` (2026-11-11), informe `research/group-a.md`
