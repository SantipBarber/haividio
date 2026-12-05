---
type: calidad
status: vigente
tags: [audio, mezcla, loudness]
summary: Mezcla de voz, música y efectos normalizada a −14 LUFS, con ducking de la música bajo la voz.
updated: 2026-12-05
---

# Sonoridad y mezcla

Volver a [[Calidad]] · Script: [[duck_music]] · Componente: [[FFmpeg]]

- **Objetivo:** −14 LUFS y pico verdadero −1,5 dB, con `loudnorm` de ffmpeg en dos pasadas copiando el vídeo. Vídeo de RAG v2 (2026-11-01): de −18 LUFS a −14,2 LUFS y pico de −1,2 dB.
- **Mezcla base:** voz + música a 0,14 + efectos con pico a −3 dB (2026-11-01).
- **Ducking** ([[duck_music]], PR #25, 2026-11-11): con volumen fijo 0,14 la música quedaba a 13 dB de la voz (mediana); con ducking y 0,25, a 23 dB, y 5 dB más alta en las pausas. Aprobado de oído en el RAG v2 (2026-11-14): volumen 0,2 y `--ratio 8`, voz unos 22 dB por encima.
- **Música:** ElevenLabs Music, máximo 5 min por pista; para 6 min se encadena con `acrossfade` de 6 s. A veces responde 429 `system_busy` (2026-11-01).
- **Truco de zsh:** `"$var:linear"` aplica el modificador `:l`; hay que escribir `${var}`.

## Fuentes
- `memory/learnings.md` (2026-11-01 [audio]), PR #25, `docs/testing.md` (#25)
