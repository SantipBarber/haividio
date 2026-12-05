---
type: proceso
status: vigente
tags: [lecciones]
summary: Las lecciones que más tiempo ahorran, sacadas de memory/learnings.md y de las guías de montaje.
updated: 2026-12-05
---

# Lecciones técnicas

Volver a [[Mapa del proyecto]] · Detalle: [[Memoria del proyecto]] · [[Problemas conocidos]]

**Voz**
- Pruebas cortas de pronunciación dentro de la frase real, 2-3 grafías, elegidas de oído: ~35 créditos cada una (2026-11-14).
- `style` 0,3 + `atempo` ×1,10 da viveza sin sonar acelerado (~169 palabras/min).
- «API»: ganó la grafía «Api»; lo que delata el deletreo es la duración (2026-11-07).
- Empalmar desde el silencio anterior y hacer copia antes ([[Empalmar en vez de regenerar]]).

**Montaje y verificación**
- Buscar frases, no palabras sueltas, al sincronizar.
- El punto medio entre dos palabras no siempre es silencio: 9 de 99 cortes cayeron en plena voz; buscar el mínimo en ±90 ms y fundir 15 ms.
- La voz no siempre para tras «:» o una coma (18 cortes en plena voz ahí).
- Comprobar la propia comprobación: una correlación de 0,35 subió a 0,93-0,99 al cargar el audio entero en vez de recortarlo con `-ss`.
- Un fotograma clave por segundo evita congelaciones al buscar; los esquemas se redibujan, no se amplían.

**HyperFrames**
- Iterar con `snapshot` y `contact-sheet.jpg`, no con renders.
- `--video-bitrate 8M` al entregar; Chrome para la vista previa con audio.
- `snapshot` de cada pieza del catálogo antes de usarla.
- [[check_render]]: el detector de planos no ve los fundidos a negro (13 de 18 escenas); con `timeline.json`, usar `--timeline` (2026-12-05).

**Publicar**
- Un token de YouTube por canal; el nombre del fichero no dice cuál: comprobar el canal **antes** de subir, no solo `snippet.channelTitle` después (2026-12-05).
- La API acepta miniaturas de 3840×2160 y 18 MB (2026-12-05).
- Publicar la app OAuth o el token caduca a los 7 días.

**Herramientas**
- Pencil: siempre la ruta explícita, de un `.pen` que exista y esté abierto; con una ruta inexistente, `execute` escribe en el documento activo (2026-12-05).
- Plugin instalado desde GitHub, no desde la carpeta ([[Instalar el plugin desde GitHub]]).
- Cifras de tokens: revisarlas con el idioma y el tipo de texto reales («500 páginas» son ~300 en español técnico).

## Fuentes
- `memory/learnings.md`, `docs/editing-and-verification.md`, `docs/cloned-voice.md`
