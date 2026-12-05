---
type: decisión
status: vigente
fecha: 2026-11-07
tags: [voz, empalmes, coste]
summary: Una frase mala se arregla empalmando una toma nueva sobre la voz aprobada, desde el silencio anterior, no regenerando la escena.
updated: 2026-12-05
---

# Empalmar en vez de regenerar

Volver a [[Decisiones]] · Script: [[splice_voice]] · Guía: `docs/cloned-voice.md`

## Contexto
Regenerar una escena entera para corregir una palabra cambia también lo que ya estaba bien (entonación, pausas) y gasta créditos. En la demo de producto fue lo más caro.

## Elección
Generar solo la frase (2-3 variantes si es difícil) y empalmarla con [[splice_voice]]. Antes, copia de la voz aprobada.

## Por qué
- Conserva lo aprobado y cuesta una fracción: una prueba corta de pronunciación ronda los 35 créditos (2026-11-14).
- Lección del 2026-11-14: empalmar desde el silencio anterior a la frase; pegado a mitad, «entonces medio» tras «Desde» sonó «desdeente entonces».

## Consecuencias
Los cortes limpios dentro de una palabra no los detecta nada todavía ([[Problemas conocidos]]); nadie ha oído el último empalme hecho desde la skill ([[Pruebas pendientes]]).

## Fuentes
- `memory/learnings.md` (2026-11-07 demo, 2026-11-14 empalmes)
- `docs/cloned-voice.md` («Copia antes de empalmar»), `docs/workflows/05-product-demo.md`
