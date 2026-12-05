---
type: decisión
status: vigente
fecha: 2026-11-07
pr: "#38"
tags: [repositorio, privacidad]
summary: El repo es público (MIT) y solo guarda conocimiento general; datos de proyectos privados y gustos personales se quedan fuera.
updated: 2026-12-05
---

# Repositorio público y contenido general

Volver a [[Decisiones]] · Producto: [[Privacidad y contenido público]]

## Contexto
Al documentar la demo de un proyecto privado, apareció el riesgo de subir nombres de clientes, datos y rutas.

## Elección
- 2026-11-07: el repositorio acumula conocimiento general. Al subir, se quitan clientes, datos, rutas personales y URLs internas; lo útil se generaliza en `docs/`.
- 2026-11-14 (PR #38): tampoco van los gustos personales (voz, canal, estilo propio). `memory/preferences.md` pasa a `memory/conventions.md`, solo con criterios generales.

## Por qué
Es open source y lo usa cualquiera: lo personal no le sirve a nadie más y lo privado no se puede publicar.

## Consecuencias
- Las ramas de vídeos privados (`video/*`) se quedan en local y nunca se suben.
- Antes de cada push se buscan términos privados en el diff.
- Este vault sigue la misma regla.

## Fuentes
- `AGENTS.md` («Reglas»), `memory/conventions.md` (2026-11-07), PR #38 (2026-11-14)
