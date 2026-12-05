---
type: componente
status: vigente
etapa: animación
licencia: Apache-2.0
tags: [animación, render, html]
summary: HTML a MP4 pensado para agentes - el motor de todas las animaciones y renders del repo.
updated: 2026-12-05
---

# HyperFrames

Volver a [[Componentes]] · Decisión: [[HyperFrames como motor de animación]]

**Qué es.** De HeyGen: escenas en HTML con GSAP que se renderizan a MP4, con vista previa (Studio), `check`, `snapshot` y un catálogo de unas 450 piezas (`npx hyperframes catalog`, `add`).

**Para qué lo usamos.** Workflows 2, 3, 5 y 6; el vídeo de RAG (18 composiciones) y su miniatura. Requiere Node 22+ y FFmpeg; se instala como plugin (`claude plugin marketplace add heygen-com/hyperframes`, necesita git-lfs).

**Estructura de un tramo.** `index.html` raíz (fondo, barra de pasos, `<audio>` de voz en su pista con `data-duration` real) + una subcomposición por escena en `compositions/`, con ids únicos por prefijo de escena (2026-11-01).

**Versión.** Componentes del catálogo probados en la 0.9.33 (2026-11-11); Windows soportado desde la v0.8.219 según el proyecto, sin probar aquí.

**Problemas.** Chrome Headless Shell (`npx hyperframes browser ensure`); en Safari la vista previa no suena; reglas de lint de GSAP; `-q delivery` sin `--video-bitrate` da 0,5 Mbps; GSAP y fuentes de CDN: copiarlos a `assets/` para renders reproducibles. Ver [[Problemas conocidos]] y [[Tiempos de render]].

**Transcripción.** `hyperframes transcribe` usa [[whisper-cpp y Parakeet]].

## Fuentes
- `docs/tools.md`, `docs/workflows/02-animations.md`, `memory/learnings.md` (sección HyperFrames)
