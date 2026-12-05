---
type: investigación
status: hecho
fecha: 2026-10-31
tags: [herramientas, mcp, editores]
summary: Catálogo de editores de escritorio con MCP, skills de código y herramientas de publicación, con precio y madurez (octubre de 2026).
updated: 2026-12-05
---

# Editores de vídeo con MCP

Volver a [[Investigación]] · Producto: [[Competencia y alternativas]]

**Pregunta.** ¿Con qué puede editar y producir vídeo un agente: un editor de escritorio con MCP, o herramientas de código?

**Hallazgos (`docs/tools.md`, octubre de 2026).**
- **Editores con MCP:** Palmier Pro (macOS 26 + Apple Silicon, GPLv3), Velorn (GPLv3, de una sola persona), DaVinci Resolve MCP (exige Resolve Studio de pago), Premiere Pro MCP, fcp-mcp-server, Descript MCP (nube de pago), Kdenlive MCP (experimental), OpusClip e invideo (nube de pago). Varios marcados ⚠️ porque no se pudieron verificar en su repositorio oficial.
- **Código:** [[video-use]] (MIT) para tomas, [[HyperFrames]] (Apache 2.0) y [[Remotion]] para animación, auto-editor + Whisper y videocut-skills como alternativas gratuitas.
- **Publicación:** [[youtubeuploader]] recomendado; youtube-uploader-mcp como alternativa.

**Conclusión.** Las herramientas de código ganan: el agente las ejecuta directamente desde la terminal y no hace falta un MCP de FFmpeg. Stacks recomendados: video-use → youtubeuploader para vídeo hablado; HyperFrames + ElevenLabs → youtubeuploader para vídeo sin cara.

**Descartado.** Clonify: no es un editor de vídeo, es una plataforma de formación (`docs/clonify.md`).

## Fuentes
- `docs/tools.md`, `docs/clonify.md`, `memory/learnings.md` (2026-10-31 [herramientas])
