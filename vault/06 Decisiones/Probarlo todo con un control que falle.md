---
type: decisión
status: vigente
fecha: 2026-11-11
pr: "#30"
tags: [pruebas, método]
summary: Todo lo que entra en el plugin se prueba con material real y un control que deba fallar, y se deja escrito cómo en docs/testing.md.
updated: 2026-12-05
---

# Probarlo todo con un control que falle

Volver a [[Decisiones]] · Calidad: [[Plan de pruebas]]

## Contexto
La primera tirada de features (0.3.0) metió cinco herramientas de una vez (#25–#29). Hacía falta saber qué estaba probado de verdad.

## Elección
Regla en `AGENTS.md` y método en `docs/testing.md`: material real, un control que deba fallar, medir y comparar, y decir lo que no se ha oído ni visto.

## Por qué
Una prueba que no puede fallar no prueba nada; y el agente no oye el audio ni ve el movimiento, así que hay que decir qué falta por revisar.

## Consecuencias
- Cada entrega deja un `REVIEW.md` con lo que hay que revisar a mano.
- Las casillas sin marcar están en [[Pruebas pendientes]].

## Fuentes
- PR #30, `AGENTS.md`, `docs/testing.md`, `memory/conventions.md` (2026-11-11 [pruebas])
