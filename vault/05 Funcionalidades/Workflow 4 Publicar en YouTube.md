---
type: funcionalidad
status: hecho
fecha: 2026-11-07
pr: "#8"
tags: [workflow, youtube]
aliases: [04-publish-youtube]
summary: Configurar Google Cloud y OAuth, generar subtítulos, capítulos y miniatura, validar la ficha, subir como privado u oculto y comprobar la visibilidad.
updated: 2026-12-05
---

# Workflow 4 Publicar en YouTube

Volver a [[Funcionalidades]] · Skill: [[publish-youtube]] · Componente: [[youtubeuploader]]

**Pasos.** Proyecto de Google Cloud con YouTube Data API v3 y pantalla de consentimiento OAuth → publicar la app (en pruebas, el token caduca a los 7 días; necesita página de privacidad y marca) → SRT, capítulos y miniatura desde el proyecto → `check_publishing meta` → subir con confirmación (`-notify=false`, `-metaJSONout`) → `check_publishing result`.

**Avisos.**
- Proyectos sin auditar: la referencia de la API dice que lo subido queda privado; una fuente de noviembre de 2026 dice que Google lo levantó en octubre, y la prueba del 2026-11-10 lo confirma (oculto y público respetados).
- La miniatura personalizada exige el canal verificado por teléfono; si falla, youtubeuploader se para y no sube los subtítulos (se suben aparte con `captions.insert`).
- Varios canales en una cuenta: el token vale para el canal que se elige al autorizar; un `-cache` por canal y comprobar `snippet.channelTitle`.
- youtubeuploader no está en winget: zip en Windows.

**Estado.** Primera subida real el 2026-11-10 ([[H06 Primer vídeo publicado]]).

## Fuentes
- `docs/workflows/04-publish-youtube.md`, `memory/learnings.md` (2026-11-10, 2026-11-14)
