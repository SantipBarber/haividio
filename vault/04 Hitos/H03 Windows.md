---
type: hito
status: hecho
fecha: 2026-11-03
tags: [windows, plataforma]
summary: Adaptación a Windows sobre el papel: guía con winget, UTF-8 en los scripts y fin de línea LF; sin probar en un Windows real.
updated: 2026-12-05
---

# H03 Windows

Volver a [[Hitos]] · Anterior: [[H02 Primer vídeo de RAG]] · Siguiente: [[H04 Haividio, web y otros agentes]] · Guía: [[Windows]]

## Qué se hizo
- `docs/windows.md`: instalación con winget (IDs verificados en microsoft/winget-pkgs), diferencias de comandos y herramientas solo de macOS.
- `encoding="utf-8"` en `build_root.py` (en Windows el valor por defecto es cp1252); en el Mac genera el mismo `index.html`.
- `.gitattributes` con `eol=lf`.

## Qué quedó pendiente
Probarlo en un Windows real con la lista de `docs/windows.md`. HyperFrames dice soportar Windows desde la v0.8.219; si falla el render nativo, WSL2 ([[Pruebas pendientes]]).

## Commits
`ef4dc40`

## Fuentes
- `docs/windows.md`, `memory/backlog.md` («Windows (03-11)»), `memory/learnings.md` (2026-11-03)
