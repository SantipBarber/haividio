---
type: componente
status: vigente
etapa: compartir
licencia: MIT
tags: [drive, nube]
summary: Sube renders a Google Drive con alcance drive.file para compartir borradores.
updated: 2026-12-05
---

# rclone

Volver a [[Componentes]] · Decisión: [[rclone para compartir borradores]]

`rclone copyto <fichero> "gdrive:<carpeta>/<nombre>.mp4"` con un remoto `gdrive` de `scope=drive.file`. El client_id compartido se retira en 2026: crear uno propio en Google Cloud (puede ser el mismo proyecto que la API de YouTube) ([[Backlog]]).

## Fuentes
- `memory/learnings.md` (2026-11-01 [publicar])
