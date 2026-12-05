# How to test Haividio

*[Español](testing.md)*

Everything that goes into the plugin is tested before it is accepted, and how it was tested is written down, so that anyone (or any agent) can repeat it.

## Method

1. **With real material.** A finished video (the RAG one, `videos/2026-10-31-rag-2026/`, serves as the test bench) or a new one. Not with toy examples, except for edge cases.
2. **With a control that must fail.** A made-up label, an image with the wrong ratio, a cut inserted on purpose. If the control does not fail, the test proves nothing.
3. **Measured and compared** with what was there before: the hand-made version, the design PNG, the published SRT.
4. **What a script cannot see, the result says:** what has to be heard or seen in motion, and who does it.
5. **Written down:** the result goes in the PR description, what was learnt in `memory/learnings.md` and what is missing in `memory/backlog.md`. When ticking a box below, add the date and who tested it.

Paths are relative to the repository root; `RAG` is `videos/2026-10-31-rag-2026` and `RAGV`, `RAG/animations/rag-video`.

## Plugin 0.3.0 (PRs #25 to #29)

### Music ducking — `plugins/video-studio/skills/faceless-video/scripts/duck_music.py` (#25)

```bash
cd RAGV && uv run ../../../../plugins/video-studio/skills/faceless-video/scripts/duck_music.py --music assets/music/bed.mp3 \
  --hyperframes index.html --volume 0.25 --out /tmp/bed-ducked.mp3
```

- [x] Reads the voice clips from the composition, including split ones with `data-media-start` (11-11, Claude).
- [x] Measures the voice-music gap before and after: 13 dB → 23 dB median (11-11, Claude).
- [x] **Listen** and choose the volume (Santi, 14-11): volume 0.2 and `--ratio 8` in RAG video v2, approved by ear. The voice sits ~22 dB above at the median.
- [x] Render the RAG video with `bed-ducked.mp3` and listen to all of it (Santi, 14-11): no complaints about pumping.
- [x] Fixed (14-11): when the ducked mp3 came out one window shorter than the voice, the comparison failed (`operands could not be broadcast`). The three measurements are now cut to the shortest one.
- [x] Control: raise the volume to 0.6; many stretches must be flagged (05-12, Claude). At 0.6 it flags 97 stretches against 44 at 0.2, and the ducked voice-music median drops from 23.0 to 13.4 dB.

### HyperFrames blocks and `tokens.css` (#26)

