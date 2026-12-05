---
type: funcionalidad
status: hecho
fecha: 2026-10-31
pr: "#41"
tags: [skill, sin-cara, voz]
aliases: [video-sin-cara]
summary: Skill que produce vídeos sin cara de principio a fin y también pasos sueltos (ducking, voz contra guion, empalme, revisión del render).
updated: 2026-12-05
---

# faceless-video

Volver a [[Funcionalidades]] · Flujo: [[Workflow 3 Vídeo sin cara]] · Arquitectura: [[Pipeline de un vídeo sin cara]]

**Qué hace.** Investigación, guion por escenas, voz en off, animación con [[HyperFrames]] o [[Remotion]], render y subtítulos. Desde el PR #41 (2026-11-24) también pasos sueltos sobre un vídeo ya montado: bajar la música, comparar la voz con el guion, sustituir una frase o la revisión visual del render (no la revisión previa a YouTube, que es de [[publish-youtube]]).

**Se activa con** «vídeo sin cara», «vídeo explicativo», «hazme un short», «guion por escenas», «vídeo animado con voz en off», «baja la música cuando habla la voz», «busca textos cortados o tramos quietos en el render».

**Lleva.** Cinco scripts: [[tts]], [[check_voice]], [[splice_voice]], [[duck_music]] y [[check_render]]. En `references/`, las guías de montaje y verificación y de voz clonada. Pide aprobación antes de gastar créditos o descargar WhisperX (#42).

**Pruebas.** Sin scripts y sin nombrar la skill, para 11 de 11 (antes, 0 de 4); no se activa en 16 frases ajenas (2026-11-24). Ver [[Parar si falta un script]].

**Sin probar.** Encargos en inglés, otros modelos de Claude, Codex, Cursor y Windows.

## Fuentes
- `plugins/video-studio/skills/faceless-video/SKILL.md`, PR #40, #41, #42, `docs/testing.md`
