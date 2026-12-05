---
type: índice
status: vigente
tags: [decisiones]
summary: Índice de las decisiones tomadas, por tema, con fecha y estado.
updated: 2026-12-05
---

# Decisiones

Volver a [[Mapa del proyecto]] · Pendientes de decidir: [[Decisiones pendientes]]

```base
filters:
  and:
    - file.inFolder("06 Decisiones")
    - type == "decisión"
views:
  - type: table
    name: Decisiones
    order: [file.name, fecha, status, pr, summary]
    sort:
      - property: fecha
        direction: ASC
```

## Por tema
- **Repositorio y proceso:** [[Repositorio público y contenido general]] · [[Nombres en inglés y contenido en español]] · [[Guías en dos idiomas]] · [[Un PR por tema con su línea de changelog]] · [[Probarlo todo con un control que falle]]
- **Plugin y skills:** [[Skills en inglés con activación bilingüe]] · [[Scripts dentro de las skills en vez de una CLI]] · [[Parar si falta un script]] · [[Instalar el plugin desde GitHub]] · [[uv run para todos los scripts]] · [[Cabeceras cortas en vez de una CLI]]
- **Voz:** [[ElevenLabs como voz principal]] · [[Clonación instantánea de la voz]] · [[Cambiar de voz sin rehacer animaciones]] · [[Empalmar en vez de regenerar]]
- **Imagen:** [[HyperFrames como motor de animación]] · [[Identidad moderno oscuro con Geist]] · [[Texto mínimo por formato]] · [[Portada como primer fotograma]]
- **Verificación y contenido:** [[Libre y gratis primero en la verificación]] · [[Fuente primaria para cada afirmación]]
- **Publicar y compartir:** [[youtubeuploader en vez del MCP de YouTube]] · [[Subir como privado u oculto]] · [[rclone para compartir borradores]] · [[Web estática en un Worker de Cloudflare]]
- **Alcance:** [[Demos de producto sin motor de grabación propio]]
