---
type: hito
status: hecho
fecha: 2026-11-01
tags: [vídeo, voz, hyperframes]
summary: El vídeo de RAG completo en un día: 18 composiciones sincronizadas por palabra, voz clonada, música, efectos y −14 LUFS.
updated: 2026-12-05
---

# H02 Primer vídeo de RAG

Volver a [[Hitos]] · Anterior: [[H01 Base de conocimiento]] · Siguiente: [[H03 Windows]] · Vídeo: [[Vídeo de RAG]]

## Objetivo
Montar de principio a fin un vídeo explicativo sin cara con HyperFrames y voz generada.

## Qué se hizo
- Guion v2 con un bloque de fundamentos para principiantes y fuentes de Hugging Face, LangChain y Anthropic.
- Fotogramas en [[Pencil]] y tramo de prueba 3b + 3c (74 s, cinco escenas).
- 18 composiciones en `animations/rag-video/` con la voz de serie «Daniel»: 7:58, render con GPU en 2 min 49 s.
- Voz clonada con IVC ([[Clonación instantánea de la voz]]) y prueba A/B contra [[Qwen3-TTS]] ([[ElevenLabs como voz principal]]): 6:11.
- [[build_root]] resincroniza las animaciones palabra a palabra ([[Cambiar de voz sin rehacer animaciones]]).
- Música de ElevenLabs Music encadenada a 6:13, 30 efectos y normalización a −14 LUFS ([[Sonoridad y mezcla]]).
- Borrador compartido por Drive con [[rclone]]; las opiniones (2026-11-03) fueron buenas.

## Qué quedó pendiente
Voz más natural, transiciones, ritmo de las escenas largas y miniatura (se hicieron en [[H06 Primer vídeo publicado]] y [[H08 Changelog y vídeo de RAG v2]]).

## Commits
`b283d43`, `907a04e`, `d45c5ee`, `81b63af`, `7e248fb`

## Fuentes
- `memory/backlog.md` («Vídeo de RAG»), `memory/learnings.md` (2026-11-01), `videos/2026-10-31-rag-2026/README.md`
