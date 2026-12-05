---
type: decisión
status: vigente
fecha: 2026-11-07
pr: "#9"
tags: [web, cloudflare, despliegue]
summary: haividio.dev es HTML estático servido por un Worker de Cloudflare, que se publica solo al fusionar en main.
updated: 2026-12-05
---

# Web estática en un Worker de Cloudflare

Volver a [[Decisiones]] · Arquitectura: [[Web haividio.dev]] · Componente: [[Cloudflare Workers]]

## Elección
Páginas estáticas en `site/` (español en la raíz e inglés en `/en/`), con la configuración en `wrangler.jsonc`. GitHub Actions publica al fusionar en `main`; a mano, `just deploy`.

## Por qué
Sin servidor ni framework que mantener; el despliegue tarda unos 25 s (2026-11-08). El mismo proveedor da el correo del dominio con Email Routing.

## Consecuencias
- El token de Cloudflare tiene que ser de edición (plantilla *Edit Cloudflare Workers*); con solo lectura no publica.
- Un cambio de texto va en las dos páginas.

## Fuentes
- PR #9, `docs/web.md`, `memory/learnings.md` (2026-11-07 y 2026-11-08 [web], [correo])
