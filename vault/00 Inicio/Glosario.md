---
type: referencia
status: vigente
tags: [glosario]
summary: Términos del proyecto y de la producción de vídeo, con enlace a su nota.
updated: 2026-12-05
---

# Glosario

Volver a [[Mapa del proyecto]]

- **Agent Skills** — formato abierto de skills (`SKILL.md` + recursos) que leen Claude Code, Codex, OpenCode, pi y Cursor ([[Plugin video-studio]]).
- **atempo** — filtro de ffmpeg que cambia el tempo sin cambiar el tono; sustituye a `speed` con `eleven_v4`.
- **Bloque / componente (HyperFrames)** — piezas del catálogo; los componentes leen los tokens del tema y los bloques no ([[HyperFrames]]).
- **build_root** — script que monta la composición raíz y sincroniza por palabra ([[build_root]]).
- **CDP** — Chrome DevTools Protocol; se usa para capturar la pantalla en las demos ([[Playwright]]).
- **Composición raíz / subcomposición** — `index.html` con fondo, pistas y audio, y una composición por escena en `compositions/`.
- **Control que falla** — prueba hecha para que salte; si no salta, la prueba no prueba nada ([[Probarlo todo con un control que falle]]).
- **dead_stretch / line_unread / first_frame_empty** — avisos de `hyperframes check`: más de 3 s sin cambios, texto que se va antes de leerse y fotograma 0 vacío.
- **Ducking** — bajar la música mientras hay voz ([[duck_music]]).
- **Empalme** — sustituir un trozo de locución por una toma aprobada ([[splice_voice]]).
- **IVC / PVC** — clonación de voz instantánea / profesional de ElevenLabs ([[Clonación instantánea de la voz]]).
- **LUFS** — sonoridad percibida; el objetivo es −14 ([[Sonoridad y mezcla]]).
- **Oculto / privado** — visibilidad de YouTube: con enlace / solo la cuenta ([[Subir como privado u oculto]]).
- **PEP 723** — dependencias declaradas en la cabecera de un script de Python ([[uv y PEP 723]]).
- **Placa** — vídeo base a 1080p30 preparado con ffmpeg sobre el que compone HyperFrames.
- **references/** — copias de las guías dentro de cada skill ([[Skills autónomas]]).
- **REVIEW.md** — lista de lo que tiene que oír o ver una persona en cada entrega.
- **RTF** — factor de tiempo real de un TTS (menos de 1 = más rápido que el audio).
- **Storyboard / estados** — varios fotogramas de Pencil leídos como estados de una misma animación ([[Workflow 6 Pencil a HyperFrames]]).
- **Tirada** — grupo de features que entran juntas en una versión (p. ej. la 0.3.0).
- **tokens.css** — variables de la identidad que tiñen el catálogo de HyperFrames ([[Identidad moderno oscuro con Geist]]).
- **.words.json** — tiempos reales de cada palabra; el hilo de todo el pipeline ([[Sincronía voz-animación]]).
