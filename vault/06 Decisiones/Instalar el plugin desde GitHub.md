---
type: decisión
status: vigente
fecha: 2026-11-08
tags: [plugin, instalación]
summary: El plugin se instala desde el marketplace de GitHub, no desde la carpeta local, para que no dependa de la rama abierta.
updated: 2026-12-05
---

# Instalar el plugin desde GitHub

Volver a [[Decisiones]] · Arquitectura: [[Plugin video-studio]]

**Contexto.** Instalado desde la carpeta local, el plugin carga las skills de la rama abierta: con una rama de vídeo antigua, la skill se queda atrás aunque `main` esté al día.

**Elección.** `claude plugin marketplace add SantipBarber/haividio` y `claude plugin install video-studio@haividio`.

**Consecuencia.** Tras fusionar hay que actualizar el plugin y reiniciar las sesiones abiertas.

## Fuentes
- `memory/learnings.md` (2026-11-08 [plugin])
