---
type: arquitectura
status: vigente
tags: [arquitectura]
summary: Cómo encajan instrucciones, skills, scripts, guías, memoria, vídeos y web, con un diagrama.
updated: 2026-12-05
---

# Arquitectura general

Volver a [[Mapa del proyecto]] · Código: [[Mapa del código]]

Haividio no es una aplicación: es conocimiento que un agente lee y herramientas que ejecuta. Tiene cuatro capas:

1. **Instrucciones:** `AGENTS.md` (común a todos los agentes; `CLAUDE.md` lo importa) con reglas, memoria y changelog.
2. **Skills** del [[Plugin video-studio]], en formato abierto Agent Skills, cada una con sus scripts y copias de sus guías ([[Skills autónomas]]).
3. **Conocimiento:** guías en `docs/` (es + en), un workflow por tipo de vídeo y la [[Memoria del proyecto]] (`memory/`).
4. **Trabajo:** una carpeta por vídeo en `videos/` desde `_template`, y la [[Web haividio.dev]] en `site/`.

```mermaid
flowchart LR
  U[Persona] -->|pide un vídeo| A[Agente\nClaude Code · pi · OpenCode · Codex · Cursor]
  A -->|lee| I[AGENTS.md\nmemory/]
  A -->|carga| S[Skills\n.claude/skills · .agents/skills]
  S --> P[plugins/video-studio/skills/*]
  P --> SC[scripts/ PEP 723]
  P --> RF[references/\ncopias de docs/]
  D[docs/ es+en] -->|sync_skill_references| RF
  SC -->|uv run| T[Herramientas\nElevenLabs · HyperFrames · ffmpeg\nWhisperX · RapidOCR · youtubeuploader]
  A -->|escribe| V[videos/AAAA-MM-DD-slug/\nscript.md · animations/ · publishing.md · REVIEW.md]
  T --> V
  V -->|youtubeuploader| Y[(YouTube)]
  W[site/] -->|GitHub Actions + wrangler| CF[(haividio.dev)]
```

**Ideas clave.**
- Una sola copia de las skills sirve a todos los agentes mediante dos enlaces simbólicos.
- El hilo conductor de los datos es el `.words.json`: tiempos reales por palabra ([[Sincronía voz-animación]]).
- La persona aprueba el plan antes de renderizar y la publicación; el agente deja un `REVIEW.md` con lo que no ha podido oír ni ver.

## Fuentes
- `README.md` («Estructura»), `AGENTS.md`, `docs/other-agents.md`
