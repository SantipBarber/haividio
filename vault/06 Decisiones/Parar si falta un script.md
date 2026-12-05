---
type: decisión
status: vigente
fecha: 2026-11-24
pr: "#41"
tags: [skills, seguridad, agentes]
summary: Si una skill no encuentra su script, el agente para y avisa; no lo reescribe ni busca o descarga otra copia.
updated: 2026-12-05
---

# Parar si falta un script

Volver a [[Decisiones]] · Arquitectura: [[Skills autónomas]] · Skill: [[faceless-video]]

## Contexto
En las pruebas de las skills autónomas, con una instalación sin scripts, los agentes hacían el trabajo a mano: en Pencil uno escribió el formato de memoria y otro lo dio por verificado; OpenCode llegó a descargar los scripts de GitHub y ejecutarlos.

## Elección
Una frase en cada skill con scripts, y en las `references/` de faceless-video: si falta el script, parar y decirlo, aunque no se pueda preguntar; no reescribirlo, ni buscar, descargar o usar otra copia; proponer reinstalar.

## Por qué
Un resultado hecho a mano parece igual de bueno y no lo es; el usuario tiene que enterarse de que la instalación está rota.

## Consecuencias
- Resultados (2026-11-24): sin scripts y sin nombrar la skill, paran Claude 4 de 4, pi 3 de 3 y OpenCode 3 de 3.
- Antes del #41, faceless-video en Claude solo paraba 1 de 4: el fallo era de activación, no de la frase; se amplió su descripción.
- La frase reduce el riesgo, no lo impide: pi buscó con `find` pese a ella, sin usar lo que encontró.

## Fuentes
- PR #40 («Límite conocido»), PR #41; `CHANGELOG.md` 0.4.0
