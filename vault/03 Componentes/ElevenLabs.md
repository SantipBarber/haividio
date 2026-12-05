---
type: componente
status: vigente
etapa: voz
licencia: servicio de pago
tags: [voz, tts, música, stt]
summary: Voz clonada y de serie, tiempos por palabra, transcripción (Scribe), música y efectos; la única pieza de pago.
updated: 2026-12-05
---

# ElevenLabs

Volver a [[Componentes]] · Decisiones: [[ElevenLabs como voz principal]] · [[Clonación instantánea de la voz]] · Script: [[tts]]

**Para qué lo usamos.** Voz en off (clon IVC), `with-timestamps` para los tiempos por palabra, Scribe para transcribir en [[video-use]], música (máx. 5 min por pista) y efectos.

**Modelos medidos con la voz clonada (`docs/cloned-voice.md`, noviembre de 2026).**
| Modelo | Palabras/min | Pausa máx. | Nota |
|---|---|---|---|
| `eleven_multilingual_v2` | 204 | 0,18 s | sonó «un poco a robot» |
| v2 con `previous_text`/`next_text` | 175 | 0,6 s | — |
| `eleven_v3` | 209 | — | sin `<break>` |
| `eleven_v4` | 173 | 0,56 s | **elegido**: el más real; sin `<break>` |

**Coste.** ~0,4 créditos por carácter con `eleven_v4` (2026-11-14); 10.000 créditos/mes ≈ 10.000 caracteres en el plan gratuito; regenerar 14 escenas costó 2.345 créditos (2026-11-10). El plan gratuito no deja usar voces de la biblioteca por API (402).

**Problemas.** `speed` no hace nada con `eleven_v4` (mismo texto: 22,6 / 22,6 / 22,1 s); cambia palabras a veces («media» por «medio»); siglas y anglicismos necesitan grafía fonética; Music responde a veces 429 `system_busy`.

**Clave.** Restringida a TTS, STT, efectos, música, alineación y modelos; falta `user_read` para consultar créditos. En `.env`.

**Alternativas.** [[Qwen3-TTS]] y Qwen-Audio ([[Voz alternativa a ElevenLabs]]). MCP alojado en `https://api.elevenlabs.io/v1/mcp`; el `elevenlabs-mcp` local está archivado desde el 2026-08-20.

## Fuentes
- `docs/cloned-voice.md`, `memory/learnings.md` (ElevenLabs, voz), `memory/backlog.md`
