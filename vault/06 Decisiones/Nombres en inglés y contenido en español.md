---
type: decisión
status: vigente
fecha: 2026-10-31
pr: "#15"
tags: [idioma, convenciones]
summary: Carpetas, ficheros y código en inglés; contenido de guías y vídeos en español; comentarios en español permitidos.
updated: 2026-12-05
---

# Nombres en inglés y contenido en español

Volver a [[Decisiones]] · Relacionado: [[Skills en inglés con activación bilingüe]] · [[Guías en dos idiomas]]

## Contexto
El repositorio empezó con nombres en español (`memoria/`, `docs/estilo/`, `videos/_plantilla/`, `guion.md`).

## Elección
Decidido el 2026-10-31 y hecho el 2026-11-09 (PR #15): 85 renombrados con `git mv` y todas las referencias actualizadas, también la web.

## Por qué
Que el proyecto sirva fuera del mundo hispanohablante y a cualquier agente, sin que el contenido deje de estar en español.

## Consecuencias
- Hecho con pi: glm-5.3-flash renombró (0,03 $) y gpt-6-luna auditó en solo lectura (0,05 $); los hallazgos se aplicaron a mano ([[Delegación en pi]]).
- Los enlaces antiguos a ficheros de GitHub dejaron de funcionar (GitHub no redirige ficheros renombrados).
- Quedan dos cosas fuera de git: nombres de capa en español en `design/scene3.pen` y la pista local de música que espera `build_root.py` ([[Backlog]]).

## Fuentes
- PR #15, `memory/conventions.md` (2026-10-31), `memory/backlog.md` («Tarea: pasar nombres a inglés»), `memory/learnings.md` (2026-11-09)
