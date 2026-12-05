---
type: plan
status: borrador
tags: [roadmap]
summary: Propuesta de fases con criterio de salida - consolidar, cualquier agente, más formatos y medir. Borrador hasta que lo apruebe el mantenedor.
updated: 2026-12-05
---

# Hoja de ruta

Volver a [[Mapa del proyecto]] · Brechas: [[Brechas]] · Decisiones: [[Decisiones pendientes]]

> **Borrador** (2026-12-05). Propuesta a partir de [[Brechas]] y [[Backlog]]; no aprobada.

## Fase 1 · Consolidar la 0.5 (≈ 1 semana) — aprobada el 2026-12-05
- Cerrar las pruebas que puede hacer un agente y las 3 humanas ([[Pruebas pendientes]]).
- Arreglar los desfases de [[Estado de la documentación]]; confirmar la identidad D.
- Decidir el Python mínimo y unificar `uv run` en las guías.
- Pasar a `learnings.md` lo aprendido en #40-#42.
- **Salida:** «Pendiente» del changelog vacío o con dueño; plugin 0.5.1.
- **Estado (2026-12-05):** 0.5.1 publicada ([[H10 Fase 1 y plugin 0.5.1]]). Quedan con dueño: las tres pruebas de oír o ver (el mantenedor), Pencil con un `.pen` propio abierto en la app, y bloques de código y `check_render` en un vídeo hablado (un agente).

## Fase 2 · Cualquier agente, cualquier sistema
- Un vídeo corto completo con pi u OpenCode, anotando qué falla.
- Probar Codex y Cursor; Windows real (o WSL2).
- Generalizar [[build_root]] como script de [[faceless-video]].
- **Salida:** tabla de `docs/other-agents.md` con «vídeo completo» en al menos dos agentes; Windows marcado como probado o con límites escritos.

## Fase 3 · Más formatos, menos coste
- Voz local para borradores ([[Voz alternativa a ElevenLabs]]).
- Shorts verticales.
- Versión en inglés de un vídeo.
- **Salida:** un short y una versión en inglés publicados con las skills; coste de voz medido por borrador.

## Fase 4 · Medir y pulir
- Retención por escena (YouTube Analytics) cruzada con `timeline.json`.
- Cortes dentro de palabra (MFCC + DTW) y desfase rótulo-voz.
- Librería de componentes reutilizables.
- **Salida:** un informe de retención de un vídeo y una mejora de ritmo hecha a partir de él.

## Fuentes
- [[Brechas]], [[Backlog]], [[Investigación de features del plugin]]
