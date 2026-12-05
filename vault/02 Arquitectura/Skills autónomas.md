---
type: arquitectura
status: vigente
pr: "#40"
tags: [skills, scripts]
summary: Cada skill lleva sus scripts (scripts/) y copias en inglés de las guías que cita (references/) para funcionar fuera del repo.
updated: 2026-12-05
---

# Skills autónomas

Volver a [[Arquitectura general]] · Decisiones: [[Scripts dentro de las skills en vez de una CLI]] · [[Parar si falta un script]] · Hito: [[H09 Skills autónomas]]

```text
plugins/video-studio/skills/<skill>/
  SKILL.md         cuerpo en inglés, activación en es + en
  scripts/*.py     dependencias PEP 723, se ejecutan con uv run
  references/*.md  copias de docs/*.en.md (las genera sync_skill_references)
```

- **Fuente única:** las guías se editan en `docs/`; [[sync_skill_references]] regenera las copias y `--check` detecta desfases.
- **Reparto de scripts:** [[faceless-video]] lleva cinco, [[publish-youtube]] dos, [[pencil-to-hyperframes]] y [[talking-video]] uno cada una.
- **Si falta un script:** parar y avisar; no reescribirlo ni buscar otra copia.
- **Límite:** fuera del repo el agente no tiene `AGENTS.md`, la memoria ni el resto de guías; para un vídeo completo, mejor trabajar dentro del repo.

## Fuentes
- PR #40, #41, #42; `docs/other-agents.md`; `scripts/sync_skill_references.py`
