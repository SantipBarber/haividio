---
type: hito
status: hecho
fecha: 2026-11-24
pr: "#40–#42"
tags: [skills, plugin, uv]
summary: Plugin 0.4.0 y 0.5.0 - cada skill lleva sus nueve scripts (PEP 723) y sus guías, y para si falta un script; probado con tres agentes.
updated: 2026-12-05
---

# H09 Skills autónomas

Volver a [[Hitos]] · Anterior: [[H08 Changelog y vídeo de RAG v2]] · Arquitectura: [[Skills autónomas]] · Siguiente: [[Hoja de ruta]]

## Objetivo
Que el plugin instalado funcione en cualquier proyecto y con cualquier agente, no solo dentro del repo.

## Qué se hizo
- Valoración de la CLI frente a scripts en las skills ([[Valoración de la CLI de Haividio]]) → [[Scripts dentro de las skills en vez de una CLI]].
- PR #40 (2026-11-24): cinco scripts a su skill, copias de `docs/` en `references/` con [[sync_skill_references]] y [[Parar si falta un script]].
- PR #41 (2026-11-24): activación de [[faceless-video]] en pasos sueltos; plugin 0.4.0.
- PR #42 (2026-11-25): [[tts]], [[check_voice]] y [[splice_voice]] a faceless-video; [[detect_glitches]] a talking-video; plugin 0.5.0.

## Cifras
- PR #40: 9 de 9 ejecuciones bien y 9 de 9 controles que paran (Claude Code, pi y OpenCode).
- PR #41: sin scripts para 11 de 11 (antes, 0 de 4); independiente: Claude 4/4, pi 3/3, OpenCode 3/3.
- PR #42: 9 de 9 con scripts; sin scripts paran 8 de 9.

## Qué quedó pendiente
Generar voz de verdad desde la skill, WhisperX de cero en otro equipo, Codex, Cursor, Windows, `plugin install` de la 0.5.0 y oír un empalme ([[Pruebas pendientes]]); Python mínimo ([[Decisiones pendientes]]).

## Fuentes
- PR #40, #41, #42; `CHANGELOG.md` 0.4.0 y 0.5.0; `docs/testing.md`
