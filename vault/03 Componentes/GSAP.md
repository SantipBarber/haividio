---
type: componente
status: vigente
etapa: animación
licencia: gratuita (GreenSock)
tags: [animación, javascript]
summary: Librería de animación de las composiciones de HyperFrames, copiada a assets/ para renders sin red.
updated: 2026-12-05
---

# GSAP

Volver a [[Componentes]] · Motor: [[HyperFrames]]

Las composiciones animan con líneas de tiempo GSAP; [[build_root]] mueve `tl.time` para sincronizar con la voz. Reglas del lint de HyperFrames: `x`/`y` en vez de `left`/`top`, sin mezclar `transform` de CSS, estados iniciales con `gsap.set` fuera del timeline, `xPercent: -50` para centrar. Movimiento de la identidad: `expo.out` y `back.out`. `gsap.min.js` va copiado en `assets/` de cada proyecto.

## Fuentes
- `memory/learnings.md` (2026-10-31 [lint], [assets]), `docs/style/identity.md`
