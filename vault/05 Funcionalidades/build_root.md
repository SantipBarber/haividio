---
type: funcionalidad
status: hecho
fecha: 2026-11-01
tags: [script, hyperframes, sincronía]
aliases: [build_root.py]
summary: Script del vídeo de RAG que regenera la composición raíz y timeline.json desde las duraciones reales de la voz y remapea las animaciones palabra a palabra.
updated: 2026-12-05
---

# build_root

Volver a [[Funcionalidades]] · Arquitectura: [[Sincronía voz-animación]] · Decisión: [[Cambiar de voz sin rehacer animaciones]]

**Qué hace.** Lee la duración real de cada escena de voz, coloca cada subcomposición, el `<audio>`, la música y los 30 efectos, y escribe `index.html` y `timeline.json`. Inyecta en cada composición un mapa de tiempos con un ancla por palabra entre la voz de referencia y la actual.

**Dónde.** `videos/2026-10-31-rag-2026/animations/rag-video/build_root.py`. No está en el plugin: es propio del vídeo de RAG (candidato a generalizarse; ver [[Brechas]]).

**Límites.** Requiere que la voz nueva diga las mismas palabras; espera una pista de música local con nombre en español ([[Backlog]]). Usa `encoding="utf-8"` desde el 2026-11-03 por Windows.

## Fuentes
- `memory/learnings.md` (2026-11-01 [voz]), `memory/backlog.md`, script
