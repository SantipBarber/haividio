---
type: funcionalidad
status: hecho
fecha: 2026-11-07
pr: "#7"
tags: [script, voz, verificación]
aliases: [check_voice.py]
summary: Transcribe la voz con WhisperX y la compara palabra a palabra con el guion; avisa de siglas deletreadas.
updated: 2026-12-05
---

# check_voice

Volver a [[Funcionalidades]] · Skill: [[faceless-video]] · Componente: [[WhisperX]] · Calidad: [[Verificación automática]]

**Qué hace.** Marca palabras perdidas, cambiadas o añadidas con su instante, separa los números y guarda los tiempos reales de cada palabra en `<audio>.check.json`. Desde el PR #10, avisa de una sigla escrita como palabra que sale en mayúsculas a más de 0,12 s por letra.

**Uso.** `check_voice.py <audio> --text guion.txt | --words escena.words.json [--pron pronunciation.json] [--model large-v3-turbo] [--language es]`.

**Dependencias.** Python ≥ 3.10 y < 3.14; `whisperx==3.8.6` (unos 1 GB). Desde la 0.5.0 no pide un entorno aparte.

**Pruebas.** Una palabra quitada, detectada en el segundo exacto; copia recodificada, limpia; final de 8 min con música: 3 min y 3 avisos reales (2026-11-07). Siglas: 12 tomas, solo salta en la mala. Control de 2026-11-25: una palabra de más en el guion, encontrada.

**No ve.** Cortes limpios dentro de una palabra; cambios como «media» por «medio» ([[Problemas conocidos]]).

## Fuentes
- PR #7, #10, #42; `docs/testing.md`; `memory/learnings.md` (2026-11-07)
