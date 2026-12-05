---
type: funcionalidad
status: hecho
fecha: 2026-11-11
pr: "#29"
tags: [workflow, pencil, diseño]
aliases: [06-pencil-to-hyperframes]
summary: Diseñar fotogramas clave en Pencil, exportarlos por MCP y convertirlos en una composición de HyperFrames que solo falta animar.
updated: 2026-12-05
---

# Workflow 6 Pencil a HyperFrames

Volver a [[Funcionalidades]] · Skill: [[pencil-to-hyperframes]] · Script: [[pencil_to_hyperframes]] · Componente: [[Pencil]]

**Pasos.** Diseñar con capas con nombre → exportar por MCP con ruta (`uri`) explícita → convertir con el script → `npx hyperframes check` y `snapshot` → animar por id.

**Varios fotogramas = estados, no diapositivas.** El primero es la composición y los demás van a `.states.json`; con `--draft` sale la escena entera.

**Probado (2026-11-11).** KF 03 del vídeo de RAG: 96 capas con id y 76 colores pasados a variables. Storyboard de tres fotogramas. Escena con `--draft --at 0,6,12 --duration 18` renderizada en 11 s.

**Riesgo.** El MCP de Pencil actúa sobre el `.pen` abierto si la ruta no existe; nunca editar un `.pen` por otra vía ([[Problemas conocidos]]).

## Fuentes
- `docs/workflows/06-pencil-to-hyperframes.md`, `docs/testing.md` (#29)
