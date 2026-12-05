---
type: funcionalidad
status: hecho
fecha: 2026-11-11
pr: "#29"
tags: [skill, pencil, hyperframes]
summary: Skill que convierte fotogramas o un storyboard diseñados en Pencil en composiciones de HyperFrames listas para animar.
updated: 2026-12-05
---

# pencil-to-hyperframes

Volver a [[Funcionalidades]] · Flujo: [[Workflow 6 Pencil a HyperFrames]] · Script: [[pencil_to_hyperframes]] · Componente: [[Pencil]]

**Qué hace.** Ids estables por nombre de capa, fuentes locales, imágenes copiadas, colores de la paleta como variables y varios fotogramas leídos como estados de una animación.

**Se activa con** «anima este diseño de Pencil», «pasa los fotogramas de Pencil a HyperFrames», «tengo el storyboard en pen.dev», «importa el .pen al vídeo». Probado en español el 2026-11-11.

**Lleva.** [[pencil_to_hyperframes]]; en `references/`, el workflow 6 y `tokens.css`. Respeta la carpeta de proyecto que dé la persona (#40).

**Ojo.** Falta en la tabla de skills del README, que sigue listando cinco ([[Estado de la documentación]]).

## Fuentes
- `plugins/video-studio/skills/pencil-to-hyperframes/SKILL.md`, PR #29, #40
