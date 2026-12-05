---
type: arquitectura
status: vigente
pr: "#2"
tags: [web]
summary: Página estática bilingüe (es en la raíz, en en /en/), con privacidad y sitemap, servida por un Worker de Cloudflare.
updated: 2026-12-05
---

# Web haividio.dev

Volver a [[Arquitectura general]] · Decisión: [[Web estática en un Worker de Cloudflare]] · Componente: [[Cloudflare Workers]]

**Páginas.** `site/index.html` (es), `site/en/index.html` (en, enlazadas con `hreflang`), `site/privacidad/` y `site/en/privacy/` (las pide Google para la app OAuth), `sitemap.xml` con las cuatro, y `_headers` con caché de una semana para `/assets/*` (Geist, favicon, `og.png`).

**Detalle.** La onda de la portada sale de una toma real de voz, con los tiempos medidos por WhisperX (2026-11-08).

**Publicación.** `.github/workflows/web.yml` al fusionar en `main` un cambio de `site/**` o `wrangler.jsonc` (o a mano); secretos `CLOUDFLARE_API_TOKEN` (plantilla *Edit Cloudflare Workers*) y `CLOUDFLARE_ACCOUNT_ID`; si falta el token, avisa y no publica. A mano: `just deploy` y `just deploy-check` (dry-run).

**Correo.** `info@haividio.dev` sin buzón, reenviado con Email Routing.

**Pendiente.** Dos avisos `tight-leading` del revisor de diseño en cada página, sin decidir ([[Decisiones pendientes]]).

## Fuentes
- `docs/web.md`, `wrangler.jsonc`, `.github/workflows/web.yml`, `justfile`, `memory/learnings.md` (2026-11-08)
