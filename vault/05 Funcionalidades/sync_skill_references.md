---
type: funcionalidad
status: hecho
fecha: 2026-11-24
pr: "#40"
tags: [script, skills, mantenimiento]
aliases: [sync_skill_references.py]
summary: Copia a references/ de cada skill las guías en inglés de docs/ que cita, y --check avisa si alguna copia no está al día.
updated: 2026-12-05
---

# sync_skill_references

Volver a [[Funcionalidades]] · Arquitectura: [[Skills autónomas]]

**Qué hace.** Para cada skill, copia sus guías (`.en.md`) a `references/`: quita el enlace «Español» de cabecera, reescribe los enlaces relativos a la copia local (o a GitHub si no hay copia), cambia `<skill-dir>/scripts/…` por la ruta real y mete el aviso de parar si falta un script.

**Mapa.** choose-video-tool ← workflow 5, windows, tools · faceless-video ← editing-and-verification, cloned-voice · pencil-to-hyperframes ← workflow 6, `tokens.css` · publish-youtube ← workflow 4 · visual-identity ← identity, `tokens.css`, open-resources.

**Uso.** `python3 scripts/sync_skill_references.py` escribe; `--check` sale con 1 si hay desfase. Hay que ejecutarlo tras tocar una guía citada ([[Flujo de desarrollo]]).

## Fuentes
- `scripts/sync_skill_references.py`, PR #40
