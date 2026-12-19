# Changelog

[English](CHANGELOG.en.md)

Qué se añade a Haividio y qué queda pendiente. Lo más reciente, arriba. Las versiones son las del plugin `video-studio` (`plugins/video-studio/.claude-plugin/plugin.json`); entre una versión y otra, los cambios van en «Sin publicar».

Cada PR fusionado añade aquí una línea. El detalle de cada prueba está en [docs/testing.md](docs/testing.md) y las ideas sin empezar, en [memory/backlog.md](memory/backlog.md).

## Sin publicar

### Cambiado

- Cabeceras de las seis skills más cortas: de 3.290 a 2.037 caracteres en el contexto de cada sesión, con la misma activación (36 de 36 con Sonnet). Plugin 0.5.2.

### Pendiente

- [ ] Ideas nuevas en `memory/backlog.md`: voz alternativa a ElevenLabs (Qwen3-TTS local frente a Qwen-Audio-3.1-TTS-Flash), shorts con Pillow + ffmpeg, y herramientas de awesome-video-production (Manim ya probado en un short vertical).

Pruebas de la 0.3.0 que faltan (casillas en `docs/testing.md`):

- [ ] Ver el SRT generado por `make_captions.py` sobre el vídeo.
- [ ] Ver en movimiento una transición del catálogo de HyperFrames montada en una escena (el vídeo de RAG v2 usa un fundido propio).
- [ ] Oír un empalme hecho desde la skill.
- [ ] `pencil_to_hyperframes.py`: un diseño con `<img>`, SVG, instancias y una fuente que no sea Geist (hace falta un `.pen` propio abierto en Pencil).
- [ ] `check_render.py` en un vídeo hablado; en demos de pantalla, que el aviso de letra pequeña sirva.
- [ ] OpenCode (no arrancó en este equipo el 05-12), Windows, Codex y Cursor.

Siguiente tirada posible: shorts verticales, voz local para borradores (Kokoro-82M), versión en inglés de un vídeo, retención de YouTube por escena, render por escena, música libre y transcripción local con whisper.cpp.

## 0.5.1 — 2026-12-05

### Añadido

- `vault/`: segundo cerebro del proyecto en Obsidian (producto, arquitectura, componentes, hitos, funcionalidades, decisiones, calidad, pendientes, investigación, forma de trabajo, brechas y hoja de ruta), con la configuración de la bóveda en `.obsidian/` para abrir el repo entero.

### Cambiado

- Todos los scripts de las skills se ejecutan con `uv run` en guías y skills, y piden Python 3.10 o posterior (uv lo trae si falta). README y guía de Windows instalan uv.
- La identidad visual pasa de propuesta a vigente: moderno oscuro con Geist. Se quitan las direcciones A, B y C.
- El README lista las seis skills (faltaba `pencil-to-hyperframes`) y `docs/other-agents.md` dice seis, no cinco.
- La guía de Pencil avisa de que `execute` con la ruta de un `.pen` que no existe escribe en el documento activo.

### Probado

- `duck_music.py`: control a volumen 0,6 (97 tramos marcados frente a 44).
- `hyperframes check` sin avisos con texto de 32 y 40 px; el de 20 px y el que se sale del encuadre, marcados.
- `check_render.py`: controles de texto cortado y de letra pequeña; planos del vídeo de RAG v2 entero frente a `timeline.json` (13 de 18 sin `--timeline`); una demo de pantalla, donde el aviso de letra pequeña no sirve.
- Miniatura de 3840×2160 y 18 MB por la API en un vídeo privado de prueba, borrado después.
- Activación de `faceless-video` con pi (GLM-5.3 Flash): para sin scripts y los usa con ellos.

## 0.5.0 — 2026-11-25

### Cambiado

- `tts`, `check_voice` y `splice_voice` pasan a la skill `faceless-video`, con la guía de voz clonada, y `detect_glitches`, a `talking-video`. Con dependencias PEP 723.

## 0.4.0 — 2026-11-24

### Añadido

