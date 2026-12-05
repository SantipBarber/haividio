---
type: pendiente
status: pendiente
tags: [decisiones]
summary: Decisiones que solo puede tomar el mantenedor, con opciones y una recomendación.
updated: 2026-12-05
---

# Decisiones pendientes

Volver a [[Backlog]] · Tomadas: [[Decisiones]] · Plan: [[Hoja de ruta]]

1. **Siguiente paso del plugin:** cerrar las [[Pruebas pendientes]] de la 0.3.0 o empezar la siguiente tirada (shorts verticales, voz local, inglés). *Recomendación:* cerrar primero las pruebas que puede hacer un agente (una tarde) y las tres que exigen oír o ver, porque el changelog arrastra esas casillas desde el 2026-11-11.
2. **Voz alternativa:** empezar por Qwen3-TTS en local con el párrafo entero, o crear la cuenta de Alibaba para Qwen-Audio-3.1-TTS-Flash. *Recomendación:* la local primero; no pide cuenta ni gasto ([[Voz alternativa a ElevenLabs]]).
3. **Identidad visual:** confirmar la dirección D (moderno oscuro) y borrar A, B y C de `docs/style/identity.md`, que sigue marcada como «propuesta». *Recomendación:* confirmarla; es la que usan el vídeo, la miniatura y la web ([[Identidad moderno oscuro con Geist]]).
4. **Python mínimo:** declarar 3.9 (el de macOS) o pasar todos los scripts a `uv run`. Solo `tts`, `splice_voice`, `check_publishing` y `pencil_to_hyperframes` se han probado con 3.9. *Recomendación:* `uv run` en todas las guías; elimina la duda en Windows.
5. **whisper-cpp o Parakeet:** elegir uno y desinstalar el otro para ganar espacio en disco.
6. **Avisos `tight-leading` de la web:** dos en cada página (`site/index.html`, `site/en/index.html`); sin saber si el interlineado es intencionado.
7. **CLI `haividio`:** sigue aplazada; retomarla solo si se da alguno de sus disparadores ([[Valoración de la CLI de Haividio]]).
8. **Ramas locales antiguas** (`chore/ignorar-pruebas-voz`, `docs/changelog`, `docs/ingles`, `english-paths`, `memoria/preferencias-fuera`, `skills-voice-scripts`): borrar las ya fusionadas. Hace falta el visto bueno del mantenedor.

## Fuentes
- `CHANGELOG.md`, `docs/style/identity.md`, `docs/testing.md`, `memory/backlog.md`, `git branch`
