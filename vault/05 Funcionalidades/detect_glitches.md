---
type: funcionalidad
status: hecho
fecha: 2026-11-07
pr: "#1"
tags: [script, audio, verificación]
aliases: [detect_glitches.py]
summary: Busca microcortes en un vídeo - clics, huecos cortos, caídas de nivel y congelaciones de imagen; da candidatos, no veredictos.
updated: 2026-12-05
---

# detect_glitches

Volver a [[Funcionalidades]] · Skill: [[talking-video]] · Calidad: [[Verificación automática]]

**Qué hace.** Clics (saltos de muestra muy por encima del entorno), huecos de menos de 120 ms a menos de −45 dBFS entre voz, bajones bruscos de más de 15 dB con música y congelaciones (`freezedetect`) de 0,12 s o más.

**Uso.** `detect_glitches.py <vídeo>`. Python ≥ 3.10 y `numpy`.

**Pruebas.** 2026-11-25: nada en el audio sano; con un hueco de 60 ms, un clic y una congelación metidos adrede, los encuentra. No ve un corte limpio de 150 ms dentro de una palabra.

## Fuentes
- PR #1, #42; `docs/testing.md`; docstring del script
