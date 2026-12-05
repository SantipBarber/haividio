---
type: componente
status: vigente
etapa: web
licencia: servicio
tags: [web, despliegue, correo]
summary: Sirve haividio.dev como assets estáticos y da el correo del dominio con Email Routing.
updated: 2026-12-05
---

# Cloudflare Workers

Volver a [[Componentes]] · Arquitectura: [[Web haividio.dev]] · Decisión: [[Web estática en un Worker de Cloudflare]]

Worker `haividio` (`wrangler.jsonc`, `compatibility_date` 2026-11-01) con `site/` como assets y dominios `haividio.dev` y `www.haividio.dev`. Despliegue con `cloudflare/wrangler-action@v4` (wrangler 4.158.0) o `just deploy`. Email Routing reenvía `info@` a una dirección verificada; al activarlo crea los MX, SPF y DKIM (2026-11-08).

## Fuentes
- `wrangler.jsonc`, `.github/workflows/web.yml`, `docs/web.md`, `memory/learnings.md` (2026-11-08 [correo])
