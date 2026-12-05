---
type: componente
status: vigente
etapa: publicación
licencia: Apache-2.0
tags: [youtube, cli]
summary: CLI que sube a YouTube como privado u oculto con miniatura, SRT, lista y metadatos en JSON.
updated: 2026-12-05
---

# youtubeuploader

Volver a [[Componentes]] · Decisión: [[youtubeuploader en vez del MCP de YouTube]] · Flujo: [[Workflow 4 Publicar en YouTube]]

**Versión.** v1.25.5 (actividad en agosto de 2026). Mac (`brew`), Windows (zip, no está en winget) y Linux.
**Útil.** `-metaJSON` con `madeForKids` y `containsSyntheticMedia`; `-notify=false`; `-metaJSONout` con la visibilidad real; `-cache` por canal.
**Problemas.** Se para si falla la miniatura (canal sin verificar) y no sube los subtítulos; el token caduca a los 7 días si la app OAuth está en pruebas.
**Alternativa.** youtube-uploader-mcp (MIT, v0.3.1, pocos usuarios: revisar el código antes de darle el canal).

## Fuentes
- `docs/tools.md` §3, `docs/workflows/04-publish-youtube.md`, `memory/learnings.md` (2026-11-10)
