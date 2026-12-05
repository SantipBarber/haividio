---
type: funcionalidad
status: hecho
fecha: 2026-11-11
pr: "#27"
tags: [script, subtítulos, capítulos]
aliases: [make_captions.py]
summary: Subtítulos SRT y capítulos de YouTube desde los tiempos por palabra, sin transcribir.
updated: 2026-12-05
---

# make_captions

Volver a [[Funcionalidades]] · Skill: [[publish-youtube]] · Formato: [[Sincronía voz-animación]]

**Qué hace.** `srt`: el texto del guion con los tiempos reales; líneas de hasta 42 caracteres y 6 s, cortes tras puntuación o pausas (0,7 s), sin colas de una palabra; `--pron` devuelve la grafía fonética a la original («oce erre» → «OCR»). `chapters`: líneas `0:00 Título` desde `[{title, at}]` y `timeline.json`.

**Dependencias.** Python ≥ 3.10, sin dependencias.

**Pruebas (2026-11-11).** El SRT tiene el mismo texto que el hecho a mano (200 subtítulos frente a 198); capítulos idénticos a los publicados.

**Falta.** Ver el SRT sobre el vídeo ([[Pruebas pendientes]]).

## Fuentes
- PR #27; `docs/testing.md` (#27)
