---
type: proceso
status: vigente
tags: [docs, mantenimiento]
summary: Desfases encontrados al montar el vault entre la documentación y el estado real (2026-12-05).
updated: 2026-12-05
---

# Estado de la documentación

Volver a [[Mapa del proyecto]] · Brechas: [[Brechas]]

Encontrados al cotejar fuentes el 2026-12-05:

| Dónde | Desfase | Arreglo |
|---|---|---|
| `README.md` («Skills») | Lista cinco skills; falta `pencil-to-hyperframes` (desde la 0.3.0) | Añadir la fila (es y en) |
| `docs/other-agents.md` | «encuentra las cinco skills» (son seis) | Actualizar la cifra (es y en) |
| `docs/style/identity.md` | Sigue como «propuesta, pendiente de elegir dirección» aunque se usa la D | Decidir ([[Decisiones pendientes]]) |
| `docs/testing.md` («Voz») | Casilla de «oír las pruebas y elegir grafía, tempo y `style`» abierta, pero se eligió en la v2 | Marcarla con fecha |
| Cabeceras PEP 723 | `check_publishing` y `pencil_to_hyperframes` piden ≥ 3.10, pero se probaron con 3.9 | Decidir el Python mínimo |
| `memory/learnings.md` | Sin entradas desde el 2026-11-14 | Pasar lo aprendido en #40-#42 |
| `memory/backlog.md` | Cambio local sin commitear (voz alternativa, 2026-11-27) | Commitear o descartar |
| `CHANGELOG.md` | El PR #25 subió el plugin a 0.2.3, versión que no figura | Nada; es histórico |
| Guías sin `.en.md` | `clonify`, `ai-engineering-library`, `voice-sample-text`, `web` | A propósito ([[Guías en dos idiomas]]) |

## Fuentes
- Cotejo de `README.md`, `docs/`, `memory/`, cabeceras de scripts y `git status` (2026-12-05)
