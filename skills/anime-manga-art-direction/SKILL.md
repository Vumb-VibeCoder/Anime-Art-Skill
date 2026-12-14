---
name: anime-manga-art-direction
description: Art direction, prompt engineering, and QA workflow for generating human-looking anime illustrations and manga comic pages with AI. Use whenever generating, prompting, refining, or reviewing anime/manga art, manga pages, webtoon panels, or sequential character scenes so the output avoids common AI tells (overly clean plastic rendering, heavy Western cross-hatching, over-rendered backgrounds, equal-sized stacked panels, 3D spatial teleportation, vacant eyes, and stiff illustration-like panels).
---

# Anime & Manga Art Direction (Anti-AI-Look Skill)

Use this skill whenever crafting prompts, directing image-generation tools, or reviewing generated anime/manga artwork and comic pages. Its goal is to replace generic "AI anime" defaults with authentic Japanese mangaka craft.

## Core Principles

AI image generators default to either hyper-polished plastic illustrations or heavily hatched, cramped, equal-sized boxes that break 3D logic. Real Japanese manga reads as human-made because of **clean visual hierarchy, deliberate simplification, generous white space, asymmetric pacing, and strict 3D cause-and-effect continuity**.

Apply these 6 rules on every generation:

### 1. Japanese Manga Linework, Hard Edges & Depth Hierarchy (Fix "AI Halo" & "Uniform Lines")
- **Enforce depth-based line weight hierarchy**: foreground character outer contours must be noticeably bolder (2–3× thicker G-pen ink) than inner clothing folds (medium-thin tapering ink) and background architecture like desks, chalkboards, or windows (ultra-thin hairline maru-pen ink or omitted).
- **Hard binary ink edges — ZERO AI Halo / Glow Bleed**: real G-pen ink on paper has razor-sharp binary edges. Never allow a soft white glow, airbrush mist, or feathered gradient halo around shoulders, bags, or hair to separate the character from the background. Separate foreground from background using **line weight contrast** or clean unshaded white space—never soft blur.
- **Keep human stray strokes subtle, NOT noisy**: allow tiny pen overshoots at corners, slight natural hand wobble, or small open contour gaps—never cover walls, floors, or uniforms in dense Western-style cross-hatching or messy pencil scribbles.
- **Prioritize generous pure white space**: real Japanese manga breathes. Leave clean white areas and drop unnecessary backgrounds completely on emotional or comedic reaction panels so characters pop immediately.
- **Ban plastic/airbrushed shine**: avoid glossy, hyper-reflective skin, hair, and fabric unless explicitly wet, metallic, or latex.

### 2. Clean Screentone & Locked Lighting (Fix "Noisy Dots / Muddy Grey")
- **Use flat, fine halftone screentone cleanly**: apply uniform fine grey halftone fills selectively to hair, dark clothing, and clean cast shadows—not chaotic black dot noise or dense cross-hatching across every surface.
- **Never mix soft airbrushed grey gradients into crisp B&W manga** unless intentional; muddy grey blurs immediately betray AI.
- **Lock one clear light source**: explicitly state light direction (e.g., `single directional sunlight from upper-left window`) so shadows, rim light, and eye catchlights agree across the entire panel.

### 3. Detail Budgeting & Intentional Simplification (Fix "Over-Rendering")
Real mangaka never render every panel at 100% detail. Allocate detail strictly by emotional weight:
- **Hero / Emotional Climax Panel (High Detail)**: invest detail in flying hair strands, tear highlights, blush, eye expression, and radial speed lines.
- **Standard Action / Dialogue Panel (Medium Detail)**: clean character silhouettes and only the essential background landmarks needed to orient the reader.
- **Breather / Comedic / Distant Panel (Low Detail — Deliberately Simplified)**: drop background clutter to pure white or simple effect lines, reduce clothing folds to clean shapes, and allow simplified or lightly chibi/caricatured facial expressions to control pacing and humor. Never cram wood grain, every chair leg, and every shirt wrinkle into minor or distant panels.

