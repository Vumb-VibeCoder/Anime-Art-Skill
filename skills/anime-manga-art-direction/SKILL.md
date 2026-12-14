---
name: anime-manga-art-direction
description: Art direction, anti-slop execution engine, prompt engineering, and QA workflow for generating human-looking anime illustrations and manga comic pages with AI. Use whenever generating, prompting, refining, or reviewing anime/manga art, manga pages, webtoon panels, or sequential character scenes so the output avoids common AI tells (RLHF glossy slop, mechanical linear strokes, smooth gradient screentones, pink-elephant negative prompt backfires, cramped frames, awkward panel overflow, stiff joints, AI halo bleed, and 3D spatial/mechanical errors).
---

# Anime & Manga Art Direction (Anti-AI-Look Skill)

Use this skill whenever crafting prompts, directing image-generation tools, or reviewing generated anime/manga artwork and comic pages. It combines **authentic Japanese mangaka craft rules** with an **Anti-Slop Execution Engine** designed specifically around how modern diffusion/transformer image models actually behave.

## Visual Craft Reference Plates (Built-In)
Inspect or cite these bundled visual diagrams in `assets/` when planning pages and auditing outputs:
- [panel-layouts.svg](assets/panel-layouts.svg) — Asymmetric Tonal Whiplash, 65%-Headroom Silence, and Hero+Insert+Split templates vs. AI equal stacked boxes.
- [ink-and-screentone.svg](assets/ink-and-screentone.svg) — Binary G-pen ink, 3× foreground/background line weight contrast, and hard-cut 1-bit dot screentone vs. AI halo & smooth gradients.
- [organic-line-imperfection.svg](assets/organic-line-imperfection.svg) — Analog G-pen pressure swell, visible pen overshoots, stray sketch flicks, and facial/body micro-skew vs. overly sharp uniform digital lines.
- [speech-bubbles.svg](assets/speech-bubbles.svg) — Japanese manga speech bubble shape language by vocal tone.
- [3d-blocking-door.svg](assets/3d-blocking-door.svg) — Top-down 3D floor plan, boundary lock, handedness lock, and mechanical sliding-door physics.

---

## Anti-Slop Execution Engine (Read First!)

Long, multi-panel prompts stuffed with "NO X" constraints fail because of **RLHF glossy aesthetic bias, latent-space averaging, prompt dilution, and the pink-elephant negative-prompt bug**. Always execute with these **3 operational rules** (full technical breakdown in [anti-slop-execution.md](references/anti-slop-execution.md)):

1. **One Panel Per Generation (Panel-by-Panel Assembly):** Never generate a full 3–5 panel manga page in one prompt when continuity matters. Generate **1 panel at a time** at its exact aspect ratio, then assemble panels onto the page canvas and add crisp lettering/SFX in post-production.
2. **Compact Positive-Only Prompts (60–90 Words Max):** On natural-language models (Gemini, GPT-Image, Flux without a separate negative field), **do NOT paste long "avoid / NO X" lists into the main prompt** (they trigger the pink-elephant effect). Use **4–5 crisp positive visual anchors** per panel. Only use the Negative Constraints block in [prompt-modifiers.md](references/prompt-modifiers.md) on engines with a dedicated Negative Prompt field.
3. **Visual Reference Grounding:** Whenever possible, attach 1–2 real human-drawn manga reference images (from `assets/local-references/` or user-supplied references: style ref + character sheet/previous panel). One real reference image overrides RLHF aesthetic defaults better than 500 words of text.

---

## Core Manga Craft Rules

### 1. Analog G-Pen Pressure Swell, Stray Strokes & Depth Hierarchy (Fix "Too Sharp / Uniform" & "AI Halo")
- **Break sterile digital sharpness with analog ink-on-paper feel**: avoid hyper-crisp, uniform vector-like outlines. Demand **dramatic G-pen pressure swell** (thick juicy black ink on shadow/bent contours tapering down to whisper-thin hairlines on lit edges), **visible pen overshoots at corners**, **loose stray sketch/construction flicks**, slight hand wobble on long lines, and subtle analog printed-paper ink grain. See [organic-line-imperfection.svg](assets/organic-line-imperfection.svg).
- **Enforce depth-based line weight hierarchy**: foreground character outer contours are 2–3× bolder than inner clothing folds and background architecture (desks, windows, train platforms—drawn with ultra-thin fading maru-pen lines or omitted).
- **Zero AI Halo / Glow Bleed**: ink meets paper/tone cleanly with no soft white glow or airbrush mist separating foreground from background.
- **Comic motion arcs, never digital blur**: show waving hands or quick motion via crisp repeated hand-inked contours + 2–3 tiny curved arcs.

