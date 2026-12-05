---
type: calidad
status: vigente
tags: [verificación, voz, render]
summary: Qué comprueba cada script (voz, cortes, render, mezcla, publicación) y qué no puede comprobar.
updated: 2026-12-05
---

# Verificación automática

Volver a [[Calidad]] · Decisión: [[Libre y gratis primero en la verificación]] · Investigación: [[Investigación de verificación]]

| Qué | Script | Detecta | No detecta |
|---|---|---|---|
| Voz contra guion | [[check_voice]] ([[WhisperX]]) | Palabras quitadas, cambiadas o de más; siglas deletreadas (> 0,12 s por letra) | Un corte limpio de 150 ms dentro de una palabra; matices como «media internet» por «medio internet» (2026-11-14) |
| Cortes y fallos de audio | [[detect_glitches]] | Huecos, clics y congelaciones (control con hueco de 60 ms, 2026-11-25) | Cortes limpios dentro de una palabra |
| Render | [[check_render]] ([[RapidOCR]], [[PySceneDetect]], `freezedetect`) | Rótulos esperados que faltan, texto pegado al borde, letra < ~28 px, tramos quietos ≥ 4 s | Legibilidad en el móvil (el OCR lee mejor que una persona), movimiento, desfase rótulo-voz |
| Mezcla | [[duck_music]] | dB entre voz y música por ventanas de 0,5 s | Si suena bien o bombea |
| Ficha de YouTube | [[check_publishing]] | Reglas de título, descripción, etiquetas y capítulos; visibilidad real tras subir; miniatura a tamaño móvil | — |
| Composición | `hyperframes check` | `dead_stretch` (> 3 s sin cambios), `line_unread`, texto < 28 px, `first_frame_empty` | — |

**Regla:** ninguna medida decide si algo suena o se ve bien; sirven para saber qué escuchar o mirar primero.

## Cifras de calibración
- WhisperX `large-v3-turbo` en CPU int8: final de 8 min con música, 3 min de proceso y 3 avisos reales (2026-11-07).
- Comparar duraciones de palabras con el alineador da hasta 0,3 s de ruido (2026-11-07).
- Vídeo de RAG, 6:42: `check_render` revisa 218 fotogramas en 2 min (PR #28, 2026-11-11).
- Caja del OCR = 1 a 1,2 veces la altura de letra en Geist; ~0,5 s por fotograma en el M4 (2026-11-11).
- PySceneDetect `ContentDetector` (umbral 27) no vio cortes entre escenas oscuras; `AdaptiveDetector(adaptive_threshold=1.5, min_content_val=5)` los vio todos (2026-11-11).

## Fuentes
- `docs/editing-and-verification.md`, `docs/testing.md`, `memory/learnings.md` (2026-11-07, 2026-11-11), PR #10, #25, #28
