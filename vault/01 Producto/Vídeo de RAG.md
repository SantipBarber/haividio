---
type: producto
status: hecho
fecha: 2026-11-14
tags: [vídeo, rag, ejemplo]
aliases: [¿RAG ha muerto?]
summary: El vídeo de referencia y banco de pruebas - «¿RAG ha muerto?», sin cara, 18 composiciones, v2 publicada (6:17).
updated: 2026-12-05
---

# Vídeo de RAG

Volver a [[Usuarios y casos de uso]] · Hitos: [[H02 Primer vídeo de RAG]] · [[H06 Primer vídeo publicado]] · [[H08 Changelog y vídeo de RAG v2]]

**Ficha.** «¿RAG ha muerto? Lo que se usa de verdad en 2026» (título en YouTube según `publishing.md`). Sin cara, 1920×1080, carpeta `videos/2026-10-31-rag-2026/`. v2 publicada el 2026-11-14 (https://youtu.be/yOc2rTw593o), con subtítulos en español y contenido sintético declarado.

**Versiones.**
| Versión | Duración | Fecha | Estado |
|---|---|---|---|
| Borrador con voz «Daniel» | 7:58 | 2026-11-01 | interno |
| Voz clonada + música | 6:13 | 2026-11-01 | compartido para opiniones |
| v1 con `eleven_v4` | 6:42 | 2026-11-10 | publicado y retirado el 2026-11-14 |
| v2 | 6:17 | 2026-11-14 | publicado (vigente) |

**Cómo está hecho.** Guion con fuentes (`script.md`, `sources.md`), fotogramas en [[Pencil]] (`design/scene3.pen`), 18 composiciones de [[HyperFrames]] montadas por [[build_root]], voz clonada con [[ElevenLabs]], música con [[duck_music]], SRT con [[make_captions]], miniatura como composición (`thumbnail/`).

**Capítulos (v2).** 0:00 ¿RAG ha muerto? · 0:24 El problema · 1:14 RAG clásico · 2:22 Por qué falla · 2:49 Búsqueda híbrida · 3:22 Recuperación contextual · 3:52 GraphRAG · 4:21 Agentic RAG · 5:02 Contexto largo · 5:33 Cómo elegir.

**Cifras v2.** −14,3 LUFS, pico −1,6 dB; ~169 palabras/min (155 en la v1); voz ~22 dB sobre la música.

**Lecciones.** [[Fuente primaria para cada afirmación]] (la cifra de «500 páginas» pasa a ~300 en español técnico); [[Portada como primer fotograma]]; [[Empalmar en vez de regenerar]].

**Pendiente.** Fuente primaria de la escena 1, ritmo de escenas largas, más pantallas para principiantes, embeddings reales ([[Backlog]]). Ningún agente ha oído ni visto la v2 en movimiento.

**Uso como banco de pruebas.** Todas las pruebas de `docs/testing.md` lo usan ([[Plan de pruebas]]).

## Fuentes
- `videos/2026-10-31-rag-2026/README.md`, `REVIEW.md`, `publishing.md`, `videos/README.md`, PR #18, #37
