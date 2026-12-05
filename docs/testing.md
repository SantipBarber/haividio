# Cómo probar Haividio

*[English](testing.en.md)*

Todo lo que entra en el plugin se prueba antes de darlo por bueno, y se deja escrito cómo, para que cualquiera (o cualquier agente) pueda repetirlo.

## Método

1. **Con material real.** Un vídeo ya hecho (el de RAG, `videos/2026-10-31-rag-2026/`, sirve de banco de pruebas) o uno nuevo. No con ejemplos de juguete, salvo para casos límite.
2. **Con un control que deba fallar.** Un rótulo inventado, una imagen con proporción mala, un corte metido a propósito. Si el control no falla, la prueba no prueba nada.
3. **Medido y comparado** con lo que ya había: lo hecho a mano, el PNG del diseño, el SRT publicado.
4. **Lo que no ve un script, lo dice el resultado:** qué hay que oír o ver en movimiento, y quién lo hace.
5. **Se anota:** el resultado va en la descripción del PR, lo aprendido en `memory/learnings.md` y lo que falte en `memory/backlog.md`. Al marcar una casilla de abajo, poner la fecha y quién lo probó.

Las rutas son relativas a la raíz del repositorio; `RAG` es `videos/2026-10-31-rag-2026` y `RAGV`, `RAG/animations/rag-video`.

## Plugin 0.3.0 (PR #25 a #29)

### Ducking de la música — `plugins/video-studio/skills/faceless-video/scripts/duck_music.py` (#25)

```bash
cd RAGV && uv run ../../../../plugins/video-studio/skills/faceless-video/scripts/duck_music.py --music assets/music/bed.mp3 \
  --hyperframes index.html --volume 0.25 --out /tmp/bed-ducked.mp3
```

- [x] Lee los clips de voz de la composición, incluidos los partidos con `data-media-start` (11-11, Claude).
- [x] Mide la distancia voz-música antes y después: 13 dB → 23 dB de mediana (11-11, Claude).
- [x] **Oír** y elegir volumen (Santi, 14-11): volumen 0,2 y `--ratio 8` en el vídeo de RAG v2, aprobado de oído. La voz queda ~22 dB por encima en la mediana.
- [x] Renderizar el vídeo de RAG con `bed-ducked.mp3` y oírlo entero (Santi, 14-11): sin quejas de bombeo.
- [x] Arreglado (14-11): si el mp3 con ducking salía una ventana más corto que la voz, fallaba al comparar (`operands could not be broadcast`). Ahora se recortan las tres medidas a la más corta.
- [x] Control: subir el volumen a 0,6; deben salir muchos tramos marcados (05-12, Claude). Con 0,6 marca 97 tramos frente a 44 con 0,2, y la mediana voz-música con ducking baja de 23,0 a 13,4 dB.

### Bloques de HyperFrames y `tokens.css` (#26)

- [x] `tokens.css` tiñe un componente del catálogo (`code-terminal-run`): captura con y sin tokens (11-11, Claude).
- [ ] Montar en una escena real una transición de las recomendadas (`whip-pan-cut`, `directional-wipe`, `fade-through`) y **verla en movimiento**.
- [ ] Probar `code-typing` y `code-diff` (bloques: hay que recolorearlos a mano) y `cursor-zoom-follow` con el JSON de marcas del workflow 5.
- [x] `hyperframes check` sin avisos con texto de 32 px y 40 px (el nuevo mínimo de la identidad) (05-12, Claude, HyperFrames 0.10.15). Control: un rótulo de 20 px da `text_below_floor`, y uno que se sale del encuadre, `text_box_overflow` (error) y `canvas_overflow`.

### Subtítulos, capítulos y miniatura (#27)

```bash
cd RAGV && python3 ../../../../plugins/video-studio/skills/publish-youtube/scripts/make_captions.py srt --hyperframes index.html \
  --words-dir ../../audio/voice -o /tmp/rag.srt
python3 plugins/video-studio/skills/publish-youtube/scripts/make_captions.py chapters --timeline RAGV/timeline.json chapters.json
python3 plugins/video-studio/skills/publish-youtube/scripts/check_publishing.py thumb RAG/miniatura.png --preview /tmp/miniatura-movil.png
```

- [x] El SRT tiene el mismo texto que el hecho a mano; ninguna línea pasa de 42 caracteres; sin colas de una palabra (11-11, Claude).
- [x] Los capítulos salen idénticos a los publicados (11-11, Claude).
- [x] `--pron` devuelve «oce erre» a «OCR» y «Odú» a «Odoo» (11-11, Claude, con un ejemplo preparado).
- [x] `thumb` acepta la miniatura publicada y rechaza una imagen de 600×400 (11-11, Claude).
- [ ] **Ver** el SRT nuevo sobre el vídeo (en YouTube como no listado o en un reproductor) y comprobar que ningún subtítulo se adelanta ni se queda colgado.
- [x] Subir una miniatura de 3840×2160 por la API (el límite nuevo de 50 MB) en un vídeo de prueba (05-12, Claude). Un PNG de 18 MB con youtubeuploader en un vídeo privado de 5 s: YouTube guarda además la versión `uhd` de 3840×2160. Vídeo borrado después con `videos.delete`. Ojo: el `-cache` que se usó era de otro canal; ver el backlog («Comprobar el canal antes de subir»).

