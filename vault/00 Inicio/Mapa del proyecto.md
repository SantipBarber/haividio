---
type: índice
status: vigente
tags: [inicio]
summary: Punto de entrada del vault de Haividio - producir vídeos con agentes de IA.
updated: 2026-12-05
---

# Haividio

> **Guion, voz, animación y publicación, dirigidos por tu agente de IA.** Abres la terminal en el repo y el agente ya sabe qué herramienta usar, cómo se trabaja y qué falló la última vez.

**Empieza aquí:** [[Estado del proyecto]] → [[Brechas]] → [[Hoja de ruta]] · Tabla de todo: `Proyecto.base` · [[Cronología]] · [[Glosario]]

## 1 · Producto
[[Visión y propuesta de valor]] · [[Usuarios y casos de uso]] · [[Alcance e idiomas]] · [[Privacidad y contenido público]] · [[Competencia y alternativas]] · [[Vídeo de RAG]]

## 2 · Arquitectura
[[Arquitectura general]] — cómo encaja todo
- [[Plugin video-studio]] · [[Skills autónomas]] · [[Pipeline de un vídeo sin cara]] · [[Sincronía voz-animación]] · [[Web haividio.dev]] · [[Mapa del código]]

## 3 · Componentes
[[Componentes]]: [[HyperFrames]] · [[Remotion]] · [[ElevenLabs]] · [[video-use]] · [[WhisperX]] · [[youtubeuploader]] · [[Pencil]] · [[FFmpeg]] · [[RapidOCR]] · [[PySceneDetect]] · [[Qwen3-TTS]] · [[whisper-cpp y Parakeet]] · [[Playwright]] · [[GSAP]] · [[rclone]] · [[Cloudflare Workers]] · [[uv y PEP 723]] · [[Licencias y dependencias]]

## 4 · Hitos
[[Hitos]]: H01 → H11 hechos (2026-10-31 a 2026-12-05) · último: **[[H11 Cabeceras cortas y plugin 0.5.2]]** (plugin 0.5.2)

## 5 · Funcionalidades
[[Funcionalidades]]
- **Workflows:** [[Workflow 1 Vídeo hablado]] · [[Workflow 2 Animaciones]] · [[Workflow 3 Vídeo sin cara]] · [[Workflow 4 Publicar en YouTube]] · [[Workflow 5 Demo de producto]] · [[Workflow 6 Pencil a HyperFrames]]
- **Skills:** [[choose-video-tool]] · [[talking-video]] · [[faceless-video]] · [[visual-identity]] · [[publish-youtube]] · [[pencil-to-hyperframes]]
- **Scripts:** [[tts]] · [[check_voice]] · [[splice_voice]] · [[detect_glitches]] · [[duck_music]] · [[check_render]] · [[make_captions]] · [[check_publishing]] · [[pencil_to_hyperframes]] · [[build_root]] · [[sync_skill_references]]

## 6 · Decisiones
[[Decisiones]] (26 tomadas) · [[Decisiones pendientes]] (4 abiertas)

## 7 · Calidad
[[Calidad]]: [[Verificación automática]] · [[Plan de pruebas]] · [[Legibilidad]] · [[Sonoridad y mezcla]] · [[Tiempos de render]] · [[Problemas conocidos]]

## 8 · Pendientes
[[Backlog]] · [[Pruebas pendientes]] · [[Decisiones pendientes]]

## 9 · Investigación
[[Investigación]]: [[Editores de vídeo con MCP]] · [[Investigación de verificación]] · [[Investigación de features del plugin]] · [[Valoración de la CLI de Haividio]] · [[Voz alternativa a ElevenLabs]]

## 10 · Forma de trabajo
[[Flujo de desarrollo]] · [[Memoria del proyecto]] · [[Otros agentes]] · [[Delegación en pi]] · [[Entorno y comandos]] · [[Windows]] · [[Lecciones técnicas]] · [[Estado de la documentación]]

## 11 · Hacia el producto
[[Brechas]] · [[Distribución]] · [[Hoja de ruta]]

---
**Cómo mantener este vault:** cada nota lleva `type`, `status`, `summary` y `updated`. La fuente de verdad sigue en `docs/`, `memory/`, `CHANGELOG.md` y los PR; aquí va el resumen, el porqué y las relaciones. El repositorio es público: nada personal ni de proyectos privados. Al cerrar un PR, actualiza su nota, [[Estado del proyecto]] y [[Cronología]]; valida con `validar_vault.py`.