### 2. Hard-Cut Visible Screentone & Pure Black/White Hair (Fix "Smooth Gradient Tone")
- **Flat, visible dot-grid halftone sheets with sharp cut edges** on cardigans, blazers, skirts, and cast shadows—zero smooth airbrushed grey gradients on hair or clothing.
- **Pure black (`beta`) & crisp white**: light hair = pure white with crisp ink strands; dark hair = solid pure black ink with sharp white highlight streaks; dark knit scarves = solid black with tiny hand-stippled white dots; collar/chin shadows = solid black ink wedges.
- **Lock one clear directional light source** so shadows and eye catchlights agree.

### 3. Detail Budgeting, Tonal Whiplash & Crowd Falloff (Fix "Over-Rendering & Stiff Arms")
- **Tonal & Detail Whiplash**: contrast low-detail/chibi comedic panels (`> <` eyes, deadpan `T T` faces, pure white backgrounds) directly against sudden high-detail emotional close-ups on the same page.
- **Crowd & Depth Falloff**: full detail on foreground leads only; midground gets lighter ink; far background people drop to minimal-stroke or faceless silhouettes.
- **Simplify repeating geometric floor/tile patterns**: avoid densely drawn tactile paving dots, intricate tile grids, or brick patterns that warp and melt—suggest floor texture with a few clean, sparse perspective lines fading into white.
- **Natural joints, fabric tension & articulated hands**: bent elbows and tugging hands show 2–3 converging V-shaped fabric folds at the inner crease, taut outer sleeves, and relaxed wrist-to-cuff gaps. When holding thin objects (train tickets, letters, pens), clearly articulate **thumb on top + separated curved supporting fingers underneath** with distinct knuckle joints—never a blunt fused mitten silhouette.

### 4. Organic Facial & Body Micro-Skew, Committed Gaze & Micro-Details
- **Subtle hand-drawn skew in facial features**: slightly uneven eye sizes/heights following perspective, slightly off-center nose dash, asymmetric mouth curve pulled to one side during emotion, and an organically imperfect jawline (never a mathematically mirrored anime oval).
- **Gestural body micro-skew**: uneven shoulder slope, relaxed slouching, subtle limb stretch/compression for energy over 3D-rigged mannequin proportions.
- **Committed gaze vector**: specify the exact physical target of the character's eyes plus a concrete micro-expression (`slightly furrowed brow`, `trembling broken lip line`, `quiet warm smile`).

### 5. Asymmetric Panel Layout, Extreme Headroom & Bubble Language
- **Framed Panels vs. Borderless Cutout Hero**: in framed panels, characters stay **strictly clipped inside crisp black borders** (only speech bubbles/SFX may overlap borders). Optionally use one **Borderless Cutout Hero** floating cleanly on pure white space for an emotional peak.
- **Extreme negative-space headroom (50–70% empty space)**: on quiet, awkward, or nostalgic vertical panels, place figures in the bottom 30–40% and leave the upper 60–70% pure white or faint atmospheric particles.
- **Vary speech bubble shapes by tone**: tall vertical ovals (normal), jagged bursts (shout/shock), linked twin ovals (pause), thin rectangular boxes (narration), and tiny borderless handwritten asides (`Again?`, `Haaa...`, `drip`).

### 6. Strict 3D Spatial, Occluder & Mechanical Continuity
Before generating any 2+ panel sequence, lock a **Scene Anchor Block** (template in [manga-page-layout.md](references/manga-page-layout.md)):
1. **Character & Style Anchor**: locked reference image + verbatim style string.
2. **Boundary & 180-degree lock**: track which side of every door/wall/table each character occupies across panels (zero teleportation).
3. **Occluder & Track Continuity**: straight architectural lines passing behind a character (train tracks, platform edges, railings, horizons) must emerge on the other side along the exact same perspective vector—never spawn random fences or walls blocking a rail track or corridor.
4. **Handedness lock**: lock `LEFT` vs. `RIGHT` hand across wide shots, insert close-ups, and follow-up panels.
5. **Mechanical prop physics lock**: sliding doors stay flat in their track and slide sideways (never morph into hinged swinging or folding doors; handles move WITH the panel).

---

## Step-by-Step Workflow

1. **Plan & Block**: Write the **Scene Anchor Block** (3D Blocking, Handedness & Mechanics Table) and pick an asymmetric page template from [panel-layouts.svg](assets/panel-layouts.svg) / [manga-page-layout.md](references/manga-page-layout.md).
2. **Generate Panel-by-Panel**: For each panel, attach 1–2 visual reference images (style ref + character/prev-panel ref) and write a **compact 60–90 word positive-only prompt** (4–5 key visual anchors from [prompt-modifiers.md](references/prompt-modifiers.md)).
3. **Audit Each Panel**: Check against [qa-checklist.md](references/qa-checklist.md) and [ink-and-screentone.svg](assets/ink-and-screentone.svg).
4. **Targeted Repair**: Use localized inpainting for isolated eye/hand/prop errors; tighten the 3D Blocking or style reference if structural drift occurs.
5. **Assemble & Letter**: Composite panels onto the page grid with strict border clipping, add varied speech bubbles ([speech-bubbles.svg](assets/speech-bubbles.svg)) and bold hand-drawn SFX in post-production.
