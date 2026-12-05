---
type: estado
status: vigente
tags: [estado]
summary: Qué funciona, qué está a medias y qué falta a 2026-12-05, con cifras.
updated: 2026-12-05
---

# Estado del proyecto

Volver a [[Mapa del proyecto]] · Siguiente: [[Brechas]] → [[Hoja de ruta]]

**A 2026-12-05.** Plugin `video-studio` **0.5.2** (2026-12-05, [[H11 Cabeceras cortas y plugin 0.5.2]]), 45 PR. Un vídeo publicado y una demo privada terminada.

## Funciona (probado)
- **Vídeo sin cara de principio a fin** con Claude Code: el [[Vídeo de RAG]] v2 (6:17, −14,3 LUFS) publicado el 2026-11-14.
- **Voz clonada** con `eleven_v4`, tiempos por palabra y mapa de pronunciación ([[tts]]); empalmes ([[splice_voice]]).
- **Sincronía por palabra** que sobrevive a un cambio de voz ([[Sincronía voz-animación]]).
- **Verificación local:** voz contra guion ([[check_voice]]), render ([[check_render]], 218 fotogramas en 2 min), microcortes ([[detect_glitches]]), mezcla ([[duck_music]], 13 → 23 dB).
- **Publicación** con youtubeuploader, ficha validada ([[check_publishing]]), SRT y capítulos ([[make_captions]]), app OAuth en producción.
- **Pencil → HyperFrames** con estados y borrador ([[pencil_to_hyperframes]]).
- **Skills autónomas** que funcionan fuera del repo en Claude Code, pi y OpenCode, y paran si falta un script (9 de 9) ([[H09 Skills autónomas]]).
- **Plugin ligero:** las seis cabeceras suman 2.037 caracteres (unos 520 tokens) y se activan con encargos en español sin nombrarlas (36 de 36 con Sonnet).
- **Web** bilingüe que se publica sola en ~25 s; repositorio con contribución, plantillas y código de conducta.

## A medias
- 9 casillas abiertas en `docs/testing.md` (eran 17), 3 de ellas solo las puede hacer una persona (ver un SRT, ver una transición en movimiento y oír un empalme) ([[Pruebas pendientes]]).
- Workflows 1 y 2 documentados, sin vídeo de ejemplo en el repo.
- Windows documentado, sin probar.

## Falta
- Un vídeo completo con un agente que no sea Claude Code; Codex y Cursor sin probar.
- Shorts verticales, voz local para borradores, versión en inglés, analítica ([[Backlog]]).
- Detectar cortes limpios dentro de una palabra y el desfase rótulo-voz.
- [[build_root]] sigue dentro del vídeo de RAG; no es reutilizable.

## Fuentes
- `CHANGELOG.md`, `docs/testing.md`, `git log`, `gh pr list` (2026-12-05)
