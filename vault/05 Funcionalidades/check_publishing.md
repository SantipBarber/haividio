---
type: funcionalidad
status: hecho
fecha: 2026-11-10
pr: "#17"
tags: [script, youtube, validación]
aliases: [check_publishing.py]
summary: Valida la ficha de YouTube antes de subir (meta), la visibilidad real después (result) y la miniatura a tamaño de móvil (thumb).
updated: 2026-12-05
---

# check_publishing

Volver a [[Funcionalidades]] · Skill: [[publish-youtube]] · Decisión: [[Subir como privado u oculto]]

**Qué hace.**
- `meta <meta.json> <vídeo>`: título ≤ 100 caracteres sin `<` ni `>`, descripción ≤ 5000 bytes, etiquetas ≤ 500 caracteres, capítulos (el primero en 0:00, al menos 3, en orden, ≥ 10 s, ninguno tras el final), visibilidad no pública salvo `--allow-public`, `madeForKids` y `containsSyntheticMedia` declarados.
- `result <upload-result.json> --expect private|unlisted|public`: avisa si YouTube dejó otra visibilidad (proyecto sin auditar).
- `thumb <imagen> [--short] [--preview]` (PR #27): formato, 16:9 o 9:16, lado corto ≥ 640 px, ≤ 50 MB y vista previa a 360 y 168 px de ancho.

**Dependencias.** Python ≥ 3.10 según su cabecera, aunque se ejecutó bien con el 3.9 de macOS (2026-11-24) ([[Decisiones pendientes]]).

**Pruebas.** La descripción real del vídeo de RAG pasa; una ficha con errores marca los 8 (PR #17). `thumb` acepta la miniatura publicada y rechaza una de 600×400 (2026-11-11).

## Fuentes
- PR #17, #27; `docs/testing.md`
