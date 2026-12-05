---
type: investigación
status: hecho
fecha: 2026-11-11
tags: [plugin, features, roadmap]
summary: 14 casos de uso investigados en dos grupos, con un top 5 por grupo; la primera tirada se convirtió en el plugin 0.3.0.
updated: 2026-12-05
---

# Investigación de features del plugin

Volver a [[Investigación]] · Hito: [[H07 Plugin 0.3.0]] · Lo que queda: [[Backlog]]

**Cómo.** Tres modelos por separado (Fable, Haiku y Sonnet) sobre 14 casos de uso en dos grupos. Los informes están en local (`videos/2026-10-31-rag-2026/out/pruebas-0.3.0/research/`, fuera de git).

**Casos de uso.** UC1 revisión visual · UC2 ducking y cortes · UC3 SRT, capítulos y miniatura · UC4 shorts verticales · UC5 voz local para borradores · UC6 música y efectos libres · UC7 transcripción local · UC8 tutoriales de terminal · UC9 datos reales y gráficas · UC10 componentes, transiciones y Pencil · UC11 versión en inglés · UC12 render por escena · UC13 analítica de retención · UC14 revisor de ritmo.

**Top 5 del grupo A:** whisper.cpp (MIT), RapidOCR (Apache-2.0), PySceneDetect (BSD-3), Kokoro-82M (Apache-2.0, revisar voces), pysubs2 (MIT).
**Top 5 del grupo B:** métricas de ritmo deterministas (`freezedetect`), bloques de terminal y código que ya trae HyperFrames, versión en inglés, retención cruzada con `timeline.json`, gráficas con UMAP/PCA.

**Qué se hizo (0.3.0, 2026-11-11):** UC1 → [[check_render]]; UC2 → [[duck_music]]; UC3 → [[make_captions]] y `check_publishing thumb`; UC8/UC10 → catálogo de bloques y [[pencil_to_hyperframes]].

**Licencias en conflicto:** Silero VAD (CC BY-NC frente a MIT), Parakeet v3 (CC-BY-4.0 frente a CC-BY-NC), ACE-Step (MIT frente a Apache-2.0), Piper (motor GPL).

**Descartados por licencia para traducir:** NLLB (no comercial) y Hunyuan-MT (excluye UE y Reino Unido).

## Fuentes
- Informes locales `research/group-a.md`, `group-b.md`, `use-cases.md`; `memory/backlog.md` («Features del plugin»); PR #25–#29
