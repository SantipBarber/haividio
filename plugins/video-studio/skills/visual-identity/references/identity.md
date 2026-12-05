<!-- Copy of docs/style/identity.en.md. Edit it there and run scripts/sync_skill_references.py. -->

# Channel visual identity

> **Status:** in force since 2026-12-05: dark modern. This is the guide the `visual-identity` skill applies; directions A, B and C, proposed with it on 2026-10-31, were dropped.

## Priority

Make the video **visual, bold and modern**. It is fine if it looks AI-made; what we want to avoid is a generic or templated look. Real data and resources are better than filler illustrations (see `docs/open-resources.md`).

## Dark modern

| Token | Value |
|---|---|
| Background | `#07080B` with `#1C2029` dot grid |
| Panels | `#0F1116`, border `#232733` |
| Text | `#F4F5F7`, secondary `#8B90A0` |
| Accent | Electric lime `#D4FF3A` |
| Categories | Cyan `#5CE1E6`, violet `#A78BFA`, coral `#FF6B4A` |
| Typeface | Geist (headings 800, body 400–700) + Geist Mono (data, labels) |
| Motion | `expo.out` for entrances, `back.out` for elements that "land", short stagger |
| Signature | Top step bar (01–04) with the active step in lime; explanatory subtitle below |
| Minimum text size | 32 px at 1080p for anything that matters; the explanatory subtitle at the bottom, 40 px. 28 px is the minimum `hyperframes check` enforces, not a target: on a phone held upright it looks about 6 px tall |

Reference code: `videos/2026-10-31-rag-2026/animations/scene-03/` (HyperFrames).

CSS variables: [`tokens.css`](tokens.css). It holds the palette under its own names (`--lime`, `--panel`…) plus the theme tokens read by components from the HyperFrames catalog (`--bg`, `--surface`, `--fg`, `--brand`, `--accent`, `--font-body`…). Copy it to each project's `assets/` and link it from the root composition: a component installed with `npx hyperframes add` then comes out in the palette and Geist instead of Inter and its default greens. Blocks do not read those tokens: change their colours in the installed code.

## Avoiding a templated look

- ❌ Purple-blue-pink gradients, neon, glassmorphism, glows.
- ❌ Inter, Poppins or Roboto as the primary typeface.
- ❌ Cliché iconography: brains, robots, glowing neural networks, chips, "the Matrix".
- ❌ Filler stock or AI-generated images.
- ❌ Copy such as «revolucionario» (revolutionary), «desbloquea» (unlock) or «en el mundo actual…» (in today's world…).
- ❌ Using the same animation everywhere (fade-in + slide-up) and the same easing.
- ❌ Flat voice with no pauses or emphasis; generic corporate music.
- ✅ A short palette (3–4 colors), used with discipline.
- ✅ A recurring "signature": a 3-second intro, chapter numbers, a way of drawing arrows, a transition sound.
- ✅ Intentional imperfection: hand-drawn strokes, texture, varied rhythm.
- ✅ A point of view in the script: «yo haría esto» (I'd do this), «esto está sobrevalorado» (this is overrated).

## Voice and sound

- Voice: your own recorded voice (recommended for identity) or an ElevenLabs clone of your voice. If using a catalog voice, choose one and use it every time.
- Pace: ~150 words/minute, with pauses before key ideas.
- Music: one recurring background track, at −18 dB under the voice.
- A distinctive transition sound, always the same.

## Formats

- Long video: 1920×1080, 30 fps.
- Short: 1080×1920, safe area of 150 px at the top and bottom.
- Thumbnail: 1280×720, maximum 4 words, same background and accent as the video.
