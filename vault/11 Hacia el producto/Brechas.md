---
type: plan
status: vigente
tags: [brechas, prioridades]
summary: Lo que separa a Haividio de ser fiable para cualquiera con cualquier agente, priorizado (bloquea / importante / mejora).
updated: 2026-12-05
---

# Brechas

Volver a [[Mapa del proyecto]] · Estado: [[Estado del proyecto]] · Plan: [[Hoja de ruta]]

Meta implícita del proyecto: que cualquiera, con cualquier agente, haga un vídeo de calidad siguiendo el repo. Medido contra eso:

## 🔴 Bloquea
1. **Solo probado de punta a punta con Claude Code.** El README promete cinco agentes; pi y OpenCode encuentran y ejecutan las skills, pero nadie ha hecho un vídeo entero con ellos, y Codex y Cursor no se han abierto. *Salida:* un vídeo corto completo con pi u OpenCode y una sesión con Codex.
2. **Pruebas de 0.3.0 sin cerrar desde el 2026-11-11.** 17 casillas abiertas; el changelog las arrastra. *Salida:* las que puede hacer un agente en el Mac, hechas; las 3 que exigen oír o ver y las de Windows, hechas o con dueño.

## 🟠 Importante
3. **Windows sin probar** pese a la guía y la sección del README.
4. **Documentación desfasada** (seis skills listadas como cinco, identidad «propuesta», casillas resueltas sin marcar, `learnings.md` parado el 2026-11-14) ([[Estado de la documentación]]).
5. **Python mínimo indefinido:** cabeceras que piden 3.10 y pruebas con 3.9; guías que mezclan `python3` y `uv run`.
6. **Sincronía no reutilizable:** [[build_root]] vive en el vídeo de RAG; cada vídeo nuevo tendría que copiarlo y adaptarlo.
7. **Workflows 1 y 2 sin ejemplo** en el repo.

## 🟡 Mejora
8. Shorts verticales y versión en inglés (más alcance con el mismo trabajo).
9. Voz local para borradores (ahorra créditos al cuadrar tiempos).
10. Verificación de cortes dentro de una palabra y del desfase rótulo-voz.
11. Librería de componentes reutilizables (barra de pasos, tarjetas, paneles).
12. Analítica de retención por escena para saber si un vídeo funciona.

## Fuentes
- [[Pruebas pendientes]], [[Backlog]], [[Estado de la documentación]], `docs/other-agents.md`
