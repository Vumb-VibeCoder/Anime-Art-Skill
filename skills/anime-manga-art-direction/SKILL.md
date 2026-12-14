---
name: anime-manga-art-direction
description: Art direction, prompt engineering, and QA workflow for generating human-looking anime illustrations and manga comic pages with AI. Use whenever generating, prompting, refining, or reviewing anime/manga art, manga pages, webtoon panels, or sequential character scenes so the output avoids common AI tells (mechanical linear strokes, smooth gradient screentones, awkward panel overflow, cramped zero-headroom framing, over-rendered crowds, stiff joints/fabric, AI halo bleed, and 3D spatial/mechanical errors).
---

# Anime & Manga Art Direction (Anti-AI-Look Skill)

Use this skill whenever crafting prompts, directing image-generation tools, or reviewing generated anime/manga artwork and comic pages. Its goal is to replace generic, sterile "AI anime" defaults with authentic serialized Japanese mangaka craft.

## Core Principles

AI image generators default to mathematically smooth linear curves, gradient-shaded clothes/hair, over-stuffed frames with zero breathing room, and rigid mannequin joints. Real Japanese manga feels alive because of **expressive non-linear hand-inked strokes, hard-cut visible dot-grid screentones, dramatic negative-space headroom, tonal whiplash between comedy and emotion, crowd detail falloff, and strict 3D physical continuity**.

Apply these 6 rules on every generation:

### 1. Expressive Non-Linear Ink, Hard Edges & Depth Hierarchy (Fix "Mechanical Lines" & "AI Halo")
- **Ban mechanical, CAD-smooth linear curves**: real mangaka draw with fast wrist flicks—strokes are **slightly angular, segmented, and emotionally responsive**, tapering to sharp needle points with tiny natural pen overshoots, occasional micro-gaps at hair/collar junctions, and slight hand tremor on tense beats.
- **Enforce depth-based line weight hierarchy**: foreground character outer contours are noticeably bolder (2–3× thicker G-pen ink) than inner clothing folds (medium-thin tapering ink) and background architecture like desks, chalkboards, or windows (ultra-thin hairline maru-pen ink or omitted).
- **Hard binary ink edges — ZERO AI Halo / Glow Bleed**: real G-pen ink on paper has razor-sharp binary edges. Never allow a soft white glow, airbrush mist, or feathered gradient halo around shoulders, bags, or hair to separate the character from the background.
- **Use comic motion lines, never digital motion blur**: show waving hands or quick movement via crisp repeated hand-inked arm/hand contours and 2–3 tiny curved motion arcs—never Photoshop-style Gaussian blur.
- **Prioritize generous pure white space & ban plastic shine**: never cover walls, floors, or uniforms in dense Western-style cross-hatching or glossy airbrushed highlights.

### 2. Hard-Cut Visible Screentone & Pure Black/White Hair (Fix "Smooth Gradient Tone")
- **Use flat, visible dot-grid halftone sheets with razor-sharp cut edges**: clothing (cardigans, blazers, skirts, ribbons) must use **flat, crisp, visible black-dot screentone** with hard-cut boundaries—NEVER smooth airbrushed grey gradients that blend softly across fabric.
- **Pure black ink (`beta`) & crisp white for hair, deep shadows, and dark knits**:
  - Light hair = **pure white** with expressive black ink strand lines (zero grey gradient shading).
  - Dark hair = **solid pure black ink (`beta`)** with sharp hand-drawn white highlight streaks.
  - Dark knit scarves/sweaters = **solid black ink with tiny hand-stippled white dots/scratches** for texture (never photorealistic knit rendering).
  - Shadows under collars, lapels, and chins = **crisp solid black ink wedges** or hard-edged darker flat tone.
- **Lock one clear light source**: explicitly state light direction so shadows, rim light, and eye catchlights agree across the entire panel.

### 3. Detail Budgeting, Tonal Whiplash & Crowd Falloff (Fix "Over-Rendering & Stiff Arms")
Real mangaka never render every panel or every person at 100% rigid realism:
- **Tonal & Detail Whiplash Pacing**: deliberately contrast **low-detail / chibi-deformed comedic panels** (`> <` eyes, wobbly panic lines, deadpan `T T` faces, blank white backgrounds) right next to **sudden high-detail emotional close-ups** (delicate eyelashes, flying tapered hair strands, warm quiet expressions) on the same page so emotional beats land with maximum impact.
- **Crowd & Depth Detail Falloff**: render only the primary foreground character at full detail. Midground figures get simpler faces and lighter ink; far background people or distant reaction figures drop to **ultra-simplified minimal-stroke or faceless silhouettes**—never render distant crowd faces with full detailed anime eyes.
- **Natural joint articulation & fabric tension**: whenever an arm bends at the elbow, reaches, or pulls fabric, show **2–3 converging V-shaped / Y-shaped tension folds** bunching at the inner elbow and armpit, taut outer fabric lines, relaxed wrist-to-cuff gaps, and organically splayed fingers—never stiff tubular arms.

