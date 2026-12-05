---
type: decisión
status: vigente
fecha: 2026-11-07
tags: [verificación, licencias]
summary: Las herramientas de verificación se eligen libres, gratuitas y locales; ElevenLabs sigue siendo la única pieza de pago.
updated: 2026-12-05
---

# Libre y gratis primero en la verificación

Volver a [[Decisiones]] · Investigación: [[Investigación de verificación]] · Calidad: [[Verificación automática]]

## Contexto
Dos investigaciones independientes (2026-11-07, un subagente de Claude y pi con gpt-6-luna) buscaron cómo comprobar voz, render y mezcla sin oírlos.

## Elección
WhisperX (BSD-2), RapidOCR (Apache-2.0), PySceneDetect y `freezedetect`/`sidechaincompress` de ffmpeg, todo en local.

## Descartados
Chatterbox (retirado y con marca de agua), Fish Audio S2 (licencia de investigación), F5-TTS y XTTS v2 (pesos no comerciales), Gemini (de pago; como mucho segunda opinión) y UTMOSv2 como único medidor (inestable).

## Por qué
Que cualquiera pueda repetirlo sin pagar ni enviar su material fuera. Ninguna medida decide si algo suena bien: sirven para saber qué escuchar primero.

## Fuentes
- `memory/backlog.md` («Verificación automática (investigación del 07-11)»)
