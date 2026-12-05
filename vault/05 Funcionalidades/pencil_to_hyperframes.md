---
type: funcionalidad
status: hecho
fecha: 2026-11-11
pr: "#29"
tags: [script, pencil, hyperframes]
aliases: [pencil_to_hyperframes.py]
summary: Convierte el HTML exportado de Pencil en una composición de HyperFrames, con estados entre fotogramas y borrador de animación.
updated: 2026-12-05
---

# pencil_to_hyperframes

Volver a [[Funcionalidades]] · Skill: [[pencil-to-hyperframes]] · Componente: [[Pencil]] · Flujo: [[Workflow 6 Pencil a HyperFrames]]

**Qué hace.** Ids estables por capa (`Tracker/Paso 01` → `#<prefijo>-tracker-paso-01`), fuentes de Google descargadas a `assets/fonts/`, imágenes copiadas a `assets/pencil/`, colores como `var(--nombre, #hex)` con `--tokens`, y una línea de tiempo vacía registrada. Con varios fotogramas escribe `<nombre>.states.json` (qué cambia, entra o sale); con `--draft --at 0,6,12` monta un borrador animado entre estados.

**Dependencias.** Python ≥ 3.10 según su cabecera (se ejecutó con 3.9 el 2026-11-24), sin dependencias.

**Pruebas (2026-11-11).** KF 03 del vídeo de RAG: `check` sin errores y 1 nivel de gris de 255 de diferencia media con el PNG. Storyboard de tres fotogramas: estados que coinciden con cada PNG. Borrador de 18 s: [[check_render]] encuentra los 9 rótulos. La prueba sacó varios fallos, ya arreglados (lienzo sin nombre, imágenes relativas al .pen, style con comillas simples, transición que pasaba por verde).

**Falta.** Un diseño con `<img>`, SVG e instancias, y una fuente que no sea Geist ([[Pruebas pendientes]]).

## Fuentes
- PR #29, #32; `docs/testing.md` (#29); `memory/learnings.md` (2026-11-11 [pencil])
