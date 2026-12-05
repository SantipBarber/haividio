---
type: funcionalidad
status: hecho
fecha: 2026-11-07
pr: "#1"
tags: [script, voz, empalmes]
aliases: [splice_voice.py]
summary: Sustituye un trozo de una locución por una toma aprobada cortando en el punto más silencioso, igualando nivel y fundiendo 15 ms.
updated: 2026-12-05
---

# splice_voice

Volver a [[Funcionalidades]] · Skill: [[faceless-video]] · Decisión: [[Empalmar en vez de regenerar]]

**Qué hace.** Cambia una frase entera (`phrase <locución> <toma> "<primeras palabras>" "<última palabra>"`) o las mismas palabras en varias apariciones (`word … <apariciones> [--tail 0.34]`). Actualiza el `.words.json` y la primera vez guarda `<locución>.bak.mp3`.

**Dependencias.** Python ≥ 3.9, sin dependencias; usa [[FFmpeg]].

**Lección.** `phrase` usa la toma desde 0: hay que recortar antes la frase de contexto, y empalmar desde el silencio anterior (2026-11-14).

**Pruebas.** 2026-11-25: cambia la frase y deja copia; con una frase que no está, para. **Nadie ha oído un empalme hecho desde la skill** ([[Pruebas pendientes]]).

## Fuentes
- PR #1 (commit `8df1fce`), PR #42, `docs/testing.md`, `memory/learnings.md` (2026-11-14)
