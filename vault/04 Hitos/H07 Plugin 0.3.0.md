---
type: hito
status: hecho
fecha: 2026-11-11
pr: "#22–#32"
tags: [plugin, verificación, pencil]
summary: Primera tirada de features - ducking, bloques de HyperFrames, SRT y capítulos, revisión visual del render, Pencil → HyperFrames y plan de pruebas.
updated: 2026-12-05
---

# H07 Plugin 0.3.0

Volver a [[Hitos]] · Anterior: [[H06 Primer vídeo publicado]] · Siguiente: [[H08 Changelog y vídeo de RAG v2]] · Origen: [[Investigación de features del plugin]]

## Qué se hizo (todo el 2026-11-11)
- [[duck_music]] (PR #25).
- Catálogo de bloques de HyperFrames en las skills y `docs/style/tokens.css`; texto mínimo de 32/40/28 px (PR #26, [[Texto mínimo por formato]]).
- [[make_captions]] y `check_publishing thumb` (PR #27).
- [[check_render]] (PR #28, #31).
- [[pencil_to_hyperframes]], la skill [[pencil-to-hyperframes]] y el [[Workflow 6 Pencil a HyperFrames]] (PR #29, #32).
- [[Plan de pruebas]] (PR #30).
- Web: botón de la estrella (PR #22); memoria (PR #23); fuente del banner y `scene3.pen` (PR #24).

## Cifras
- Ducking: de 13 dB a 23 dB entre voz y música (mediana) (PR #25).
- Revisión visual: 218 fotogramas de un vídeo de 6:42 en 2 min (PR #28).
- Pencil: la captura difiere del PNG en 1 nivel de gris de 255 de media (PR #29).
- SRT: 200 subtítulos frente a 198 hechos a mano; capítulos idénticos a los publicados (PR #27).

## Qué quedó pendiente
Las casillas de [[Pruebas pendientes]], que el changelog arrastra en «Sin publicar».

## Fuentes
- PR #22–#32, `CHANGELOG.md` 0.3.0, `docs/testing.md`
