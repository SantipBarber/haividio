---
type: funcionalidad
status: hecho
fecha: 2026-10-31
pr: "#17"
tags: [skill, youtube, publicar]
aliases: [publicar-youtube]
summary: Skill que revisa lo que se ve, prepara título, descripción con capítulos, etiquetas y miniatura, valida la ficha y sube como privado u oculto.
updated: 2026-12-05
---

# publish-youtube

Volver a [[Funcionalidades]] · Flujo: [[Workflow 4 Publicar en YouTube]] · Componente: [[youtubeuploader]]

**Qué hace.** Revisión de lo que se ve en pantalla, título, descripción con capítulos, etiquetas, miniatura, validación contra las reglas de YouTube y subida con youtubeuploader. Ver [[Subir como privado u oculto]].

**Se activa con** «súbelo a YouTube», «publica el vídeo», «prepara el título y la descripción», «capítulos del vídeo», «quiero mandar el vídeo por enlace».

**Lleva.** [[check_publishing]] y [[make_captions]] en `scripts/`; copia del workflow 4 en `references/`.

**Historia.** Con MCP al principio, con youtubeuploader desde el PR #8; revisión previa y validación desde el PR #17 (0.2.1).

## Fuentes
- `plugins/video-studio/skills/publish-youtube/SKILL.md`, PR #8, #17, #27
