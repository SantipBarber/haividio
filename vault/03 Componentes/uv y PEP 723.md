---
type: componente
status: vigente
etapa: ejecución
licencia: MIT/Apache-2.0
tags: [python, scripts]
summary: Los scripts de las skills declaran sus dependencias en la cabecera (PEP 723) y se ejecutan con uv run, sin entornos a mano.
updated: 2026-12-05
---

# uv y PEP 723

Volver a [[Componentes]] · Decisión: [[Scripts dentro de las skills en vez de una CLI]]

| Script | Python | Dependencias |
|---|---|---|
| [[tts]], [[splice_voice]] | ≥ 3.9 | ninguna |
| [[check_publishing]], [[make_captions]], [[pencil_to_hyperframes]] | ≥ 3.10 | ninguna |
| [[duck_music]], [[detect_glitches]] | ≥ 3.10 | numpy |
| [[check_voice]] | ≥ 3.10, < 3.14 | whisperx==3.8.6 |
| [[check_render]] | ≥ 3.10, < 3.14 | numpy, scenedetect[opencv], rapidocr, onnxruntime |

Cinco de nueve no tienen dependencias. La primera ejecución con dependencias tarda ~17-19 s; en caché, ~0,1 s (2026-11-24). Las guías mezclan `python3` y `uv run`: ver [[Decisiones pendientes]].

## Fuentes
- Cabeceras de los scripts (comprobadas el 2026-12-05), PR #40
