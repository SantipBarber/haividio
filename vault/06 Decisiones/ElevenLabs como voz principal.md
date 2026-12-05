---
type: decisión
status: vigente
fecha: 2026-11-01
tags: [voz, tts]
summary: La voz en off sale de ElevenLabs; Qwen3-TTS en local perdió la prueba A/B por entonación y pausas, y se volverá a probar.
updated: 2026-12-05
---

# ElevenLabs como voz principal

Volver a [[Decisiones]] · Componentes: [[ElevenLabs]] · [[Qwen3-TTS]] · Investigación: [[Voz alternativa a ElevenLabs]]

## Contexto
El vídeo de RAG necesitaba una voz en off en español que sonara humana. ElevenLabs es lo único de pago del proyecto.

## Opciones
- ElevenLabs con clonación instantánea (plan Starter).
- Qwen3-TTS 0.6B y 1.7B en local (Apache 2.0), con mlx-audio: en el M4, RTF 0,53 y 0,72.

## Elección
ElevenLabs, tras una prueba A/B de la escena 1 a la misma velocidad (2026-11-01). Desde el 2026-11-10 con el modelo `eleven_v4`.

## Por qué
Entonación más natural y mejor manejo de pausas y silencios. Qwen3-TTS dice el texto exacto, pero se generó frase a frase y las pausas fijas entre frases sonaban peor.

## Consecuencias
- Coste por créditos (10.000 al mes ≈ 10.000 caracteres en el plan gratuito; regenerar 14 escenas con `eleven_v4` costó 2.345 créditos, 2026-11-10).
- Las voces castellanas nativas de la biblioteca exigen plan de pago; el plan gratuito no las deja usar por API (402).
- Abierta la revancha: Qwen3-TTS generando el párrafo entero y Qwen-Audio-3.1-TTS-Flash en la nube ([[Voz alternativa a ElevenLabs]]).

## Fuentes
- `memory/learnings.md` (2026-11-01, 2026-11-10), `memory/backlog.md` («Voz de…», «Voz alternativa a ElevenLabs»)
- `docs/cloned-voice.md`
