---
type: índice
status: vigente
tags: [hitos]
summary: Los nueve hitos de Haividio, del 2026-10-31 al 2026-11-25, con su versión del plugin.
updated: 2026-12-05
---

# Hitos

Volver a [[Mapa del proyecto]] · Día a día: [[Cronología]] · Lo siguiente: [[Hoja de ruta]]

```base
filters:
  and:
    - file.inFolder("04 Hitos")
    - type == "hito"
views:
  - type: table
    name: Hitos
    order: [file.name, fecha, status, summary]
    sort:
      - property: file.name
        direction: ASC
```

| Hito | Fechas | Versión | PR |
|---|---|---|---|
| [[H01 Base de conocimiento]] | 2026-10-31 | — | sin PR |
| [[H02 Primer vídeo de RAG]] | 2026-11-01 | — | sin PR |
| [[H03 Windows]] | 2026-11-03 | — | sin PR |
| [[H04 Haividio, web y otros agentes]] | 2026-11-07 a 08 | 0.1.0 – 0.1.1 | #1–#13 |
| [[H05 Nombres en inglés y guías bilingües]] | 2026-11-09 | 0.2.0 | #14–#16 |
| [[H06 Primer vídeo publicado]] | 2026-11-10 a 11 | 0.2.1 – 0.2.2 | #17–#21 |
| [[H07 Plugin 0.3.0]] | 2026-11-11 | 0.3.0 | #22–#32 |
| [[H08 Changelog y vídeo de RAG v2]] | 2026-11-12 a 18 | (0.4.0) | #33–#39 |
| [[H09 Skills autónomas]] | 2026-11-24 a 25 | 0.4.0 – 0.5.0 | #40–#42 |
| [[H10 Fase 1 y plugin 0.5.1]] | 2026-12-05 | 0.5.1 | #43–#44 |
| [[H11 Cabeceras cortas y plugin 0.5.2]] | 2026-12-05 | 0.5.2 | #45 |


## Versiones del plugin (`CHANGELOG.md`)
0.1.0 (2026-10-31 a 11-08) · 0.1.1 (#8) · 0.2.0 (2026-11-09) · 0.2.1 y 0.2.2 (2026-11-10) · 0.3.0 (2026-11-11) · 0.4.0 (2026-11-24) · 0.5.0 (2026-11-25) · 0.5.1 y 0.5.2 (2026-12-05). El PR #25 subió a 0.2.3, pero el changelog la absorbe en la 0.3.0.
