---
type: decisión
status: vigente
fecha: 2026-12-05
tags: [plugin, skills, contexto]
summary: Para que el plugin pese poco en contexto se recortan las cabeceras de las skills; la CLI se descarta porque no ahorraría contexto y perdería la activación automática.
updated: 2026-12-05
---

# Cabeceras cortas en vez de una CLI

Volver a [[Decisiones]] · Relacionadas: [[Scripts dentro de las skills en vez de una CLI]] · [[Valoración de la CLI de Haividio]] · Hito: [[H11 Cabeceras cortas y plugin 0.5.2]]

**Contexto.** Hay usuarios que no instalan plugins con muchas skills porque sus cabeceras se suman al contexto de cada sesión. Se volvió a plantear la CLI para evitarlo.

**Opciones.** Una CLI `haividio` en lugar de skills; recortar las cabeceras; juntar skills (de seis a cuatro).

**Elección.** Recortar las cabeceras (de 3.290 a 2.037 caracteres). La CLI no quita contexto: el agente tiene que saber que existe y cuándo usarla, y se pierde que la skill se cargue sola con el encargo. Las instrucciones de cada skill solo se cargan al usarla.

**Consecuencia.** Cada cambio de cabecera exige repetir las pruebas de activación. Juntar skills queda como idea si el contexto sigue siendo un freno ([[Backlog]]).

## Fuentes
- `docs/testing.md`, `CHANGELOG.md`, PR #45
