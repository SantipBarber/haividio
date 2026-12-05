---
type: calidad
status: vigente
tags: [legibilidad, diseño, móvil]
summary: Tamaños de texto en 1080p pensados para el móvil, y por qué ni el OCR ni hyperframes check bastan para probarlos.
updated: 2026-12-05
---

# Legibilidad

Volver a [[Calidad]] · Decisión: [[Texto mínimo por formato]] · Identidad: [[Identidad moderno oscuro con Geist]]

- **Mínimos:** 32 px para lo que importa, 40 px el pie explicativo, 28 px el suelo de `hyperframes check` (PR #26, 2026-11-11).
- **Por qué:** en 1080p, 28 px se ven a unos 6 px en un móvil en vertical (crítica del vídeo de RAG, 2026-11-10).
- **El OCR no lo prueba:** [[RapidOCR]] seguía leyendo letra de 28 px con la imagen a 360 px de ancho (2026-11-11). Sí sirve la altura de su caja para estimar el tamaño (1 a 1,2 veces en Geist).
- **Tiempo de lectura:** `line_unread` de HyperFrames avisa del texto que se va antes de poder leerse. En el vídeo de RAG, las escenas «Buscar» (5,4 s) y «¿Cuántos?» (6,9 s) se quedaron cortas con la voz clonada; se resolvió con pausas de 1,2 s.
- **Crítica de diseño:** la de impeccable sobre un vídeo sirvió para legibilidad en el móvil, encuadre, color y final; sus heurísticas de web no aplican (2026-11-10).

## Fuentes
- `docs/style/identity.md`, `memory/learnings.md` (2026-10-31 [legibilidad], 2026-11-10 [diseño], 2026-11-11 [verificación]), `memory/backlog.md` (vídeo de RAG)
