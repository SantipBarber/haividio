---
type: índice
status: vigente
tags: [funcionalidades]
summary: Índice de workflows, skills y scripts, con su PR y su estado.
updated: 2026-12-05
---

# Funcionalidades

Volver a [[Mapa del proyecto]] · Arquitectura: [[Arquitectura general]]

```base
filters:
  and:
    - file.inFolder("05 Funcionalidades")
    - type == "funcionalidad"
views:
  - type: table
    name: Funcionalidades
    order: [file.name, tags, status, pr, fecha, summary]
    sort:
      - property: fecha
        direction: ASC
```

## Workflows (un flujo por tipo de vídeo)
[[Workflow 1 Vídeo hablado]] · [[Workflow 2 Animaciones]] · [[Workflow 3 Vídeo sin cara]] · [[Workflow 4 Publicar en YouTube]] · [[Workflow 5 Demo de producto]] · [[Workflow 6 Pencil a HyperFrames]]

## Skills (plugin `video-studio` 0.5.0)
| Skill | Workflows | Scripts |
|---|---|---|
| [[choose-video-tool]] | todos | — |
| [[talking-video]] | 1, 2 | [[detect_glitches]] |
| [[faceless-video]] | 3, 5 | [[tts]] · [[check_voice]] · [[splice_voice]] · [[duck_music]] · [[check_render]] |
| [[visual-identity]] | 2, 3, 5, 6 | — |
| [[publish-youtube]] | 4 | [[check_publishing]] · [[make_captions]] |
| [[pencil-to-hyperframes]] | 6 | [[pencil_to_hyperframes]] |

## Fuera del plugin
- [[build_root]] — propio del vídeo de RAG.
- [[sync_skill_references]] — mantenimiento de las copias de `docs/` en las skills.
