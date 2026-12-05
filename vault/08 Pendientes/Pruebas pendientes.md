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
- [ ] [[check_render]] en un vídeo hablado (workflow 1). En demos de pantalla, el aviso de letra pequeña salta con el texto de la interfaz (4.573 avisos en una demo de 8 min): hay que ajustarlo ([[Backlog]]).
- [ ] [[pencil_to_hyperframes]]: diseño con `<img>`, SVG e instancias; una fuente que no sea Geist. Hace falta un `.pen` propio abierto en Pencil.
- [ ] Bloques `code-typing`, `code-diff` y `cursor-zoom-follow`.

**Hechas el 2026-12-05 (0.5.1):** control de [[duck_music]] a 0,6 (97 tramos frente a 44); controles de texto cortado y letra pequeña de [[check_render]]; planos del vídeo entero (13 de 18 sin `--timeline`: no ve los fundidos a negro); `hyperframes check` sin avisos con 32 y 40 px; miniatura 4K de 18 MB por la API; activación de [[faceless-video]] con pi.

## Plataformas
- [ ] Windows (WhisperX de cero, RapidOCR, PySceneDetect, HyperFrames).
- [ ] OpenCode (no arrancó en este equipo el 2026-12-05: modelo no disponible y sin clave), Codex y Cursor.
- [ ] Instalar WhisperX de cero en otro equipo.

## Fuentes
- `docs/testing.md`, `CHANGELOG.md` («Pendiente»)
