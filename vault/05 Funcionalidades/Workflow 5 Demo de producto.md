---
type: funcionalidad
status: hecho
fecha: 2026-11-07
pr: "#1"
tags: [workflow, demo, pantalla]
aliases: [05-product-demo]
summary: Demo de 5 a 15 min de una aplicación real con captura por CDP, cursor dibujado, voz clonada y HyperFrames encima.
updated: 2026-12-05
---

# Workflow 5 Demo de producto

Volver a [[Funcionalidades]] · Componentes: [[Playwright]] · [[FFmpeg]] · [[HyperFrames]] · Decisión: [[Demos de producto sin motor de grabación propio]]

**Pasos.** Guion por escenas → elegir modelo de voz → toma de ensayo → voz completa → tiempos para la toma → borrador → toma real → versión final → lista de revisión. Dos versiones del mismo montaje: corta (demo) y larga (formación).

**Técnicas.**
- **Captura por CDP** (`Page.startScreencast`, un fotograma por instante n/30) en vez del grabador de Playwright: letra pequeña más nítida (SSIM 0,971-0,990 del grabador frente a la captura). Si un fotograma no cae en su instante, la toma se retrasa (0,4 s al final).
- **Cursor dibujado en la página:** Playwright no graba el del sistema.
- **La voz manda sobre el cursor:** el movimiento no se acelera; solo se ajusta el tiempo quieto entre dos puntos.
- ffmpeg prepara la «placa» a 1080p30 y HyperFrames compone encima.
- Datos sintéticos siempre que se pueda ([[Repositorio público y contenido general]]).

**Estado.** Probado con una demo real (privada, no está en el repo); lo aprendido se generalizó en las guías de voz y de montaje.

## Fuentes
- `docs/workflows/05-product-demo.md`, `docs/editing-and-verification.md`, `docs/cloned-voice.md`