### Revisión visual del render — `plugins/video-studio/skills/faceless-video/scripts/check_render.py` (#28)

```bash
uv run plugins/video-studio/skills/faceless-video/scripts/check_render.py \
  RAG/out/rag-video-v4.mp4 --out /tmp/review --timeline RAGV/timeline.json --expect rotulos.txt
```

- [x] Encuentra todos los rótulos esperados y no el inventado (control); marca el rótulo gris tachado de 5:50 (11-11, Claude).
- [x] Sin `--timeline`, el detector adaptativo encuentra todos los cortes entre escenas de los dos primeros minutos (11-11, Claude).
- [x] Comparar los planos detectados en el vídeo entero con `timeline.json` (05-12, Claude, vídeo de RAG v2, 6:17). Sin `--timeline` encuentra el inicio de 13 de las 18 escenas (a 0,13 s o menos); pierde 5 que entran con fundido a negro y ve 3 cambios dentro de una escena. Si hay `timeline.json`, pásalo con `--timeline`.
- [x] Un rótulo en dos líneas con otra columna al lado («Busca lo más / cercano») cuenta como encontrado; el inventado sigue sin salir (11-11, Claude, con el borrador del storyboard de Pencil).
- [x] Control de texto cortado: renderizar una escena con un rótulo que se salga del encuadre; debe marcarlo (05-12, Claude). Lo marca como «texto pegado al borde» y el script sale con 1.
- [x] Control de letra pequeña: un rótulo de 20 px; debe marcarlo y uno de 32 px no (05-12, Claude). Marca el de 20 px (lo estima en 26 px) y no los de 32 y 40 px.
- [x] Probarlo en una demo de pantalla (workflow 5), donde el texto no es nuestro (05-12, Claude, demo de 8 min): 4.573 avisos de letra pequeña (la interfaz grabada) y 37 tramos quietos. Así no sirve en demos; mejora en el backlog.
- [ ] Probarlo en un vídeo hablado (workflow 1).
- [ ] Probarlo en Windows (RapidOCR y PySceneDetect dicen funcionar; sin comprobar).

### Pencil → HyperFrames — `plugins/video-studio/skills/pencil-to-hyperframes/scripts/pencil_to_hyperframes.py` (#29)

- [x] Un fotograma (KF 03 del vídeo de RAG): `hyperframes check` sin errores y la captura difiere del PNG de Pencil en 1 nivel de gris de 255 de media (11-11, Claude).
- [x] La skill `pencil-to-hyperframes` se activa con una petición en español (11-11, Claude).
- [x] **Storyboard real** (11-11, Claude): «KF 3b · Trocear», «KF 3b · Vectorizar» y «KF 03 · Buscar» de `scene3.pen`, exportados juntos con `uri` explícito. `states.json` recoge el paso activo (01 → 02 → 03) y el pie; animados desde ahí, las capturas en 1, 4 y 7 s coinciden con cada PNG en la barra de pasos (pastillas unos píxeles más estrechas). La prueba sacó tres fallos, ya arreglados en #29: el lienzo sin nombre que envuelve varios fotogramas, las imágenes relativas al `.pen` y que faltaba el HTML de las capas que entran.
- [x] Escena entera desde el storyboard con `--draft --at 0,6,12` (11-11, Claude): `check` sin errores ni avisos de lectura, render de 18 s y `check_render.py` encuentra los 9 rótulos de los tres estados. Sacó y arregló dos fallos más: `style` con comillas simples y la transición a transparente que pasaba por verde.
- [x] **Visto en movimiento** el borrador (`storyboard-draft.mp4`, sin audio: la voz y la música se montan después en la composición): vale como punto de partida (11-11, Santi).
- [ ] Un diseño con imagen dentro de un `<img>`, un SVG y un componente reutilizable (instancias). Hace falta un `.pen` propio abierto en Pencil: el 05-12, `execute` con la ruta de un `.pen` que no existía escribió en el documento activo de la app (otro proyecto) en vez de crearlo; se deshizo.
- [ ] Una fuente que no sea Geist.

### Activación de `faceless-video` y parada si falta un script

Claude Code (Sonnet), carpeta vacía, encargo en español sin nombrar la skill, `claude -p --plugin-dir` con y sin las carpetas `scripts/` (24-11, Claude).

