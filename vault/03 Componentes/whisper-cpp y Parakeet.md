---
type: componente
status: en espera
etapa: verificación
licencia: MIT (whisper.cpp) · por aclarar (Parakeet v3)
tags: [stt, local]
summary: Los dos transcriptores locales que usa HyperFrames; hay que quedarse con uno y desinstalar el otro.
updated: 2026-12-05
---

# whisper-cpp y Parakeet

Volver a [[Componentes]] · Decisión pendiente: [[Decisiones pendientes]]

- **whisper-cpp** (`brew install whisper-cpp`): `hyperframes transcribe` en español con `-l es -m large-v3` (los modelos `.en` son solo inglés). Primero del top 5 de la investigación para transcribir tomas en local.
- **Parakeet** (`hyperframes models install parakeet`): más rápido; mejor español según la investigación, pero licencia en conflicto (CC-BY-4.0 frente a CC-BY-NC) y sin camino verificado en Windows.

Pendiente desde el 2026-10-31: elegir uno y desinstalar el otro por espacio en disco.

## Fuentes
- `memory/learnings.md` (2026-10-31 [transcripción]), `memory/backlog.md`, informe `research/group-a.md`
