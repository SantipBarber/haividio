---
type: índice
status: vigente
tags: [investigación]
summary: Índice de investigaciones: verificación, features del plugin, voz alternativa, CLI y editores con MCP.
updated: 2026-12-05
---

# Investigación

Volver a [[Mapa del proyecto]]

```base
filters:
  and:
    - file.inFolder("09 Investigación")
    - type == "investigación"
views:
  - type: table
    name: Investigación
    order: [file.name, fecha, status, summary]
    sort:
      - property: fecha
        direction: ASC
```

- [[Editores de vídeo con MCP]] (2026-10-31) — catálogo inicial de herramientas.
- [[Investigación de verificación]] (2026-11-07) — cómo comprobar voz, render y mezcla sin oírlos.
- [[Investigación de features del plugin]] (2026-11-11) — 14 casos de uso y su top 5.
- [[Valoración de la CLI de Haividio]] (2026-11-24) — scripts en las skills frente a CLI.
- [[Voz alternativa a ElevenLabs]] (2026-11-27) — Qwen3-TTS local y Qwen-Audio en la nube.
