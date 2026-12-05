---
type: decisión
status: vigente
fecha: 2026-10-31
tags: [animación, hyperframes, remotion]
summary: Las animaciones se hacen en HTML con HyperFrames; Remotion queda como alternativa documentada.
updated: 2026-12-05
---

# HyperFrames como motor de animación

Volver a [[Decisiones]] · Componentes: [[HyperFrames]] · [[Remotion]]

## Contexto
Los vídeos sin cara y las animaciones sobre tomas necesitan escenas programadas que el agente pueda escribir, revisar y renderizar solo.

## Opciones
- **HyperFrames** (HeyGen): HTML → MP4 pensado para agentes, Apache 2.0, con `check`, `snapshot` y vista previa (Studio).
- **Remotion**: vídeo en React con skills oficiales; gratis para individuos y equipos de hasta 3, y de pago para empresas (25 $/mes por desarrollador).

## Elección
HyperFrames en todo el código del repo (escena 3 de prueba el 2026-10-31 y las 18 composiciones del vídeo de RAG). Remotion sigue en las guías como alternativa.

## Por qué
- Licencia abierta sin límite de equipo.
- El agente escribe HTML y GSAP, y `hyperframes check` avisa de problemas de ritmo y legibilidad (`dead_stretch`, `line_unread`, texto < 28 px).
- Catálogo de bloques y componentes que leen los tokens del canal ([[Identidad moderno oscuro con Geist]]).

## Consecuencias
- Renderiza con Chrome Headless Shell (`npx hyperframes browser ensure`); en Safari la vista previa no reproduce audio.
- Windows soportado según HyperFrames desde la v0.8.219, sin probar aquí ([[Windows]]).

## Fuentes
- `docs/tools.md` §2, `docs/workflows/03-faceless-video.md`, `memory/learnings.md` (sección HyperFrames, 2026-10-31 y 2026-11-01)