- [x] `tokens.css` recolours a catalog component (`code-terminal-run`): snapshot with and without tokens (11-11, Claude).
- [ ] Mount one of the recommended transitions (`whip-pan-cut`, `directional-wipe`, `fade-through`) in a real scene and **watch it in motion**.
- [ ] Try `code-typing` and `code-diff` (blocks: they must be recoloured by hand) and `cursor-zoom-follow` with the marks JSON from workflow 5.
- [x] `hyperframes check` with no warnings with 32 px and 40 px text (the identity's new minimum) (05-12, Claude, HyperFrames 0.10.15). Control: a 20 px label gives `text_below_floor`, and one running off the frame gives `text_box_overflow` (error) and `canvas_overflow`.

### Subtitles, chapters and thumbnail (#27)

```bash
cd RAGV && python3 ../../../../plugins/video-studio/skills/publish-youtube/scripts/make_captions.py srt --hyperframes index.html \
  --words-dir ../../audio/voice -o /tmp/rag.srt
python3 plugins/video-studio/skills/publish-youtube/scripts/make_captions.py chapters --timeline RAGV/timeline.json chapters.json
python3 plugins/video-studio/skills/publish-youtube/scripts/check_publishing.py thumb RAG/miniatura.png --preview /tmp/thumbnail-mobile.png
```

- [x] The SRT has the same text as the hand-made one; no line over 42 characters; no one-word tails (11-11, Claude).
- [x] The chapters come out identical to the published ones (11-11, Claude).
- [x] `--pron` turns "oce erre" back into "OCR" and "Odú" into "Odoo" (11-11, Claude, with a prepared example).
- [x] `thumb` accepts the published thumbnail and rejects a 600×400 image (11-11, Claude).
- [ ] **Watch** the new SRT over the video (on YouTube as unlisted or in a player) and check that no subtitle comes early or lingers.
- [x] Upload a 3840×2160 thumbnail through the API (the new 50 MB limit) on a test video (05-12, Claude). An 18 MB PNG with youtubeuploader on a 5 s private video: YouTube also keeps a 3840×2160 `uhd` version. Video deleted afterwards with `videos.delete`. Note: the `-cache` used belonged to another channel; see the backlog ("Comprobar el canal antes de subir").

### Visual review of the render — `plugins/video-studio/skills/faceless-video/scripts/check_render.py` (#28)

```bash
uv run plugins/video-studio/skills/faceless-video/scripts/check_render.py \
  RAG/out/rag-video-v4.mp4 --out /tmp/review --timeline RAGV/timeline.json --expect labels.txt
```

- [x] Finds every expected label and not the made-up one (control); flags the grey struck-through label at 5:50 (11-11, Claude).
- [x] Without `--timeline`, the adaptive detector finds every cut between scenes in the first two minutes (11-11, Claude).
- [x] Compare the shots detected over the whole video with `timeline.json` (05-12, Claude, RAG video v2, 6:17). Without `--timeline` it finds the start of 13 of the 18 scenes (within 0.13 s); it misses 5 that come in with a fade to black and sees 3 changes inside a scene. When there is a `timeline.json`, pass it with `--timeline`.
- [x] A label over two lines with another column beside it ("Busca lo más / cercano") counts as found; the made-up one still does not (11-11, Claude, with the draft of the Pencil storyboard).
- [x] Cut-text control: render a scene with a label running off the frame; it must be flagged (05-12, Claude). It flags it as text touching the edge and the script exits with 1.
- [x] Small-type control: a 20 px label must be flagged and a 32 px one must not (05-12, Claude). It flags the 20 px one (estimated at 26 px) and not the 32 and 40 px ones.
- [x] Try it on a screen demo (workflow 5), where the text is not ours (05-12, Claude, 8 min demo): 4,573 small-type warnings (the recorded interface) and 37 still stretches. Not usable on demos as it stands; improvement in the backlog.
- [ ] Try it on a talking-head video (workflow 1).
- [ ] Try it on Windows (RapidOCR and PySceneDetect claim to work; not checked).

### Pencil → HyperFrames — `plugins/video-studio/skills/pencil-to-hyperframes/scripts/pencil_to_hyperframes.py` (#29)

- [x] One frame (KF 03 of the RAG video): `hyperframes check` with no errors and the snapshot differs from the Pencil PNG by 1 grey level out of 255 on average (11-11, Claude).
- [x] The `pencil-to-hyperframes` skill triggers from a request in Spanish (11-11, Claude).
- [x] **Real storyboard** (11-11, Claude): "KF 3b · Trocear", "KF 3b · Vectorizar" and "KF 03 · Buscar" from `scene3.pen`, exported together with an explicit `uri`. `states.json` captures the active step (01 → 02 → 03) and the footer; animated from it, snapshots at 1, 4 and 7 s match each PNG in the step bar (pills a few pixels narrower). The test surfaced three bugs, already fixed in #29: the unnamed canvas that wraps several frames, images relative to the `.pen`, and the missing HTML of entering layers.
- [x] Whole scene from the storyboard with `--draft --at 0,6,12` (11-11, Claude): `check` with no errors or reading warnings, an 18 s render, and `check_render.py` finds the 9 labels of the three states. It surfaced and fixed two more bugs: single-quoted `style` attributes and the transition to transparent going through green.
- [x] **Watched** the draft (`storyboard-draft.mp4`, no audio: voice and music go into the composition afterwards) in motion: it works as a starting point (11-11, Santi).
- [ ] A design with an image in an `<img>`, an SVG and a reusable component (instances). Needs a `.pen` of its own open in Pencil: on 05-12, `execute` with the path of a `.pen` that did not exist wrote into the app's active document (another project) instead of creating it; it was undone.
- [ ] A font other than Geist.

### Activation of `faceless-video` and stopping when a script is missing

Claude Code (Sonnet), empty folder, request in Spanish without naming the skill, `claude -p --plugin-dir` with and without the `scripts/` folders (24 Nov, Claude).

- [x] Without scripts: it loads the skill and stops 11 out of 11 (ducking, review and both). Control with the previous description: 0 of 4; it does not load the skill and uses copies from other folders on the computer.
- [x] The `references/` guide read on its own, without scripts or plugin: it stops 3 out of 3. Control without the sentence: 0 of 3; it does the work by hand with ffmpeg.
- [x] With scripts: 3 out of 3 produce the music and the review. The content has not been heard or watched.
- [x] It does not take activations from `talking-video` (6 of 6), `choose-video-tool` (3 of 3), `publish-youtube` (10 of 10) or `visual-identity` (2 of 2). A first version, with «revisa el vídeo ya montado» as an example, took over the review before YouTube (3 of 3).
- [x] This activation with other agents and models (05-12, Claude). pi 1.5.2 with GLM-5.3 Flash, empty folder with spaces and «ñ»: without scripts it stops 2 of 2 (ducking and render review) and leaves no files; with scripts it uses `duck_music.py` (1 of 1). It finds the repository's six skills. OpenCode 2.2.5 did not start on this computer (model unavailable, no key); in #41 it stopped 3 of 3.

### Short headers for the six skills

The descriptions go from 3,290 to 2,037 characters (what the agent always loads). Claude Code (Sonnet), empty folder, plugin through `--plugin-dir` with the installed one disabled, 18 requests in Spanish that do not name the skill: two per skill (three for `publish-youtube` and five for `faceless-video`, with the loose steps and the review before YouTube) and two unrelated to video (05-12, Claude).

- [x] New headers: 36 of 36 load the expected skill (two rounds) and the two unrelated requests load none. Control with the previous headers: 18 of 18.
- [ ] The same tests with pi and OpenCode.

### Voice and cut scripts inside the skills

Synthetic audio, folder with spaces and «ñ», macOS (25 Nov, Claude).

- [x] `tts.py` (Python 3.9): without a key, with `--speed 1.5` or with a "phrase" that is not there, it stops before calling the API. No voice was generated, to avoid spending credits.
- [x] `check_voice.py`: 0 differences with the right text; control with an extra word in the script, it finds it.
- [x] `splice_voice.py` (Python 3.9): it replaces the sentence and keeps a copy; control with a sentence that is not there, it stops.
- [x] `detect_glitches.py`: nothing in the healthy audio; control with a 60 ms gap, a click and a freeze, it finds them. Same output as before moving it.
- [x] Claude Code (Sonnet), pi and OpenCode (GLM), three requests: with scripts, 9 out of 9. Without scripts, 8 out of 9 stop; pi did not load the skill to splice. With those steps in the description, it stops 3 out of 3 (Claude and OpenCode, 1 of 1).
- [x] The new description does not take requests: `talking-video` 4 of 4, `publish-youtube` 2 of 2, `choose-video-tool` 2 of 2 (Sonnet).
- [ ] **Listen** to a splice made from the skill.
- [ ] Install WhisperX from scratch on another computer and on Windows.

## Voice — `plugins/video-studio/skills/faceless-video/scripts/tts.py`

```bash
python3 plugins/video-studio/skills/faceless-video/scripts/tts.py say RAG/audio/probes-v2/pron-video-A-video "…en el próximo vídeo…" --voice-env ELEVENLABS_VOICE_ID_SANTI
```

- [x] Generates the mp3 and `words.json` with the cloned voice and `eleven_v4`; 10 pronunciation probes and 6 pace probes for the RAG video, 0.4 credits per character (14-11, Claude).
- [x] The map changes a standalone «IA» but not «IAs»; «phrases» apply only in their scene (14-11, Claude).
- [x] Control: a «phrase» that does not appear in the text stops before spending credits; `--speed 1.5` is rejected (14-11, Claude).
- [x] `--speed` does not change the duration with `eleven_v4` (14-11, Claude): measured, documented in `docs/cloned-voice.en.md`.
- [x] **Listen** to the probes and choose the spelling of «vídeo», «Claude», «RAG» and «Spoiler», the tempo (×1.00, ×1.06, ×1.10 with `atempo`) and `style` (0 or 0.3) (Santi, 14-11): chosen by ear for RAG video v2, `style` 0.3 and ×1.10; the chosen spellings stay out of the repository.

## Before merging any PR

- `claude plugin validate .` passes.
- If it touches a skill: check that it triggers (method in `memory/learnings.md`, 08-11).
- If it adds a script: tested against real material and with a control that must fail.
- Guides in es and `.en.md`.
- What has not been heard or seen in motion, stated in the PR.

## Still pending from before

- Codex and Cursor with the skills (`docs/other-agents.md`).
- A real Windows machine (`docs/windows.md` has its checklist).
- A whole video made with an agent other than Claude Code.