### 4. Organic Facial & Body Micro-Skew, Committed Gaze & Micro-Details (Fix "Mirror-Symmetric / Wax Face")
- **Embrace subtle hand-drawn skew in facial features (eyes, nose, mouth, jawline)**: real hand-drawn manga faces are never mathematically mirrored. Allow natural micro-asymmetry—slightly uneven eye sizes or subtle tilt following perspective, a slightly off-center nose dash/dot, a mouth pulled subtly higher on one side during a pout/smirk/flinch, and an organically imperfect jawline/cheek curve rather than a sterile symmetric oval.
- **Keep body proportions slightly skewed and gestural**: avoid idealized, symmetrical, 3D-rigged mannequin bodies. Favor subtle human skew—uneven shoulder heights/widths, asymmetric neck-and-collarbone lean, slight gestural stretching or compression of limbs in motion, and relaxed slouched weight shifts over textbook anatomical perfection.
- **Lock an explicit gaze vector & facial commitment**: never let a character stare blankly into mid-air. Always state the exact physical target of their eyes plus a concrete micro-expression (`slightly furrowed brow`, `trembling broken lip line`, `quiet warm smile`, `parted lips mid-sigh`).
- **Keep catchlights consistent** with the single light source and **simplify tiny accessories** prone to melting.

### 5. Asymmetric Panel Layout, Extreme Headroom & Bubble Language (Fix "Cramped Boxes & Overflow")
- **Distinguish Framed Panels vs. Borderless Cutout Hero Panels**:
  - **Framed Panels (default)**: ALL characters, heads, limbs, and clothing stay **strictly clipped inside crisp black borders**—never accidentally poking outside panel frames. Only speech bubbles or bold hand-drawn SFX may overlap borders.
  - **Borderless Cutout Hero Panel (optional emotional peak)**: instead of awkwardly poking out of a box, draw a single focal character with **no panel border at all**, floating cleanly on pure white space (optionally overlapping a corner of a smaller framed panel behind them).
- **Use extreme negative-space headroom (50–70% empty space) for silence & mood**: in quiet, awkward, or nostalgic vertical panels, place characters in the **bottom 30–40%** of the frame and leave the upper 60–70% as pure white space or faint atmospheric particles/dots holding sparse narration or silent ellipses (`......`).
- **Vary speech bubble shapes by vocal tone**: tall vertical ovals for normal dialogue, jagged/spiky or thick angled polygons for shouting/shock, crisp thin rectangular boxes for narration/internal monologue, linked twin ovals for pauses, and tiny borderless handwritten asides (`Again?`, `Haaa...`, `drip`) floating in white space.
- **Never stack equal-sized rectangular panels** and always **prompt an active verb, not a static pose**. See [manga-page-layout.md](references/manga-page-layout.md).

### 6. Strict 3D Spatial, Mechanical & Handedness Continuity (Fix "Teleportation & Broken Physics")
Before generating any 2+ panel sequence, write and lock a **Scene Anchor Block** (template in [manga-page-layout.md](references/manga-page-layout.md)):
1. **Character Anchor**: fixed silhouette, hair shape, outfit, and reference image(s).
2. **Style Anchor**: one locked style string copied verbatim into every panel prompt.
3. **3D Blocking, Mechanical Physics & Handedness Anchor**:
   - **Boundary & 180-degree lock**: track which side of every boundary (inside vs. outside a door, left vs. right of a table) each character occupies across panels.
   - **Handedness lock**: lock which hand (`LEFT` vs. `RIGHT`) performs an action across wide shots, insert close-ups, and follow-up panels.
   - **Mechanical prop physics lock**: explicitly state how moving objects operate mechanically (e.g., `two-panel opaque wooden sliding door stays flat inside its wall track and slides straight sideways—NEVER swings outward on hinges, NEVER folds; recessed handle moves WITH the sliding door panel`).

---

## Step-by-Step Workflow

1. **Plan the Page & 3D Blocking**: Draft the **Scene Anchor Block** (Character + Style + 3D Blocking, Handedness & Mechanics Table). Consult [manga-page-layout.md](references/manga-page-layout.md).
2. **Assign Panel Architecture, Headroom & Detail Tiers**: Choose an asymmetric layout (framed vs. optional borderless cutout hero, plus extreme-headroom silence panels if needed) and assign tonal/detail whiplash tiers (`High / Hero`, `Medium / Standard`, or `Low / Simplified-Chibi`).
3. **Build the Prompt**: Combine `[Panel Role, Clipping/Cutout & Headroom] + [Camera, 3D Position & Handedness] + [Active Verb, Joint/Fabric Tension & Committed Gaze] + [Expressive Non-Linear Ink / Hard-Cut Dot Screentone / Crowd Falloff] + [Negative Constraints]`. Consult [prompt-modifiers.md](references/prompt-modifiers.md).
4. **Generate & Audit**: Inspect every panel against [qa-checklist.md](references/qa-checklist.md), checking for gradient screentones, mechanical lines, stiff wrists/elbows, over-rendered crowds, cramped headroom, awkward panel overflow, AI halos, and 3D/mechanical errors.
5. **Targeted Fix**: Prefer localized inpainting or lettering edits for minor flaws; tighten the 3D Blocking, Line/Tone rules, or Panel Clipping and regenerate if structural issues persist.
