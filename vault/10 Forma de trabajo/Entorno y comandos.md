---
type: proceso
status: vigente
tags: [entorno, mac, comandos]
summary: Instalación en el Mac y los comandos de uso diario (HyperFrames, scripts, plugin, web).
updated: 2026-12-05
---

# Entorno y comandos

Volver a [[Mapa del proyecto]] · Windows: [[Windows]]

**Instalación en Mac.** `brew install ffmpeg node` (Node 22+), clonar el repo, plugin de HyperFrames (con git-lfs), `npx hyperframes browser ensure` y `npx hyperframes doctor`. Claves en `.env`. `uv` para los scripts con dependencias.

**Comandos frecuentes.**
| Para | Comando |
|---|---|
| Nuevo proyecto de HyperFrames | `npx hyperframes init <nombre> --example=blank --non-interactive` |
| Comprobar, previsualizar, renderizar | `npx hyperframes check` · `preview` (en Chrome) · `snapshot --at 1,5,10` · `render -o salida.mp4 -q delivery --video-bitrate 8M` |
| Catálogo | `npx hyperframes catalog <palabras>` · `npx hyperframes add <nombre>` |
| Un script de una skill | `uv run plugins/video-studio/skills/<skill>/scripts/<script>.py …` |
| Copias de las guías | `python3 scripts/sync_skill_references.py [--check]` |
| Validar el plugin | `claude plugin validate .` |
| Actualizar el plugin instalado | `claude plugin update video-studio@haividio` |
| Publicar la web a mano | `just deploy` · `just deploy-check` |

**Antes de un render pesado** mirar qué hay en marcha en el equipo.

## Fuentes
- `README.md`, `memory/learnings.md` (HyperFrames), `justfile`, `docs/other-agents.md`
