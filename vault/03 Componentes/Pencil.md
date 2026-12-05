---
type: componente
status: vigente
etapa: diseño
licencia: servicio (plan gratuito con límite)
tags: [diseño, mcp]
aliases: [pen.dev]
summary: Herramienta de diseño con MCP; los fotogramas clave se diseñan ahí y se convierten a HyperFrames.
updated: 2026-12-05
---

# Pencil

Volver a [[Componentes]] · Flujo: [[Workflow 6 Pencil a HyperFrames]] · Script: [[pencil_to_hyperframes]]

**Exporta.** PNG por fotograma (nombre = id del nodo) y `html-css` con estilos en línea, posiciones absolutas, `data-pencil-name` y fuentes de Google. Varios fotogramas salen en un lienzo sin nombre; las imágenes, relativas al `.pen`.
**Reglas.** Pasar siempre la ruta (`uri`) explícita: sin ella el MCP actúa sobre el `.pen` abierto, aunque sea de otro proyecto. No editar un `.pen` por otra vía (se corrompe). Una sola instancia de la app. Los avisos `clipped` en el mismo `execute` que crea nodos suelen ser falsos.
**Plan.** El gratuito bloquea las herramientas al agotar sus días de uso.
**Diseños en el repo.** `videos/2026-10-31-rag-2026/design/scene3.pen` (fotogramas del vídeo de RAG, con componente reutilizable «Glosario») y `docs/style/readme.pen` (banner).

## Fuentes
- `memory/learnings.md` (sección Pencil, 2026-11-09, 2026-11-11), `docs/workflows/06-pencil-to-hyperframes.md`
