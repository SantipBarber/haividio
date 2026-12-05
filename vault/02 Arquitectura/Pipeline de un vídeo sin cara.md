---
type: arquitectura
status: vigente
tags: [pipeline, sin-cara]
summary: Los 15 pasos de un vídeo sin cara, de guion a YouTube, con qué fichero produce y consume cada uno.
updated: 2026-12-05
---

# Pipeline de un vídeo sin cara

Volver a [[Arquitectura general]] · Flujo: [[Workflow 3 Vídeo sin cara]] · Skill: [[faceless-video]]

```mermaid
flowchart TD
  G[script.md] -->|aprobación| T[tts → scene-N.mp3 + .words.json]
  T --> CV[check_voice → .check.json]
  CV -->|frase mala| SP[splice_voice]
  SP --> CV
  CV --> AN[animations/ compositions + build_root → index.html, timeline.json]
  AN --> R[render HyperFrames → out/*.mp4]
  R --> CR[check_render → report.json, contact-sheet]
  CR -->|ajustes| AN
  R --> DM[duck_music → bed-ducked.mp3]
  DM --> R
  T --> MC[make_captions → subtitles.srt, capítulos]
  MC --> PB[publishing.json → check_publishing meta / thumb]
  PB -->|confirmación| YU[youtubeuploader → upload-result.json]
  YU --> RS[check_publishing result]
```

| Paso | Produce | Consume | Herramienta |
|---|---|---|---|
| Guion | `script.md` | investigación | agente |
| Voz | `audio/voice/scene-N.mp3`, `.words.json` | `script.md`, `.env`, `pronunciation.json` | [[tts]] |
| Verificar voz | `.check.json` | mp3 + texto | [[check_voice]] |
| Empalme | mp3 y `.words.json` actualizados, `.bak` | locución + toma aprobada | [[splice_voice]] |
| Animación | `compositions/*.html`, `index.html`, `timeline.json` | `.words.json` | HyperFrames, [[build_root]], [[pencil_to_hyperframes]] |
| Render | `out/*.mp4` (1080p30, `--video-bitrate 8M`) | composiciones y audio | [[HyperFrames]] |
| Revisión visual | `report.json`, fotogramas, hoja de contactos | mp4, `timeline.json`, rótulos | [[check_render]] |
| Música | `bed-ducked.mp3` | música + clips de voz | [[duck_music]] |
| Subtítulos y capítulos | `subtitles.srt`, líneas de capítulo | `.words.json`, `timeline.json` | [[make_captions]] |
| Ficha | `publishing.json` | `publishing.md` | agente |
| Validar | ✔/✖, vista previa móvil | ficha, mp4, miniatura | [[check_publishing]] |
| Subir | `upload-result.json` | todo lo anterior | [[youtubeuploader]] |
| Cierre | enlace en `videos/README.md` y en la ficha | resultado | agente |

**En git no van** los mp4, mp3, wav, `out/`, voces anteriores, pruebas A/B ni los `.check.json` (`.gitignore`).

## Fuentes
- Skills y scripts (salida de extracción verificada), `.gitignore`, `docs/workflows/03-faceless-video.md`
