---
type: hito
status: hecho
fecha: 2026-11-10
pr: "#17–#21"
tags: [youtube, publicar, vídeo]
summary: El vídeo de RAG se publica (6:42, eleven_v4, subtítulos y miniatura), con check_publishing y la app OAuth en producción.
updated: 2026-12-05
---

# H06 Primer vídeo publicado

Volver a [[Hitos]] · Anterior: [[H05 Nombres en inglés y guías bilingües]] · Siguiente: [[H07 Plugin 0.3.0]] · Vídeo: [[Vídeo de RAG]]

## Qué se hizo
- [[publish-youtube]]: revisar qué se ve antes de subir, [[check_publishing]] (`meta` y `result`) y `-notify=false` (PR #17, 0.2.1).
- Vídeo de RAG pulido tras una crítica de diseño: textos de 32 px o más y pie de 40 px; voz regenerada con `eleven_v4` (2.345 créditos), de 6:13 a 6:42; capítulos desde `timeline.json`; SRT por palabra; miniatura como composición de HyperFrames (PR #18, 0.2.2).
- Publicado el 2026-11-10. La miniatura falló con 403 hasta verificar el canal; se puso el 2026-11-11 (PR #19).
- Página de privacidad y `sitemap.xml` (PR #20) y guía de lo que pide Google para publicar la app OAuth (PR #21). App en producción el 2026-11-11: el token ya no caduca a los 7 días.

## Cifras
- 6:42 y −14,2 LUFS (PR #18).

## Qué quedó pendiente
El v1 se retiró el 2026-11-14 al publicar la v2 ([[H08 Changelog y vídeo de RAG v2]]).

## Fuentes
- PR #17–#21, `CHANGELOG.md` 0.2.1 y 0.2.2, `memory/learnings.md` (2026-11-10)
