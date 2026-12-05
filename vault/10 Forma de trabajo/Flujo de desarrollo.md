---
type: proceso
status: vigente
tags: [proceso, git, pr]
summary: Cómo entra un cambio - rama desde main, plan aprobado, pruebas con control, guías en dos idiomas, changelog, versión del plugin y PR sin fusionar.
updated: 2026-12-05
---

# Flujo de desarrollo

Volver a [[Mapa del proyecto]] · Decisión: [[Un PR por tema con su línea de changelog]]

1. **Al empezar:** `git pull` en `main` y leer `memory/learnings.md`, `conventions.md` y `backlog.md`.
2. **Para un vídeo:** leer README, `docs/tools.md` y el workflow; mirar `videos/README.md`; aplicar la identidad; copiar `videos/_template/`. **Proponer el plan y esperar aprobación** antes de renderizar o cortar.
3. **Rama nueva desde `origin/main`** (en un worktree temporal si la carpeta principal tiene trabajo privado), un tema por PR.
4. **Probar** con material real y un control que deba fallar; anotar en `docs/testing.md` ([[Plan de pruebas]]).
5. **Documentar:** guía en es y `.en.md`; si toca una guía citada por una skill, `python3 scripts/sync_skill_references.py` ([[sync_skill_references]]); web en los dos idiomas.
6. **Changelog:** una línea en `CHANGELOG.md` y `CHANGELOG.en.md` en «Sin publicar»; quitar de «Pendiente» lo resuelto.
7. **Versión del plugin** si cambia una skill: en `plugin.json` y `marketplace.json` a la vez.
8. **Antes del push:** `claude plugin validate .`; buscar términos privados en el diff ([[Repositorio público y contenido general]]).
9. **PR** con descripción breve: qué cambia, qué se probó y con qué, y qué no se ha oído ni visto. Squash. El mantenedor decide la fusión.
10. **Tras fusionar:** la web se publica sola; actualizar el plugin instalado y reiniciar las sesiones.
11. **Al cerrar un vídeo:** README de su carpeta, línea en `videos/README.md`, `REVIEW.md` y lo aprendido en `docs/`.

## Fuentes
- `AGENTS.md`, `CONTRIBUTING.md`, `docs/testing.md` («Antes de fusionar cualquier PR»)
