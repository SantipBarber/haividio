---
type: componente
status: vigente
etapa: verificación
licencia: BSD-2
tags: [stt, alineación, verificación]
summary: Transcripción local con tiempos por palabra; base de check_voice.
updated: 2026-12-05
---

# WhisperX

Volver a [[Componentes]] · Script: [[check_voice]]

**Versión.** 3.8.6 con `large-v3-turbo` en CPU int8 (2026-11-07). Unos 1 GB. Desde la 0.5.0 lo instala `uv` desde la cabecera de `check_voice.py`; antes, en un entorno aparte con Python 3.12. No resuelve en Python 3.15.

**Rendimiento.** Final de 8 min con música: 3 min de proceso.

**Problemas.** Junta «Claude Code» en una palabra; normaliza «API» u «Odoo» se digan como se digan; confunde palabras en inglés («Claude» → «Cloud», «RAG» → «rack»); el alineador mueve hasta 0,3 s el inicio de una palabra tras una pausa.

**Sin probar.** Instalar de cero en otro equipo y en Windows.

## Fuentes
- `memory/learnings.md` (2026-11-07, 2026-11-08, 2026-11-10), `docs/cloned-voice.md`, PR #42
