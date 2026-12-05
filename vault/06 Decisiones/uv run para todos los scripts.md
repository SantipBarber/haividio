---
type: decisión
status: vigente
fecha: 2026-12-05
tags: [scripts, python, plugin]
summary: Todos los scripts de las skills se ejecutan con uv run y piden Python 3.10 o posterior; uv trae ese Python si falta.
updated: 2026-12-05
---

# uv run para todos los scripts

Volver a [[Decisiones]] · Relacionadas: [[uv y PEP 723]] · [[Scripts dentro de las skills en vez de una CLI]] · [[Windows]]

**Contexto.** Las guías mezclaban `python3` (3.9 en macOS) y `uv run`, y dos cabeceras PEP 723 pedían 3.10 en scripts probados con 3.9 ([[Estado de la documentación]]).

**Opciones.** Declarar 3.9 como mínimo y probar cada script con él, o ejecutar todos con `uv run`.

**Elección.** `uv run` en guías y skills, y `requires-python = ">=3.10"` en las nueve cabeceras. uv elige un Python compatible (3.12 en el Mac) o lo descarga; si se le fuerza uno incompatible, avisa. README y guía de Windows instalan uv.

**Consecuencia.** Hace falta uv, también para los scripts sin dependencias. A cambio, la versión de Python deja de depender del equipo, también en Windows.

## Fuentes
- `docs/testing.md`, cabeceras de `plugins/video-studio/skills/*/scripts/*.py`, `CHANGELOG.md` (0.5.1)
