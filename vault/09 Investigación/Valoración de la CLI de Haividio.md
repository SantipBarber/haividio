---
type: investigación
status: hecho
fecha: 2026-11-24
tags: [cli, skills, uv]
summary: Comparación entre meter los scripts en las skills y una CLI con uvx; ganó lo primero y la CLI quedó aplazada con disparadores claros.
updated: 2026-12-05
---

# Valoración de la CLI de Haividio

Volver a [[Investigación]] · Decisión: [[Scripts dentro de las skills en vez de una CLI]]

**Pregunta (2026-11-24).** ¿Conviene una CLI `haividio` para que los scripts funcionen fuera del repo y con cualquier agente?

**Medido (Mac, uv 0.9.10, solo `--help`).**
- Clon del repo: 7,1 MB y 1,6 s, sin LFS ni vídeos.
- Arranque en caché: a) 0,11 s, b) 0,13 s; primera vez 19,0 s y 17,4 s.
- Sin conexión, la CLI funciona con un SHA en caché y falla con un tag.
- WhisperX no resuelve en Python 3.15 (sí en 3.12).

**Conclusión.** a) scripts en las skills: gana en versiones, publicación y red (5 de 9 scripts sin dependencias); b) CLI: solo gana en dar el mismo comando en todos los agentes. Seis skills, y cinco citaban `docs/` o `videos/`, que una CLI no arregla.

**Se descartó** ejecutar `npx npmx`: en npm hay un paquete `npmx` 0.0.0 sin repositorio. `haividio` da 404 en npm y PyPI. Si algún día hay CLI: `uv tool install` desde GitHub con tag o SHA fijado.

**Disparadores para retomarla:** uso a mano sin agente, otro proyecto o CI, código compartido entre scripts, o rutas de skill que fallen en algún agente.

## Fuentes
- PR #40 (descripción y pruebas), `CHANGELOG.md` 0.4.0
