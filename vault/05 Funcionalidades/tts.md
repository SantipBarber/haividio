---
type: funcionalidad
status: hecho
fecha: 2026-11-14
pr: "#35"
tags: [script, voz, elevenlabs]
aliases: [tts.py]
summary: Genera voz con ElevenLabs y guarda el mp3 y los tiempos de cada palabra (.words.json), con mapa de pronunciación.
updated: 2026-12-05
---

# tts

Volver a [[Funcionalidades]] · Skill: [[faceless-video]] · Componente: [[ElevenLabs]] · Formato: [[Sincronía voz-animación]]

**Qué hace.** Llama a `/v1/text-to-speech/{voice}/with-timestamps` y escribe `<salida>.mp3` y `<salida>.words.json` (`{"text", "duration", "words": [{"w", "start", "end"}]}`) con modelo, voz, ajustes y créditos gastados.

**Uso.** `say <salida> "<texto>"` o `file <salida> <texto.txt>`. Opciones: `--pron` (mapa de pronunciación; `--scene` para frases de una escena), `--model` (`eleven_v4`), `--lang` (`es`), `--speed`, `--stability` (0,5), `--similarity` (0,75), `--style` (0), `--voice-env` (variable con el ID de la voz; lee `.env`).

**Dependencias.** Python ≥ 3.9, sin dependencias (PEP 723).

**Pruebas.** 10 tomas de pronunciación y 6 de ritmo; ~0,4 créditos por carácter. Controles: una «phrase» que no está en el texto para antes de gastar; `--speed 1.5` se rechaza. `speed` no cambia la duración con `eleven_v4`: el tempo va con `atempo` (2026-11-14).

**Ruta.** `plugins/video-studio/skills/faceless-video/scripts/tts.py` (desde la 0.5.0; antes `scripts/tts.py`).

## Fuentes
- PR #35, #42; `docs/testing.md` («Voz»); docstring del script
