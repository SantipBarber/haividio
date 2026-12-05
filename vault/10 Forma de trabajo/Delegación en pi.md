---
type: proceso
status: vigente
tags: [pi, agentes, coste]
summary: Trabajo mecánico y de solo lectura delegado en pi con modelos baratos, siempre revisado después.
updated: 2026-12-05
---

# Delegación en pi

Volver a [[Mapa del proyecto]] · Agentes: [[Otros agentes]]

**Casos reales.**
- Renombrado a inglés (PR #15): glm-5.3-flash, 85 ficheros, 0,03 $; auditoría de solo lectura con gpt-6-luna, 0,05 $ (2026-11-09).
- Investigación de verificación con gpt-6-luna, en paralelo a un subagente de Claude (2026-11-07).
- Extracción de este vault con qwen3.7-plus (2026-12-05).

**Lecciones.** Pedirle un informe en un fichero y aplicar los cambios uno mismo evita que toque lo que no debe. Lo que haga pi se revisa como lo de cualquier agente. Fuera de herdr, `pi-task` se lanza con `-s <id>` para poder registrar el coste.

## Fuentes
- `memory/learnings.md` (2026-11-03, 2026-11-09), PR #15
