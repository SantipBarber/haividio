---
type: decisión
status: vigente
fecha: 2026-11-01
tags: [compartir, drive]
summary: Los borradores pesados se suben a Google Drive con rclone (alcance drive.file), no con el conector de Drive.
updated: 2026-12-05
---

# rclone para compartir borradores

Volver a [[Decisiones]] · Componente: [[rclone]]

**Contexto.** Para recoger opiniones del vídeo de RAG había que mandar un MP4 de decenas de MB.

**Elección.** `rclone copyto` a un remoto `gdrive` con `scope=drive.file`, para que solo vea lo que sube él.

**Por qué.** El conector de Google Drive de claude.ai manda el contenido en base64 dentro de la llamada: no sirve para vídeo.

**Consecuencia.** El client_id compartido de rclone deja de funcionar en 2026: hay que crear uno propio ([[Backlog]]).

## Fuentes
- `memory/learnings.md` (2026-11-01 [publicar])