### 4. Imperfect Proportions, Committed Gaze & Micro-Details (Fix "Wax Face / Vacant / Melted")
- **Keep body proportions slightly off-perfect**: avoid idealized, symmetrical, mannequin-like AI bodies. Give characters subtle, believable human quirks—slightly uneven shoulders or posture, relaxed slouching, subtle facial asymmetry, or expressive gestural exaggeration that favors energy over textbook perfection.
- **Lock an explicit gaze vector & facial commitment**: never let a character stare blankly into mid-air with a wax-like face. Always state the exact physical target of their eyes (`eyes focused directly into the hallway ahead` or `head turned back glancing at the empty desks`) plus a concrete micro-expression (`slightly knitted brow`, `parted lips mid-sigh`, `tensed jaw`).
- **Keep catchlights consistent**: both eyes must share the same light direction and matching catchlight logic.
- **Simplify small accessories**: avoid prompting complex filigree, intricate lace, tiny text, or crowded jewelry that melts into artifacts.

### 5. Asymmetric Panel Layout & Visual Storytelling (Fix "Equal-Sized Stacked Boxes")
- **Never stack equal-sized rectangular panels**: vary panel sizes and shapes (including subtle dynamic slants, tight insert shots, and asymmetric splits) to control reading rhythm—e.g., one dominant hero panel (~40–50% of the page), a smaller breather/insert panel, and asymmetric split reaction panels. See [manga-page-layout.md](references/manga-page-layout.md).
- **Prompt a verb, not a pose**: every panel must capture a *moment mid-action* (turning away, wiping a tear, flinching, reaching) rather than a character standing still facing the camera.
- **Allow border-breaking energy**: on high-impact or comedic beats, let speech bubbles, bold hand-drawn SFX (`HUH!?!`, `SOB`, `FWIP`), or part of a character's silhouette overlap/break the panel border.
- **Direct the camera & leave lettering room**: specify shot type (`wide establishing`, `tight reaction close-up`, `asymmetric split`), keep `eye level` consistent within a scene, and leave open white space for speech bubbles (or letter text in post-production so typography is crisp and bubble tails point to the active speaker with mouth open).

### 6. Strict 3D Spatial, Mechanical & Handedness Continuity (Fix "Teleportation & Broken Physics")
Before generating any 2+ panel sequence, write and lock a **Scene Anchor Block** (detailed template in [manga-page-layout.md](references/manga-page-layout.md)):
1. **Character Anchor**: fixed silhouette, hair shape, outfit, and reference image(s).
2. **Style Anchor**: one locked style string copied verbatim into every panel prompt.
3. **3D Blocking, Mechanical Physics & Handedness Anchor**:
   - **Boundary & 180-degree lock**: explicitly track which side of every boundary (inside vs. outside a door, left vs. right of a table) each character occupies across panels. A character standing *inside* a room opening a door cannot teleport to walking *in from the hallway* in the next panel.
   - **Handedness lock**: explicitly state which hand (`LEFT hand` vs. `RIGHT hand`) performs an action across the wide shot, insert close-up, and follow-up panel—never let a left hand swap into a right hand in a close-up insert.
   - **Mechanical prop physics lock**: explicitly describe how moving objects operate mechanically and lock their exact structure (e.g., `two-panel opaque wooden sliding door that stays flat inside its wall track and slides straight sideways—NEVER swings outward on hinges, NEVER folds; the recessed handle moves WITH the sliding door panel`).

---

## Step-by-Step Workflow

1. **Plan the Page & 3D Blocking**: Draft the **Scene Anchor Block** (Character + Style + 3D Floor Plan & per-panel character positions/motion cause-and-effect). Consult [manga-page-layout.md](references/manga-page-layout.md).
2. **Assign Panel Weights & Detail Tiers**: Choose an asymmetric panel layout (never equal stacked boxes) and assign each panel a detail tier (`High / Hero`, `Medium / Standard`, or `Low / Simplified-Breather`).
3. **Build the Prompt**: Combine `[Asymmetric Panel Role & Detail Tier] + [Camera & 3D Position] + [Active Verb & Expression] + [Japanese Manga Linework / Clean Screentone / White Space Rules] + [Negative Constraints]`. Consult [prompt-modifiers.md](references/prompt-modifiers.md).
4. **Generate & Audit**: Inspect every panel against [qa-checklist.md](references/qa-checklist.md), checking especially for 3D teleportation, door/room mutations, excessive cross-hatching, and over-rendered minor panels.
5. **Targeted Fix**: Prefer localized inpainting or lettering edits for minor flaws (eyes, hands, typos); tighten the 3D Blocking or Detail Tier and regenerate if spatial logic, layout pacing, or style drifted.
