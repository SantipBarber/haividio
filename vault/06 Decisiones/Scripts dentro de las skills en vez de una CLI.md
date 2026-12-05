---
type: decisión
status: vigente
fecha: 2026-11-24
pr: "#40"
tags: [skills, scripts, uv, cli]
summary: Cada skill lleva sus scripts (PEP 723, uv) y copias de las guías que cita; la CLI haividio se aplaza.
updated: 2026-12-05
---

# Scripts dentro de las skills en vez de una CLI

Volver a [[Decisiones]] · Arquitectura: [[Skills autónomas]] · Investigación: [[Valoración de la CLI de Haividio]]

## Contexto
El plugin 0.3.0 instalado no llevaba `scripts/`: fuera del repo, `python3 scripts/check_publishing.py` fallaba (rc 2). Cinco de las seis skills citaban además `docs/` o `videos/`, que tampoco viajan.

## Opciones
- **a)** Scripts dentro de cada skill, con dependencias PEP 723 y `uv run`.
- **b)** Una CLI mínima `haividio` lanzada con `uvx --from git+…@<versión>`.
- **c)** a) ahora y b) después.

## Elección
a), aprobada el 2026-11-24 y fusionada en tres PR: #40 (cinco scripts), #41 (faceless-video, 0.4.0) y #42 (los cuatro restantes, 0.5.0).

## Por qué
- a) gana en versiones, publicación y red: 5 de 9 scripts no tienen dependencias. b) solo gana en dar el mismo comando en todos los agentes.
- Medido: el clon pesa 7,1 MB y tarda 1,6 s; sin conexión, b falla con tag; WhisperX no resuelve en Python 3.15.
- Esfuerzo estimado: a, medio día a un día; b, 1-1,5 días.
- Criterio de fondo: que sirva con cualquier agente y sin cargar contexto (CLI antes que MCP).

## Consecuencias
- [[sync_skill_references]] mantiene las copias de `docs/` en `references/` (`--check` detecta desfases).
- La CLI se retomaría si hay uso sin agente, otro proyecto o CI, código compartido o rutas de skill que fallen en algún agente.
- Sigue sin decidir la versión mínima de Python ([[Decisiones pendientes]]).

## Fuentes
- PR #40, #41, #42; `CHANGELOG.md` (0.4.0, 0.5.0)
