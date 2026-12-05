---
type: componente
status: vigente
etapa: verificación
licencia: Apache-2.0
tags: [ocr, verificación]
summary: OCR local que lee los rótulos del render en check_render; lee bien el español, pero mejor que una persona.
updated: 2026-12-05
---

# RapidOCR

Volver a [[Componentes]] · Script: [[check_render]] · Calidad: [[Legibilidad]]

Lee tildes, «» y ¿? a ~0,5 s por fotograma en el M4 (2026-11-11). La altura de su caja estima el tamaño de letra (1 a 1,2 veces en Geist), pero sigue leyendo 28 px a 360 px de ancho: no prueba la legibilidad en el móvil. Elegido en el top 5 de [[Investigación de features del plugin]]. Windows sin comprobar.

## Fuentes
- `memory/learnings.md` (2026-11-11 [verificación])
