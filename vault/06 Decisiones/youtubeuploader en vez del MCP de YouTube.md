---
type: decisión
status: vigente
fecha: 2026-11-07
pr: "#8"
tags: [publicar, youtube, cli]
aliases: [youtubeuploader frente al MCP]
summary: La publicación en YouTube va con la CLI youtubeuploader; el MCP queda como alternativa y otros dos se quitan.
updated: 2026-12-05
---

# youtubeuploader en vez del MCP de YouTube

Volver a [[Decisiones]] · Componente: [[youtubeuploader]] · Flujo: [[Workflow 4 Publicar en YouTube]]

## Contexto
El workflow 4 empezó con un MCP de YouTube. Había tres candidatos (youtube-uploader-mcp, mrchevyceleb/youtube-mcp y Composio), con pocos usuarios y acceso completo al canal.

## Opciones
- **youtube-uploader-mcp** (MIT, v0.3.1 del 31-10-2026): sube y además cambia la visibilidad después, pero tiene pocos usuarios; la guía pide revisar su código antes de darle acceso al canal.
- **youtubeuploader** (Apache-2.0, v1.25.5, actividad en agosto de 2026): CLI para Mac (`brew`), Windows y Linux. Sube como privado u oculto con miniatura, SRT, lista y metadatos en JSON.
- mrchevyceleb/youtube-mcp y Composio: se quitaron.

## Elección
youtubeuploader en el workflow 4 y en la skill [[publish-youtube]]. El MCP queda citado como alternativa.

## Por qué
- Una CLI no carga contexto y la puede usar cualquier agente; encaja con la regla general de preferir CLI a MCP (ver [[Scripts dentro de las skills en vez de una CLI]]).
- Declara desde el JSON el contenido sintético y «no es para niños», así que no hace falta Studio (PR #17).
- `-metaJSONout` guarda la respuesta de YouTube, de la que [[check_publishing]] saca la visibilidad real.

## Consecuencias
- Cambiar la visibilidad después se hace con la API y el mismo token (`videos.update`), no con la CLI (aprendizaje del 2026-11-14).
- Hace falta un proyecto de Google Cloud con OAuth y la app publicada; en pruebas, el token caduca a los 7 días.

## Fuentes
- PR #8 (2026-11-07), PR #17 (2026-11-10)
- `docs/tools.md` §3, `docs/workflows/04-publish-youtube.md`
- `memory/learnings.md` (2026-11-10, 2026-11-14)
