# Identidad visual del canal

*[English](identity.en.md)*

> **Estado:** vigente desde el 2026-12-05: moderno oscuro. Es la guía que aplica la skill `visual-identity`; las direcciones A, B y C, que se propusieron con ella el 2026-10-31, se descartaron.

## Prioridad

Que el vídeo sea **visual, potente y moderno**. No pasa nada porque se note que está hecho con IA; lo que queremos es que no se vea genérico ni de plantilla. Mejor datos y recursos reales (ver `docs/open-resources.md`) que ilustraciones de relleno.

## Moderno oscuro

| Token | Valor |
|---|---|
| Fondo | `#07080B` con rejilla de puntos `#1C2029` |
| Paneles | `#0F1116`, borde `#232733` |
| Texto | `#F4F5F7`, secundario `#8B90A0` |
| Acento | Lima eléctrico `#D4FF3A` |
| Categorías | Cian `#5CE1E6`, violeta `#A78BFA`, coral `#FF6B4A` |
| Tipografía | Geist (títulos 800, texto 400–700) + Geist Mono (datos, etiquetas) |
| Movimiento | `expo.out` para entradas, `back.out` para elementos que "aterrizan", stagger corto |
| Firma | Barra de pasos superior (01–04) con el paso activo en lima; subtítulo explicativo abajo |
| Texto mínimo | 32 px en 1080p para lo que importa; el subtítulo explicativo de abajo, 40 px. 28 px es el mínimo que exige `hyperframes check`, no un objetivo: en un móvil en vertical se ve a unos 6 px |

Código de referencia: `videos/2026-10-31-rag-2026/animations/scene-03/` (HyperFrames).

Variables CSS: [`tokens.css`](tokens.css). Lleva la paleta con sus nombres (`--lime`, `--panel`…) y además los tokens de tema que leen los componentes del catálogo de HyperFrames (`--bg`, `--surface`, `--fg`, `--brand`, `--accent`, `--font-body`…). Cópialo a `assets/` de cada proyecto y enlázalo en la composición raíz: un componente instalado con `npx hyperframes add` sale entonces con la paleta y Geist, en vez de Inter y sus verdes por defecto. Los bloques no leen esos tokens: sus colores se cambian en el código instalado.

## Para no parecer de plantilla

- ❌ Degradados morado-azul-rosa, neones, glassmorphism, brillos.
- ❌ Inter, Poppins o Roboto como tipografía principal.
- ❌ Iconografía cliché: cerebros, robots, redes neuronales brillando, chips, "matrix".
- ❌ Imágenes de stock o generadas de relleno.
- ❌ Copys tipo "revolucionario", "desbloquea", "en el mundo actual…".
- ❌ Todo con la misma animación (fade-in + slide-up) y el mismo easing.
- ❌ Voz plana sin pausas ni énfasis; música corporativa genérica.
- ✅ Una paleta corta (3–4 colores) usada con disciplina.
- ✅ Una "firma" recurrente: intro de 3 s, numeración de capítulos, forma de dibujar flechas, sonido de transición.
- ✅ Imperfección intencionada: trazos a mano, textura, ritmo variable.
- ✅ Opinión propia en el guion: "yo haría esto", "esto está sobrevalorado".

## Voz y sonido

- Voz: la tuya grabada (recomendado para identidad) o una voz ElevenLabs clonada de la tuya. Si es una voz de catálogo, elegir una y usar siempre la misma.
- Ritmo ~150 palabras/minuto, pausas antes de las ideas clave.
- Música: una sola pista de fondo recurrente, a -18 dB bajo la voz.
- Sonido de transición propio y siempre el mismo.

## Formatos

- Vídeo largo: 1920×1080, 30 fps.
- Short: 1080×1920, zona segura de 150 px arriba y abajo.
- Miniatura: 1280×720, máximo 4 palabras, mismo fondo y acento que el vídeo.
