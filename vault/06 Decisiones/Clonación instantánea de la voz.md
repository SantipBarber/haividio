---
type: decisión
status: vigente
fecha: 2026-11-01
tags: [voz, clonación]
aliases: [IVC]
summary: La voz clonada se hace con clonación instantánea (IVC) de ElevenLabs a partir de casi dos minutos de muestra limpia.
updated: 2026-12-05
---

# Clonación instantánea de la voz

Volver a [[Decisiones]] · Componente: [[ElevenLabs]] · Guía: `docs/cloned-voice.md`

## Contexto
La voz de serie «Daniel» habla español con algo de acento y más despacio que quien presenta (un 27 % más lento, medido el 2026-11-01).

## Opciones
Clonación instantánea (IVC) o profesional (PVC, más muestra y más espera).

## Elección
IVC con 1:52 de muestra grabada en QuickTime y limpiada con ffmpeg (`highpass=70, afftdn=nr=18, loudnorm TP=-3`; ruido de fondo de −51 a −62 dB).

## Por qué
Suena natural con poca muestra y está disponible al momento. El ID de la voz va en `.env`, nunca en git.

## Consecuencias
- El vídeo de RAG pasó de 7:58 con «Daniel» a 6:11 con la voz clonada.
- El texto que se lee para la muestra está en `docs/voice-sample-text.md`.

## Fuentes
- `memory/learnings.md` (2026-11-01), `memory/backlog.md` (sección «Ahora (en el Mac)»)
- `docs/cloned-voice.md`, `docs/voice-sample-text.md`