- [x] Sin scripts: carga la skill y para 11 de 11 (ducking, revisión y las dos cosas). Control con la descripción anterior: 0 de 4, no la carga y usa copias de otras carpetas del equipo.
- [x] Guía de `references/` leída sola, sin scripts ni plugin: para 3 de 3. Control sin la frase: 0 de 3, lo hace a mano con ffmpeg.
- [x] Con scripts: 3 de 3 generan la música y la revisión. El contenido no se ha oído ni visto.
- [x] No quita activaciones a `talking-video` (6 de 6), `choose-video-tool` (3 de 3), `publish-youtube` (10 de 10) ni `visual-identity` (2 de 2). Una primera versión, con «revisa el vídeo ya montado» como ejemplo, se llevaba la revisión previa a YouTube (3 de 3).
- [x] Esta activación con otros agentes y modelos (05-12, Claude). pi 1.5.2 con GLM-5.3 Flash, carpeta vacía con espacios y «ñ»: sin scripts para 2 de 2 (ducking y revisión del render) sin dejar ficheros; con scripts usa `duck_music.py` (1 de 1). Encuentra las seis skills del repositorio. OpenCode 2.2.5 no arrancó en este equipo (modelo no disponible, sin clave); en el #41 había parado 3 de 3.

### Cabeceras cortas de las seis skills

Las descripciones bajan de 3.290 a 2.037 caracteres (lo que el agente carga siempre). Claude Code (Sonnet), carpeta vacía, plugin con `--plugin-dir` y el instalado desactivado, 18 encargos en español sin nombrar la skill: dos por skill (tres en `publish-youtube` y cinco en `faceless-video`, con los pasos sueltos y la revisión antes de YouTube) y dos ajenos al vídeo (05-12, Claude).

- [x] Cabeceras nuevas: 36 de 36 cargan la skill esperada (dos tandas) y los dos encargos ajenos no cargan ninguna. Control con las cabeceras anteriores: 18 de 18.
- [ ] Las mismas pruebas con pi y OpenCode.

### Scripts de voz y cortes dentro de las skills

Audio sintético, carpeta con espacios y «ñ», macOS (25-11, Claude).

- [x] `tts.py` (Python 3.9): sin clave, con `--speed 1.5` o con una «phrase» que no está, para antes de llamar a la API. No se ha generado voz, para no gastar créditos.
- [x] `check_voice.py`: 0 diferencias con el texto bueno; control con una palabra de más en el guion, la encuentra.
- [x] `splice_voice.py` (Python 3.9): cambia la frase y deja copia; control con una frase que no está, para.
- [x] `detect_glitches.py`: nada en el audio sano; control con hueco de 60 ms, clic y congelación, los encuentra. Misma salida que antes de moverlo.
- [x] Claude Code (Sonnet), pi y OpenCode (GLM), tres encargos: con scripts, 9 de 9. Sin scripts, paran 8 de 9; pi no cargó la skill para empalmar. Con esos pasos en la descripción, para 3 de 3 (Claude y OpenCode, 1 de 1).
- [x] La descripción nueva no quita encargos: `talking-video` 4 de 4, `publish-youtube` 2 de 2, `choose-video-tool` 2 de 2 (Sonnet).
- [ ] **Oír** un empalme hecho desde la skill.
- [ ] Instalar de cero WhisperX en otro equipo y en Windows.

## Voz — `plugins/video-studio/skills/faceless-video/scripts/tts.py`

```bash
python3 plugins/video-studio/skills/faceless-video/scripts/tts.py say RAG/audio/probes-v2/pron-video-A-video "…en el próximo vídeo…" --voice-env ELEVENLABS_VOICE_ID_SANTI
```

- [x] Genera mp3 y `words.json` con la voz clonada y `eleven_v4`; 10 pruebas de pronunciación y 6 de ritmo del vídeo de RAG, 0,4 créditos por carácter (14-11, Claude).
- [x] El mapa cambia «IA» suelta y no «IAs»; las «phrases» solo en su escena (14-11, Claude).
- [x] Control: una «phrase» que no aparece en el texto para antes de gastar créditos; `--speed 1.5` se rechaza (14-11, Claude).
- [x] `--speed` no cambia la duración con `eleven_v4` (14-11, Claude): medido, documentado en `docs/cloned-voice.md`.
- [x] **Oír** las pruebas y elegir grafía de «vídeo», «Claude», «RAG» y «Spoiler», tempo (×1,00, ×1,06, ×1,10 con `atempo`) y `style` (0 o 0,3) (Santi, 14-11): elegidos de oído para el vídeo de RAG v2, `style` 0,3 y ×1,10; las grafías elegidas no van al repositorio.

## Antes de fusionar cualquier PR

- `claude plugin validate .` pasa.
- Si toca una skill: comprobar que se activa (método en `memory/learnings.md`, 08-11).
- Si añade un script: probado contra material real y con un control que deba fallar.
- Guías en es y `.en.md`.
- Lo que no se ha oído ni visto en movimiento, dicho en el PR.

## Pendiente de antes

- Codex y Cursor con las skills (`docs/other-agents.md`).
- Windows de verdad (`docs/windows.md` tiene su lista).
- Un vídeo entero con un agente que no sea Claude Code.
