---
type: investigación
status: hecho
fecha: 2026-11-07
tags: [verificación, voz, audio]
summary: Dos investigaciones independientes sobre cómo verificar voz, render y mezcla con herramientas libres; de ahí salieron check_voice, check_render y duck_music.
updated: 2026-12-05
---

# Investigación de verificación

Volver a [[Investigación]] · Decisión: [[Libre y gratis primero en la verificación]] · Resultado: [[Verificación automática]]

**Cómo.** Un subagente de Claude y pi con gpt-6-luna, por separado, con el criterio «libre y gratis primero; ElevenLabs sigue siendo la voz principal».

**Qué salió y en qué quedó.**
| Propuesta | Estado |
|---|---|
| WhisperX para comparar voz y guion | Hecho: [[check_voice]] (2026-11-07) |
| Detectar cortes por duración de palabras | Descartado: el alineador da hasta 0,3 s de ruido |
| Pronunciación escrita en `eleven_v4` (IPA, grafía) | Probado: ganó la grafía «Api» a `/ˈapi/` |
| Revisión visual con OCR y detector de planos | Hecho: [[check_render]] (2026-11-11) |
| Mezcla con ducking | Hecho: [[duck_music]] (2026-11-11) |
| SRT y capítulos desde los tiempos por palabra | Hecho: [[make_captions]] (2026-11-11) |
| Cortes dentro de una palabra (MFCC + DTW) | Pendiente |
| Fonemas, timbre, DNSMOS, Qwen3-VL | Pendiente ([[Backlog]]) |

**Descartados por licencia o calidad:** Chatterbox, Fish Audio S2, F5-TTS, XTTS v2, Gemini, UTMOSv2 como único medidor.

## Fuentes
- `memory/backlog.md` («Verificación automática (investigación del 07-11)»), `memory/learnings.md` (2026-11-07)
