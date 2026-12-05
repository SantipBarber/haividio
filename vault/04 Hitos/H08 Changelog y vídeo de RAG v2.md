---
type: hito
status: hecho
fecha: 2026-11-14
pr: "#33–#39"
tags: [changelog, vídeo, voz, memoria]
summary: Changelog bilingüe, tts.py, vídeo de RAG v2 (6:17) con portada y ducking, y separación entre criterios generales y gustos personales.
updated: 2026-12-05
---

# H08 Changelog y vídeo de RAG v2

Volver a [[Hitos]] · Anterior: [[H07 Plugin 0.3.0]] · Siguiente: [[H09 Skills autónomas]]

## Qué se hizo
- Changelog en español (PR #33, 2026-11-12) e inglés (PR #34) ([[Un PR por tema con su línea de changelog]]).
- [[tts]] con `language_code`, mapa de pronunciación y tiempos por palabra (PR #35). Hallazgo: `speed` no hace nada con `eleven_v4`.
- [[Vídeo de RAG]] v2 (PR #37): voz nueva con pronunciaciones elegidas de oído, `style` 0,3 y ×1,10 con `atempo` (~169 palabras/min frente a 155), [[Portada como primer fotograma]], fundido a negro entre escenas, música con [[duck_music]] y dos frases corregidas por empalme. Arreglo de `duck_music.py`.
- Memoria: `preferences.md` → `conventions.md`, solo criterios generales (PR #38, [[Repositorio público y contenido general]]).
- `.gitignore` para pruebas de voz, tomas sueltas y copias de tiempos por palabra (PR #39, 2026-11-18).

## Cifras
- v2 publicada: 6:17, −14,3 LUFS, pico −1,6 dB (`REVIEW.md`).
- Render con `-q delivery --video-bitrate 8M` ([[Tiempos de render]]).

## Fuentes
- PR #33–#39, `CHANGELOG.md` 0.4.0, `videos/2026-10-31-rag-2026/README.md` y `REVIEW.md`
