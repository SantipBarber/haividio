---
type: producto
status: vigente
tags: [privacidad, seguridad]
summary: Qué no sale nunca del equipo o del repo - claves, material de proyectos privados, datos en pantalla y gustos personales.
updated: 2026-12-05
---

# Privacidad y contenido público

Volver a [[Mapa del proyecto]] · Decisión: [[Repositorio público y contenido general]]

- **Claves** (ElevenLabs, OAuth de Google) en `.env`, fuera de git. La de ElevenLabs, restringida a lo que se usa.
- **Repositorio público:** sin clientes, empresas, datos, rutas personales ni URLs internas; los vídeos privados se quedan en ramas y carpetas locales. Este vault sigue la misma regla.
- **Lo personal** (voz, canal, estilo propio) va al sitio privado de quien hace el vídeo, no a `memory/`.
- **Antes de publicar** se revisa qué se ve en pantalla (datos personales, de clientes, claves, rutas): un enlace oculto se reenvía sin control ([[Subir como privado u oculto]]).
- **Demos:** datos sintéticos siempre que se pueda.
- **Permisos mínimos:** rclone con `drive.file`; token de Cloudflare limitado a la cuenta y la zona.
- **Web:** página de privacidad en los dos idiomas; contacto `info@haividio.dev` reenviado sin exponer el correo personal.
- **Seguridad del repo:** avisos privados de seguridad activados en GitHub.

## Fuentes
- `AGENTS.md`, `CONTRIBUTING.md`, `docs/workflows/04-publish-youtube.md`, `docs/web.md`
