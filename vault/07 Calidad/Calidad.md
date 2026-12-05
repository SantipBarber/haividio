---
type: índice
status: vigente
tags: [calidad]
summary: Índice de verificación, pruebas, legibilidad, sonido, render y problemas conocidos.
updated: 2026-12-05
---

# Calidad

Volver a [[Mapa del proyecto]] · Pendiente: [[Pruebas pendientes]]

El agente no oye el audio ni ve el movimiento. La calidad se apoya en tres cosas: medidas automáticas que dicen qué revisar primero ([[Verificación automática]]), un método de prueba con controles que deben fallar ([[Plan de pruebas]]) y una lista de lo que tiene que oír o ver una persona (`REVIEW.md` de cada vídeo).

```base
filters:
  and:
    - file.inFolder("07 Calidad")
    - file.name != "Calidad"
views:
  - type: table
    name: Calidad
    order: [file.name, status, summary]
```

- [[Verificación automática]] — voz contra guion, render, cortes y mezcla.
- [[Plan de pruebas]] — método y estado de las casillas de `docs/testing.md`.
- [[Legibilidad]] — tamaños de texto y por qué el OCR no los prueba.
- [[Sonoridad y mezcla]] — −14 LUFS, ducking y música.
- [[Tiempos de render]] — cifras medidas en el Mac.
- [[Problemas conocidos]] — lo que aún no se detecta o falla.
