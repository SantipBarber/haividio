---
type: decisión
status: vigente
fecha: 2026-11-01
tags: [voz, sincronía, hyperframes]
summary: Las animaciones se anclan a una voz de referencia y build_root.py las remapea palabra a palabra a la voz nueva.
updated: 2026-12-05
---

# Cambiar de voz sin rehacer animaciones

Volver a [[Decisiones]] · Arquitectura: [[Sincronía voz-animación]] · Script: [[build_root]]

## Contexto
Las 18 composiciones del vídeo de RAG se animaron sobre la voz de prueba «Daniel». Al cambiar a la voz clonada, todos los tiempos se movían.

## Opciones
- Reajustar a mano cada animación.
- Dejar los tiempos en la voz de referencia y traducirlos a la voz nueva con un ancla por palabra.

## Elección
La segunda. Los tiempos de las composiciones se quedan en `audio/voice-daniel/` y [[build_root]] inyecta en cada una un mapa de tiempos (una línea de tiempo exterior que mueve `tl.time`).

## Por qué
Cambiar de voz o regenerar una escena no obliga a tocar las animaciones. HyperFrames lo acepta (`check` sin errores).

## Consecuencias
- Requisito: la voz nueva tiene que decir el mismo texto, palabra por palabra. Si dice más, hay que insertar las palabras en el `.words.json` de referencia y el tramo queda estirado (~11×) (2026-11-14).
- Con `eleven_v4` (2026-11-10), mismo número de palabras en las 14 escenas: se resincronizó solo.

## Fuentes
- `memory/learnings.md` (2026-11-01, 2026-11-10, 2026-11-14)
- `videos/2026-10-31-rag-2026/animations/rag-video/build_root.py`
