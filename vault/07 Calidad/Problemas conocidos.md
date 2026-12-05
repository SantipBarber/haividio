---
type: calidad
status: vigente
tags: [problemas]
summary: Fallos abiertos y límites conocidos de las herramientas y de la verificación.
updated: 2026-12-05
---

# Problemas conocidos

Volver a [[Calidad]] · Pendientes: [[Backlog]]

## Verificación
- **Cortes limpios dentro de una palabra:** ni [[check_voice]] ni [[detect_glitches]] los ven. Idea: alinear el audio final con la toma original por MFCC y DTW ([[Backlog]]).
- **Desfase rótulo-voz:** sin medir; idea de OCR denso alrededor de cada rótulo contra los tiempos de las palabras.
- **WhisperX y palabras en inglés:** «Claude» → «Cloud», «RAG» → «rack»; no oyó «Spoiler:», que sí suena (2026-11-10).

## Voz
- `eleven_v4` cambió «medio internet» por «media internet» con el texto bien escrito (2026-11-14).
- `speed` no hace nada con `eleven_v4`: el tempo se cambia con `atempo` (#35).
- Siglas y anglicismos suelen necesitar grafía fonética; «API» sale deletreada a veces (1 de 3 con «Api», 2026-11-07).

## Animación
- Si la voz nueva dice más palabras que la de referencia, [[build_root]] no alinea y el tramo se estira (~11×) ([[Cambiar de voz sin rehacer animaciones]]).
- `code-terminal-run` del catálogo de HyperFrames 0.9.33 se maqueta mal incluso sin tokens: `snapshot` de cada pieza antes de usarla (2026-11-11).
- Lint de HyperFrames: no animar `left`/`top`, no mezclar `transform` de CSS con tweens de `x`/`y`, y estados iniciales con `gsap.set` fuera del timeline.

## Herramientas
- El MCP de [[Pencil]] actúa sobre el `.pen` activo si `filePath` no existe: riesgo de tocar otro proyecto (2026-10-31, repetido el 2026-11-11). Pasar siempre la ruta explícita.
- El plan gratuito de pen.dev bloquea las herramientas al agotar sus días de uso (2026-11-09).
- La miniatura falló con 403 hasta verificar el canal por teléfono, y youtubeuploader se paró sin subir los subtítulos (2026-11-10).
- Capturas de chrome-devtools que se cuelgan (`Page.captureScreenshot timed out`) (2026-11-08).

## Fuentes
- `memory/learnings.md`, `memory/backlog.md`, `CHANGELOG.md`
