---
type: arquitectura
status: vigente
tags: [código, estructura]
summary: Qué vive en cada carpeta del repositorio.
updated: 2026-12-05
---

# Mapa del código

Volver a [[Arquitectura general]]

```text
AGENTS.md · CLAUDE.md          instrucciones comunes (CLAUDE.md importa AGENTS.md)
README(.en).md                 portada, tabla de workflows, instalación
CHANGELOG(.en).md              versiones del plugin y «Pendiente»
CONTRIBUTING · CODE_OF_CONDUCT es + en
.claude-plugin/marketplace.json  marketplace «haividio»
.claude/skills · .agents/skills  enlaces a plugins/video-studio/skills
.github/                       plantillas de issue (bug, propuesta, informe de prueba) y PR; web.yml
plugins/video-studio/          el plugin (plugin.json 0.5.0, skills/*/{SKILL.md,scripts,references})
scripts/sync_skill_references.py  copias de docs/ en las skills
docs/                          guías es + .en.md; workflows/01-06; style/ (identity, tokens.css, banner, readme.pen)
memory/                        learnings, conventions, backlog (README con las reglas)
videos/_template/              README, REVIEW, publishing
videos/2026-10-31-rag-2026/    el vídeo de RAG: script, sources, design/, animations/, thumbnail/, subtitles.srt
site/                          haividio.dev (es, /en, privacidad, sitemap, assets)
vault/                         este segundo cerebro (Obsidian)
package.json · justfile · wrangler.jsonc   paquete de pi, recetas, Worker
```

**Fuera de git.** `.env` (claves), audio y vídeo pesados, `out/`, voces anteriores, pruebas A/B y de pronunciación, y las carpetas de vídeos privados (excluidas en local con `.git/info/exclude`).

## Fuentes
- `README.md` («Estructura»), `.gitignore`, listado del repo (2026-12-05)
