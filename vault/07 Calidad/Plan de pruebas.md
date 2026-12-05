---
type: calidad
status: vigente
pr: "#30"
tags: [pruebas]
aliases: [testing.md]
summary: Método de docs/testing.md (material real, control que falle, medir, decir lo no visto) y balance de casillas por tirada.
updated: 2026-12-05
---

# Plan de pruebas

Volver a [[Calidad]] · Decisión: [[Probarlo todo con un control que falle]] · Lo que falta: [[Pruebas pendientes]]

## Método (`docs/testing.md`)
1. Con material real: el [[Vídeo de RAG]] es el banco de pruebas.
2. Con un control que deba fallar.
3. Medido y comparado con lo que ya había.
4. Lo que no ve un script lo dice el resultado: qué hay que oír o ver y quién lo hace.
5. Se anota: PR, `memory/learnings.md` y `memory/backlog.md`, con fecha y quién.

## Antes de fusionar cualquier PR
`claude plugin validate .`; si toca una skill, comprobar que se activa; si añade un script, material real y control; guías en es y `.en.md`; decir lo no oído ni visto.

## Balance (casillas de `docs/testing.md`, contadas el 2026-12-05)
| Bloque | Hechas | Abiertas |
|---|---|---|
| [[duck_music]] (#25) | 5 | 1 (control a 0,6) |
| Bloques y `tokens.css` (#26) | 1 | 3 |
| [[make_captions]] y miniatura (#27) | 4 | 2 |
| [[check_render]] (#28) | 3 | 5 |
| [[pencil_to_hyperframes]] (#29) | 5 | 2 |
| Activación de [[faceless-video]] | 4 | 1 |
| Scripts de voz en las skills (#42) | 6 | 2 |
| Voz ([[tts]]) | 4 | 1 |

Ojo: la casilla abierta de voz («oír las pruebas y elegir grafía, tempo y `style`») se resolvió al hacer el vídeo de RAG v2 (`style` 0,3 y ×1,10, `CHANGELOG.md` 0.4.0) y no se marcó ([[Estado de la documentación]]).

## Probado con agentes
Claude Code (Sonnet), pi y OpenCode (GLM) en carpetas vacías, con rutas con espacios y «ñ» (2026-11-24 y 25). Sin probar: Codex, Cursor y Windows.

## Fuentes
- `docs/testing.md`, PR #30, #40, #41, #42
