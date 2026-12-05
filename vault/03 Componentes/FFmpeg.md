---
type: componente
status: vigente
etapa: audio y vídeo
licencia: LGPL/GPL
tags: [audio, vídeo]
summary: La navaja suiza de audio y vídeo - placas, mezcla, loudnorm, ducking, detectores de silencio y congelación, atempo.
updated: 2026-12-05
---

# FFmpeg

Volver a [[Componentes]] · Calidad: [[Sonoridad y mezcla]]

**Lo usan.** [[duck_music]] (`sidechaincompress`), [[check_render]] y [[detect_glitches]] (`freezedetect`), [[splice_voice]], [[check_publishing]] (ffprobe), la limpieza de la muestra de clonación, `loudnorm` en dos pasadas a −14 LUFS y `atempo` para el tempo.
**Problema.** El de Homebrew puede no traer `drawtext`.
**MCP.** Innecesario: el agente ejecuta ffmpeg directamente.

## Fuentes
- `docs/editing-and-verification.md`, `docs/tools.md`