- Este changelog, en español e inglés (#33, #34).
- `scripts/tts.py`: voz con ElevenLabs, `language_code`, mapa de pronunciación y tiempos por palabra. `speed` no hace nada con `eleven_v4`: el tempo se cambia con `atempo` (#35).
- Vídeo de RAG v2: voz nueva con pronunciaciones elegidas de oído, `style` 0,3 y ×1,10, portada al inicio, fundido a negro entre escenas, música con ducking y dos frases corregidas por empalme. (#37).
- Guías: empalmar desde el silencio antes de la frase, un permiso de YouTube por canal, subir subtítulos y cambiar la visibilidad con la API, y `--video-bitrate` al renderizar con `delivery` (#37).

### Arreglado

- `duck_music.py` fallaba si la música con ducking salía una ventana más corta que la voz al codificar en mp3 (#37).
- `.gitignore`: las pruebas de pronunciación, las tomas sueltas para empalmes y las copias de tiempos por palabra se quedan en local.

### Cambiado

- Skills: cada una lleva sus scripts (con dependencias PEP 723) y las guías que cita, para funcionar fuera del repositorio. `scripts/sync_skill_references.py` mantiene las copias.
- `faceless-video`: se activa también para bajar la música bajo la voz o revisar un render ya montado, y su guía pide parar si falta un script.
- `memory/preferences.md` pasa a `memory/conventions.md`, solo con criterios generales; los gustos personales se guardan fuera del repositorio (#38).

## 0.3.0 — 2026-11-11

### Añadido

- `scripts/duck_music.py`: baja la música cuando habla la voz (`sidechaincompress`) y mide la diferencia entre voz y música por ventanas (#25).
- Catálogo de bloques de HyperFrames en las skills (transiciones, terminal, código) y `docs/style/tokens.css` con los colores del canal (#26).
- `scripts/make_captions.py`: subtítulos SRT y capítulos de YouTube desde los tiempos por palabra; `check_publishing.py thumb` comprueba la miniatura a tamaño de móvil (#27).
- `scripts/check_render.py`: revisa el render fotograma a fotograma por escena con PySceneDetect, RapidOCR y `freezedetect` (rótulos esperados, texto cortado o pequeño, tramos quietos) (#28, #31).
- Plan de pruebas en `docs/testing.md`: todo lo que entra en el plugin se prueba con material real y un control que deba fallar (#30).
- Pencil → HyperFrames: `scripts/pencil_to_hyperframes.py`, la skill `pencil-to-hyperframes` y el workflow 06, con modo storyboard y borrador de escena (`--draft --at`) (#29, #32).
- Miniatura puesta en el vídeo de RAG tras verificar el canal (#19).
- Página de privacidad de haividio.dev (es/en) y `sitemap.xml`, y guía de lo que pide Google para publicar la app OAuth de YouTube (#20, #21).

### Cambiado

- Texto mínimo unificado en 32, 40 y 28 px según el formato (#26).
- El botón de la estrella de la web lleva a la página del repositorio (#22).

## 0.2.2 — 2026-11-10

### Añadido

- Primer vídeo publicado: «¿RAG ha muerto?», con escenas pulidas, voz con `eleven_v4`, subtítulos y miniatura (#18).

## 0.2.1 — 2026-11-10

### Añadido

- Publicar en YouTube: revisar qué se ve en pantalla, validar la ficha y comprobar la visibilidad tras la subida (#17).

## 0.2.0 — 2026-11-09

### Cambiado

- Skills con nombre en inglés y activación en español y en inglés (#14).
- Carpetas, ficheros y código con nombres en inglés (#15).

### Añadido

- Guías en inglés (`.en.md`) junto a las españolas (#16).
- README y página en inglés (#12).
- Guía para contribuir, código de conducta y plantillas de issue y PR (#11).

## 0.1.0 — 2026-10-31 a 2026-11-08

### Añadido

- Base de conocimiento: herramientas, workflows, plantilla de vídeo, memoria del proyecto y plugin `video-studio`.
- Identidad visual del canal y prueba de escena en HyperFrames.
- Adaptación a Windows (`docs/windows.md`).
- Guía de demos de producto con voz clonada.
- Nombre Haividio, instrucciones comunes en `AGENTS.md` e instalación en Codex, OpenCode, pi y Cursor.
- haividio.dev, que se publica sola al fusionar en `main` (#9).
- `scripts/check_voice.py`: compara la voz con el guion con WhisperX y avisa de siglas deletreadas (#10).
- Publicar con youtubeuploader en vez del MCP de YouTube (#8).
