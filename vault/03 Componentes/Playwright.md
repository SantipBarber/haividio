---
type: componente
status: vigente
etapa: captura
licencia: Apache-2.0
tags: [pantalla, demo]
summary: Automatiza el navegador para las demos de producto; la imagen se captura por CDP, no con su grabador.
updated: 2026-12-05
---

# Playwright

Volver a [[Componentes]] · Flujo: [[Workflow 5 Demo de producto]]

Recorre la aplicación siguiendo el guion; la imagen sale de `Page.startScreencast` (CDP) porque su grabador deja la letra pequeña menos nítida (SSIM 0,971-0,990). No graba el cursor del sistema: se dibuja en la página.

## Fuentes
- `docs/workflows/05-product-demo.md`
