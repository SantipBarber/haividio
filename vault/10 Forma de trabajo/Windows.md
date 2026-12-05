---
type: proceso
status: pendiente
tags: [windows, plataforma]
summary: Guía de Windows (winget, diferencias, enlaces simbólicos, herramientas solo de macOS), escrita pero sin probar en un equipo real.
updated: 2026-12-05
---

# Windows

Volver a [[Mapa del proyecto]] · Hito: [[H03 Windows]]

**Instalación.** winget: `Git.Git`, `GitHub.GitLFS`, `OpenJS.NodeJS.LTS`, `Gyan.FFmpeg`, `Python.Python.3.12`, `astral-sh.uv`, `yt-dlp.yt-dlp`, `Rclone.Rclone`, `Audacity.Audacity` (IDs verificados el 2026-11-03). youtubeuploader, en zip.

**Diferencias.** `encoding="utf-8"` siempre al leer y escribir (el valor por defecto es cp1252). Los enlaces `.agents/skills` y `.claude/skills` se clonan como texto sin el Modo desarrollador: `git clone -c core.symlinks=true` o una unión con `New-Item -ItemType Junction`.

**HyperFrames.** Soportado según el proyecto desde la v0.8.219; si falla el render nativo, WSL2.

**Solo macOS.** Palmier Pro; mlx-audio + Qwen3-TTS (en Windows, PyTorch + CUDA, sin probar); QuickTime (Audacity); `brew install whisper-cpp` (binarios de whisper.cpp o Scribe).

**Estado.** Sin probar en un Windows real; la lista de comprobación está en `docs/windows.md` ([[Pruebas pendientes]]).

## Fuentes
- `docs/windows.md`, `memory/learnings.md` (2026-11-03)
