---
type: arquitectura
status: vigente
tags: [sincronía, voz, hyperframes]
aliases: [words.json]
summary: El formato .words.json (tiempos reales por palabra) une voz, animación, subtítulos, empalmes y mezcla.
updated: 2026-12-05
---

# Sincronía voz-animación

Volver a [[Arquitectura general]] · Decisión: [[Cambiar de voz sin rehacer animaciones]]

**Formato.** `{"text", "duration", "words": [{"w", "start", "end"}]}`, más modelo, voz, ajustes y créditos. Lo escribe [[tts]] a partir de los tiempos por carácter de ElevenLabs (`with-timestamps`), sin alineación forzada aparte (2026-11-01). [[check_voice]] lo reescribe con los tiempos reales medidos.

**Quién lo usa.** [[build_root]] (anclas por palabra para mover `tl.time`), [[splice_voice]] (dónde cortar), [[make_captions]] (SRT y capítulos sin transcribir) y [[duck_music]] (a través de la composición).

**Dos voces.** Las animaciones se escriben contra una voz de referencia (`audio/voice-daniel/` en el vídeo de RAG) y se remapean a la actual palabra a palabra; la voz nueva debe decir las mismas palabras.

**Para la demo de producto.** Un JSON de marcas sincroniza el cursor con la voz; el cursor nunca se acelera, solo se ajusta el tiempo quieto ([[Workflow 5 Demo de producto]]).

## Fuentes
- `memory/learnings.md` (2026-11-01 [voz]), docstrings de los scripts, `docs/editing-and-verification.md`
