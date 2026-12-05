---
type: investigación
status: pendiente
fecha: 2026-11-27
tags: [voz, tts, qwen]
summary: Prueba propuesta (sin empezar) entre Qwen3-TTS local con el párrafo entero y Qwen-Audio-3.1-TTS-Flash en la nube, frente a ElevenLabs.
updated: 2026-12-05
---

# Voz alternativa a ElevenLabs

Volver a [[Investigación]] · Decisión vigente: [[ElevenLabs como voz principal]] · Componente: [[Qwen3-TTS]]

**Por qué.** ElevenLabs es lo único de pago; una voz local o más barata sin perder calidad en español abarataría los borradores y los vídeos.

**Precedente (2026-11-01).** Qwen3-TTS en local, frase a frase: texto exacto, pero pausas fijas que suenan peor. 1.7B a RTF 0,72 en el M4; ocupa 3,1 GB en la caché de Hugging Face.

**Prueba propuesta.** La misma escena real (con siglas y anglicismos) y tres tomas comparadas de oído:
- **(a) Qwen3-TTS 1.7B en local** (Apache 2.0) con el clon, generando el **párrafo entero** de la escena en una llamada. No da tiempos por palabra: se sacan con [[WhisperX]].
- **(b) Qwen-Audio-3.1-TTS-Flash** (nube, cerrado, septiembre de 2026; no es el mismo modelo): voces en español Albor y Brisa (mexicana); clonación gratis con 10-20 s de muestra, sin confirmar que el clon hable español; tiempos por palabra solo en streaming; SSML con `<sub>`, `<break>` y `<phoneme>`; 0,23 $/M de entrada y 1,87 $/M de salida (Singapur). Pide cuenta en Alibaba Cloud Model Studio. La 3.1-Next no habla español.

**Estado.** Sin empezar; la decisión de por dónde empezar está en [[Decisiones pendientes]].

## Fuentes
- `memory/backlog.md` («Voz alternativa a ElevenLabs (27-11, sin empezar)»; cambio local sin commitear a 2026-12-05), `memory/learnings.md` (2026-11-01 [voz])
