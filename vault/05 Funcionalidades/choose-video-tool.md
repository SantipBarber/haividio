---
type: funcionalidad
status: hecho
fecha: 2026-10-31
pr: "#14"
tags: [skill]
aliases: [elegir-herramienta-video]
summary: Skill que decide qué herramienta y qué workflow usar según el tipo de vídeo y explica cómo usarlos.
updated: 2026-12-05
---

# choose-video-tool

Volver a [[Funcionalidades]] · Arquitectura: [[Plugin video-studio]]

**Qué hace.** Ante «quiero hacer un vídeo» o «¿con qué hago esto?», elige herramienta y workflow (tomas, animaciones, sin cara, short, demo, publicar) y explica cómo usarla.

**Se activa con** «¿con qué hago este vídeo?», «quiero hacer un vídeo», «qué herramienta uso», «editar mis tomas», «hacer un short» (y sus equivalentes en inglés).

**Lleva.** Sin scripts. En `references/`, copias de `docs/tools.en.md`, `docs/windows.en.md` y `docs/workflows/05-product-demo.en.md`.

**Historia.** Creada el 2026-10-31 como `elegir-herramienta-video`; renombrada en la 0.2.0 ([[Skills en inglés con activación bilingüe]]).

## Fuentes
- `plugins/video-studio/skills/choose-video-tool/SKILL.md`, `scripts/sync_skill_references.py`
