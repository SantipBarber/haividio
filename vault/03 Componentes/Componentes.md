---
type: índice
status: vigente
tags: [componentes]
summary: Herramientas y servicios externos de Haividio, por etapa del vídeo, con licencia y coste.
updated: 2026-12-05
---

# Componentes

Volver a [[Mapa del proyecto]] · Licencias: [[Licencias y dependencias]]

```base
filters:
  and:
    - file.inFolder("03 Componentes")
    - type == "componente"
views:
  - type: table
    name: Componentes
    order: [file.name, etapa, licencia, status, summary]
```

| Etapa | Componentes |
|---|---|
| Edición de tomas | [[video-use]] |
| Voz | [[ElevenLabs]] (principal) · [[Qwen3-TTS]] (alternativa en estudio) |
| Animación y render | [[HyperFrames]] (principal) · [[Remotion]] (alternativa) · [[GSAP]] · [[Pencil]] (diseño) |
| Captura de pantalla | [[Playwright]] |
| Audio y vídeo | [[FFmpeg]] |
| Verificación | [[WhisperX]] · [[RapidOCR]] · [[PySceneDetect]] · [[whisper-cpp y Parakeet]] |
| Publicar y compartir | [[youtubeuploader]] · [[rclone]] |
| Web | [[Cloudflare Workers]] |
| Ejecución de scripts | [[uv y PEP 723]] |

Lo único de pago es ElevenLabs (y Pencil Pro, opcional). El catálogo completo de alternativas está en [[Editores de vídeo con MCP]].
