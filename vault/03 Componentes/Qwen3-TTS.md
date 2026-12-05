---
type: componente
status: en espera
etapa: voz
licencia: Apache-2.0
tags: [voz, tts, local]
summary: TTS local con clonación; perdió el A/B frente a ElevenLabs frase a frase y espera una segunda prueba con párrafos enteros.
updated: 2026-12-05
---

# Qwen3-TTS

Volver a [[Componentes]] · Investigación: [[Voz alternativa a ElevenLabs]] · Decisión: [[ElevenLabs como voz principal]]

**Probado (2026-11-01).** mlx-audio con uvx: referencia de ~8 s con `ref_text` exacto, temp 0.7, top_p 0.95, repetition 1.5, frase a frase. 0.6B a RTF 0,53 y 1.7B a RTF 0,72 en el M4. Dice el texto exacto, pero las pausas fijas suenan peor.
**Ocupa.** 3,1 GB en la caché de Hugging Face (`mlx-community/Qwen3-TTS-12Hz-1.7B-Base-8bit`); borrarlo si se descarta.
**Plataforma.** Solo Apple Silicon con mlx-audio; en Windows haría falta PyTorch + CUDA.

## Fuentes
- `memory/learnings.md` (2026-11-01 [voz]), `memory/backlog.md`, `docs/windows.md`
