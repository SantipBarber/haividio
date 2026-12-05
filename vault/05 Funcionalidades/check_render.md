---
type: funcionalidad
status: hecho
fecha: 2026-11-11
pr: "#28"
tags: [script, render, verificación, ocr]
aliases: [check_render.py]
summary: Revisión visual del render - fotogramas por plano, OCR de rótulos, texto cortado o pequeño y tramos quietos.
updated: 2026-12-05
---

# check_render

Volver a [[Funcionalidades]] · Skill: [[faceless-video]] · Componentes: [[RapidOCR]] · [[PySceneDetect]] · Calidad: [[Verificación automática]]

**Qué hace.** Un fotograma al final de cada plano (`--timeline` de HyperFrames o PySceneDetect adaptativo) y otro cada 10 s (2 s con `--expect`); OCR para texto pegado al borde (`--edge` 6 px), letra pequeña (`--min-text` 28 px) y lecturas dudosas (`--min-score` 0,8); rótulos esperados que faltan; tramos quietos de `--static` 4 s o más. Escribe `report.json`, fotogramas marcados en rojo y `contact-sheet.jpg`; sale con 1 si hay texto cortado o rótulos que faltan.

**Dependencias.** Python ≥ 3.10 y < 3.14; `numpy`, `scenedetect[opencv]`, `rapidocr`, `onnxruntime`.

**Pruebas.** Vídeo de RAG de 6:42: 218 fotogramas en 2 min, todos los rótulos menos el inventado, dos tramos quietos de más de 6 s y un rótulo gris tachado que se lee mal (PR #28). Rótulos en dos líneas con otra columna al lado (PR #31).

**Falta.** Controles de texto cortado y de 20 px frente a 32 px, vídeo hablado, demo y Windows ([[Pruebas pendientes]]).

## Fuentes
- PR #28, #31; `docs/testing.md` (#28)
