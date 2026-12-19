---
type: pendiente
status: vigente
tags: [backlog]
summary: Pendientes abiertos de memory/backlog.md y del changelog, agrupados y priorizados.
updated: 2026-12-19
---

# Backlog

Volver a [[Mapa del proyecto]] · Pruebas: [[Pruebas pendientes]] · Decisiones: [[Decisiones pendientes]] · Plan: [[Hoja de ruta]]

La fuente sigue siendo `memory/backlog.md` y «Sin publicar → Pendiente» de `CHANGELOG.md`; aquí va ordenado por tema y con prioridad (🔴 bloquea · 🟠 importante · 🟡 mejora).

## Plugin: siguiente tirada (cola del 2026-11-11)
- 🟠 **Shorts verticales:** composición vertical en HyperFrames; para vídeo hablado, recorte con MediaPipe.
- 🟠 **Voz local para borradores** (Kokoro-82M, VoxCPM2 o Qwen3-TTS) para cuadrar tiempos sin gastar créditos; revisar licencia de las voces. Ver [[Voz alternativa a ElevenLabs]].
- 🟡 **Shorts con Pillow + ffmpeg** (idea del 2026-12-08): fotogramas dibujados en Python y unidos con ffmpeg, sin Node ni navegador; compararlo con HyperFrames en un short de plantilla fija, junto con MoviePy.
- 🟡 **Herramientas de awesome-video-production** (revisada el 2026-12-08): probar rembg, Videowright y Excalidraw Claymate con material real. Manim ya se probó en un short vertical: gana a HyperFrames en curvas y gráficas y renderiza rápido, pero pide la fuente en TTF y se monta como `<video>` aparte.
- 🟡 Versión en inglés de un vídeo.
- 🟡 Retención de YouTube por escena (exige reautorizar OAuth con `yt-analytics.readonly`).
- 🟡 Render por escena con manifiesto; música libre; transcripción local con whisper.cpp.
- 🟡 Nube de embeddings reales (sentence-transformers + dataset de Hugging Face, UMAP/PCA) en vez de puntos inventados.
- Licencias por aclarar: Silero VAD, Parakeet v3, ACE-Step, Piper.

## Verificación
- 🟠 Cortes limpios dentro de una palabra: alinear con la toma original por MFCC y DTW.
- 🟡 Desfase rótulo-voz con OCR denso.
- 🟡 Revisor de clips en movimiento con Qwen3-VL-4B (local, Apache-2.0) si el OCR se queda corto.
- 🟡 Detector de pronunciación por fonemas (wav2vec2-xlsr-53-espeak contra espeak-ng); similitud de timbre (WeSpeaker) y DNSMOS para ordenar qué escuchar; 2-3 variantes de la frase difícil.
- 🟡 Limpiar la muestra de clonación con Resemble Enhance o DeepFilterNet.
- 🟡 Alias en un diccionario de pronunciación de ElevenLabs (sin probar).

## Agentes y plataformas
- 🔴 Producir un vídeo entero con un agente que no sea Claude Code y anotar qué falla.
- 🟠 Probar Codex y Cursor con las skills; Windows real ([[Windows]]).
- 🟡 Validar las skills con `skills-ref` (Agent Skills).
- 🟡 Documentar el MCP alojado de ElevenLabs (el `elevenlabs-mcp` local está archivado desde el 2026-08-20).

## Repositorio y entorno
- 🟡 El perfil de comunidad de GitHub marca las plantillas de issue como ausentes aunque existen (son formularios `.yml`).
- 🟡 Client_id propio de Google Cloud para rclone (el compartido se retira en 2026).
- 🟡 Elegir entre whisper-cpp y Parakeet y desinstalar el otro (espacio en disco).
- 🟡 Nombres de capa en español en `design/scene3.pen` y la pista de música local que espera `build_root.py`.
- 🟡 Probar títulos y miniaturas con «Test & Compare» de YouTube Studio.

## Vídeo de RAG
- 🟠 Fuente primaria de la escena 1; sin ella, no repetir esa afirmación tal cual ([[Fuente primaria para cada afirmación]]).
- 🟡 Ritmo: escenas largas (agentic 52 s, longcontext 42 s); «6 o más llamadas» (8b) sin fuente; más pantallas para principiantes.

## Ideas
- Librería de componentes reutilizables (barra de pasos, tarjeta de fragmento, panel de dispersión, caja LLM).
- Añadir la clonación de voz a la skill [[faceless-video]].

## Fuentes
- `memory/backlog.md`, `CHANGELOG.md` («Sin publicar»)
