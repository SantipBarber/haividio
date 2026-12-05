<!-- Copy of docs/workflows/06-pencil-to-hyperframes.en.md. Edit it there and run scripts/sync_skill_references.py. -->

# Workflow 6 — From Pencil to HyperFrames

Tools: [Pencil](https://pen.dev) (pen.dev, with its MCP) + `<skill-dir>/scripts/pencil_to_hyperframes.py` + HyperFrames. Skill: `pencil-to-hyperframes`.

## Idea

Design a scene's key frames in Pencil, calmly and seeing them, and have the agent turn them into a HyperFrames composition that only needs animating. On the RAG video this was done by hand and worked well and fast; the script does the mechanical steps so they need not be repeated for every scene.

Pencil exports HTML with inline styles, absolute positions and each layer's name (`data-pencil-name`). Taking it into HyperFrames needs four more things, which the script adds:

| Missing | What the script does |
|---|---|
| Ids to animate | One id per named layer, from the path of names: `Tracker/Paso 01` → `#kf-tracker-paso-01`. Repeats get `-2`, `-3`… |
| Local fonts | Downloads the latin and latin-ext subsets from Google Fonts to `assets/fonts/` and declares them with `@font-face`. HyperFrames does not accept fonts from a CDN and Geist is not bundled. |
| Images | Copies the ones the design uses to `assets/pencil/` and rewrites the paths. It looks for them next to the exported HTML and next to the `.pen`. |
| Wrapper | `<template>`, `#root` with `data-composition-id` and an empty timeline registered in `window.__timelines`. |

With `--tokens "<skill-dir>/references/tokens.css"`, every palette colour also becomes `var(--lime, #D4FF3A)`: if the identity changes, the imported scenes change too.

## Steps

1. **Design in Pencil** the scene's frames. Give layers meaningful names ("Tracker", "Paso 01", "Pregunta"): the ids come from them.
2. **Export** through the MCP, always with the explicit path of the `.pen` (if it does not exist, the MCP works on the open `.pen`, which may belong to another project):

   ```js
   Export(["<frame 1 id>", "<frame 2 id>"], "html-css", "<video>/design/export/search.html")
   Export(["<frame 1 id>", "<frame 2 id>"], "png", "<video>/design/export/")
   ```

3. **Convert:**

   ```bash
   uv run "<skill-dir>/scripts/pencil_to_hyperframes.py" <video>/design/export/search.html \
     --project <video>/animations/<project> --name search --prefix kf \
     --pen-dir <video>/design --tokens "<skill-dir>/references/tokens.css" --duration 8
   ```

   Pass the export where it already is, without copying it, and in `--project` the project folder exactly as given; `<video>/animations/<project>` is only the default.

   It prints the layer → id list and the snippet to mount the scene in `index.html`.
4. **Check before animating:** `npx hyperframes check` and a `snapshot`, compared with the Pencil PNG.
5. **Animate** by id in the composition's timeline, with the `visual-identity` skill and the voice as in workflow 3.

## Several frames: states, not slides

If the export has several frames, the first one is the composition and the rest go to `<name>.states.json`: for each id, what changes compared with the first frame (styles and text), which layers enter and which leave. Each frame's HTML, already converted and with the same ids, goes to `pencil/<name>/`: copy entering layers from there. Pencil exports several frames inside an unnamed canvas, each one shifted to the right; the script removes it. Animate from one state to the next; playing the frames back to back as stills is exactly what to avoid (HyperFrames' `figma` skill follows the same idea).

For this to work, the same element must have the same name and sit inside the same layer in every frame. The easiest way is to duplicate the frame in Pencil and change only what moves.

**Draft of the whole scene (`--draft`):** puts the blocks of every frame in the composition, hidden until their moment, and writes a timeline with one change per frame: blocks no longer present leave, new ones enter (bottom-up, staggered) and shared layers move to the next state (colour, background, border, size, position, text). With `--at 0,6,12` each frame starts when the voice names it; without it, equal stretches. It is a starting point: nothing moves within a state (`check` flags it as `dead_stretch`), and layers that enter inside a block already present must be copied by hand (the script says how many).

## Tested

With the "KF 03 · Buscar" frame of the RAG video: 96 layers with an id, 76 colours turned into variables, the background grid copied and Geist downloaded. `hyperframes check` with no errors or warnings, and the `snapshot` differs from the Pencil PNG by 1 grey level out of 255 on average (the other frames of the same design, by about 20). Real storyboard: "KF 3b · Trocear", "KF 3b · Vectorizar" and "KF 03 · Buscar", exported together. `states.json` captures what actually changes between them (the active step of the bar moves from 01 to 02 to 03, and the footer text changes) and which blocks enter and leave. Animating only those changes at seconds 3 and 6, snapshots at 1, 4 and 7 s show the bar just like each Pencil PNG; the pills come out a few pixels narrower because of how the text is drawn. With `--draft --at 0,6,12 --duration 18`, the whole scene passes `check` with no errors or reading warnings, renders in 11 s, and `check_render.py` finds the 9 labels of the three states in the video. The test surfaced four bugs, already fixed: the canvas wrapping several frames, images relative to the `.pen`, `style` attributes in single quotes (they lost position and colour) and the transition to transparent, which went through a green: the draft always gives both ends of each change.

## Watch out

- **The Pencil MCP:** with the `.pen`'s explicit path (`uri`), `execute` reads and exports that file without changing the one open in the app (checked on 11-11 with another project open). If the path does not exist, it acts on the active `.pen`, for writing too: it does not create the file, it puts the nodes into whatever document is open (this happened on 05-12, in another project's) and `Export` writes next to it. For a new design, create and open the `.pen` in the app first and check with `get_app_state` that it is listed.
- **Do not edit a `.pen` by any means other than the MCP:** it gets corrupted.
- **Positions inside a flex layout** do not appear in the HTML as coordinates: if an element moves between frames because the layout changes, `states.json` reports it as a style change of the container, not as `left`/`top`. To move it precisely, measure it in the `snapshot`.
