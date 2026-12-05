---
type: calidad
status: vigente
tags: [render, rendimiento]
summary: Tiempos y bitrates medidos al renderizar con HyperFrames en el Mac.
updated: 2026-12-05
---

# Tiempos de render

Volver a [[Calidad]] · Componente: [[HyperFrames]]

| Qué | Duración | Tiempo | Fecha |
|---|---|---|---|
| Escena de prueba, 1080p30, captura por software | 26 s | ~1 min | 2026-10-31 |
| Vídeo de RAG completo, 1080p30, GPU | 7:58 | 2 min 49 s (32 MB) | 2026-11-01 |
| Vídeo de RAG con audio, GPU | 6:13 | 1 min 58 s | 2026-11-01 |
| Borrador desde storyboard de Pencil | 18 s | — | 2026-11-11 |

- **Bitrate:** `-q delivery` dio 0,5 Mbps en escenas planas oscuras; con `--video-bitrate 8M`, 1,5 Mbps (el codificador no llena más). Para YouTube, pedir siempre el bitrate (2026-11-14).
- **Para iterar:** `npx hyperframes snapshot --at 1,5,10` y revisar `contact-sheet.jpg` antes de renderizar.
- Antes de un render pesado, mirar qué hay en marcha en el Mac.

## Fuentes
- `memory/learnings.md` (2026-10-31 [render], 2026-11-01 [render], 2026-11-14 [render]), `docs/testing.md`
