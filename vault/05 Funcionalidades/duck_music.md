---
type: funcionalidad
status: hecho
fecha: 2026-11-11
pr: "#25"
tags: [script, audio, mezcla]
aliases: [duck_music.py, ducking]
summary: Baja la música solo mientras hay voz (sidechaincompress) y mide por ventanas cuántos dB queda por debajo.
updated: 2026-12-05
---

# duck_music

Volver a [[Funcionalidades]] · Skill: [[faceless-video]] · Calidad: [[Sonoridad y mezcla]]

**Qué hace.** Compresión con la voz como control y medida, en ventanas de 0,5 s, de la distancia voz-música antes y después; marca los tramos por debajo de `--min-gap` (15 dB) y sale con 1 si queda alguno.

**Uso.** `--music bed.mp3 --hyperframes index.html` (lee los clips de voz y respeta `data-media-start`) o `--voice clip.mp3@inicio`; `--volume`, `--ratio` (4), `--threshold`, `--attack` (20 ms), `--release` (400 ms), `--out`, `--report`. Python ≥ 3.10 y `numpy`.

**Resultados.** Vídeo de RAG: con volumen fijo 0,14, 13 dB de mediana; con ducking a 0,25, 23 dB (PR #25). Aprobado de oído en la v2 con 0,2 y `--ratio 8` (2026-11-14). Arreglado en el PR #37 un fallo con la última ventana (`operands could not be broadcast`).

**Falta.** El control a volumen 0,6 ([[Pruebas pendientes]]).

## Fuentes
- PR #25, #37; `docs/testing.md` (#25)
