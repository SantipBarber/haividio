---
type: pendiente
status: pendiente
tags: [pruebas]
summary: Casillas abiertas de docs/testing.md y del changelog, separadas entre lo que puede hacer un agente y lo que exige oír o ver.
updated: 2026-12-05
---

# Pruebas pendientes

Volver a [[Backlog]] · Método: [[Plan de pruebas]]

## Exigen a una persona (oír o ver)
- [ ] Ver el SRT de [[make_captions]] sobre el vídeo: que nada se adelante ni se quede colgado.
- [ ] Ver en movimiento una transición del catálogo de HyperFrames montada en una escena.
- [ ] Oír un empalme hecho desde la skill ([[splice_voice]]).

## Las puede hacer un agente
- [ ] [[duck_music]]: control a volumen 0,6 (deben salir muchos tramos marcados).
- [ ] [[check_render]]: control de texto cortado; letra de 20 px marcada y de 32 px no; comparar planos del vídeo entero con `timeline.json`; probarlo en un vídeo hablado y en una demo.
- [ ] [[pencil_to_hyperframes]]: diseño con `<img>`, SVG e instancias; una fuente que no sea Geist.
- [ ] Bloques `code-typing`, `code-diff` y `cursor-zoom-follow`; `hyperframes check` sin avisos con 32 y 40 px.
- [ ] Subir por la API una miniatura de 3840×2160 (límite de 50 MB) en un vídeo de prueba.
- [ ] Activación de [[faceless-video]] con otros agentes y modelos.

## Plataformas
- [ ] Windows (WhisperX de cero, RapidOCR, PySceneDetect, HyperFrames).
- [ ] Codex y Cursor.
- [ ] Instalar WhisperX de cero en otro equipo.

## Fuentes
- `docs/testing.md`, `CHANGELOG.md` («Pendiente»)
