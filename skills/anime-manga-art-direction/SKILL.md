---
name: anime-manga-art-direction
description: Art direction, prompt engineering, and QA workflow for generating human-looking anime illustrations and manga comic pages with AI. Use whenever generating, prompting, refining, or reviewing anime/manga art, manga pages, webtoon panels, or sequential character scenes so the output avoids common AI tells (mechanical linear strokes, smooth gradient screentones, characters accidentally breaking panel borders, stiff joints/fabric, AI halo bleed, heavy cross-hatching, over-rendering, and 3D spatial/mechanical errors).
---

# Anime & Manga Art Direction (Anti-AI-Look Skill)

Use this skill whenever crafting prompts, directing image-generation tools, or reviewing generated anime/manga artwork and comic pages. Its goal is to replace generic, sterile "AI anime" defaults with authentic serialized Japanese mangaka craft.

## Core Principles

AI image generators default to mathematically smooth linear curves, gradient-shaded clothes/hair, stiff mannequin joints, and characters awkwardly spilling out of frames. Real Japanese manga feels alive because of **expressive non-linear hand-inked strokes, hard-cut visible dot-grid screentones, natural joint/fabric tension, strict panel clipping, emotional deformation, and 3D physical continuity**.

Apply these 6 rules on every generation:

### 1. Expressive Non-Linear Ink, Hard Edges & Depth Hierarchy (Fix "Mechanical Lines" & "AI Halo")
- **Ban mechanical, CAD-smooth linear curves**: real mangaka draw with fast wrist flicks—strokes are **slightly angular, segmented, and emotionally responsive**, tapering to sharp needle points with tiny natural pen overshoots, occasional micro-gaps at hair/collar junctions, and slight hand tremor on tense beats.
- **Enforce depth-based line weight hierarchy**: foreground character outer contours are noticeably bolder (2–3× thicker G-pen ink) than inner clothing folds (medium-thin tapering ink) and background architecture like desks, chalkboards, or windows (ultra-thin hairline maru-pen ink or omitted).
- **Hard binary ink edges — ZERO AI Halo / Glow Bleed**: real G-pen ink on paper has razor-sharp binary edges. Never allow a soft white glow, airbrush mist, or feathered gradient halo around shoulders, bags, or hair to separate the character from the background.
- **Prioritize generous pure white space**: never cover walls, floors, or uniforms in dense Western-style cross-hatching or messy pencil scribbles. Drop unnecessary backgrounds completely to pure white on reaction/comedic panels.
- **Ban plastic/airbrushed shine**: avoid glossy, hyper-reflective skin, hair, and fabric unless explicitly wet, metallic, or latex.

### 2. Hard-Cut Visible Screentone & Pure Black/White Hair (Fix "Smooth Gradient Tone")
- **Use flat, visible dot-grid halftone sheets with razor-sharp cut edges**: clothing (cardigans, blazers, skirts, ribbons) must use **flat, crisp, visible black-dot screentone** with hard-cut boundaries—NEVER smooth airbrushed grey gradients that blend softly across fabric.
- **Pure black ink (`beta`) & crisp white for hair and deep shadows**:
  - Light hair = **pure white** with expressive black ink strand lines (zero grey gradient shading).
  - Dark hair = **solid pure black ink (`beta`)** with sharp hand-drawn white highlight streaks.
  - Shadows under collars, lapels, and chins = **crisp solid black ink wedges** or hard-edged darker flat tone—never soft gradient airbrushing.
- **Lock one clear light source**: explicitly state light direction (e.g., `single directional sunlight from upper-left window`) so shadows, rim light, and eye catchlights agree across the entire panel.

### 3. Detail Budgeting, Emotional Deformation & Natural Joints (Fix "Too Perfect / Stiff Arms")
Real mangaka never render every panel at 100% rigid realism. Allocate detail and elasticity by emotional beat:
- **Hero / Emotional Climax Panel (High Detail)**: invest detail in flying tapered hair strands, watery tear puddles, delicate diagonal blush hatching, and radial focus lines.
- **Standard Action / Dialogue Panel (Medium Detail)**: clean character silhouettes and only 1–2 essential background landmarks.
- **Breather / Comedic / Distant Panel (Low Detail & Elastic Deformation)**: drop background to pure white, simplify clothing folds, and allow **expressive manga deformation** (shaky wobbly outlines when panicked, simplified deadpan dot/`T T` eyes or chibi-leaning reactions, pitch-black anger faces, and small handwritten margin asides floating in white space).
- **Natural joint articulation & fabric tension**: whenever an arm bends at the elbow, reaches, or pulls fabric, show **2–3 converging V-shaped / Y-shaped tension folds** bunching at the inner elbow and armpit, taut outer fabric lines, relaxed wrist-to-cuff gaps, and organically splayed fingers—never stiff tubular arms or mannequin hands.

### 4. Imperfect Proportions, Committed Gaze & Micro-Details (Fix "Wax Face / Vacant / Melted")
- **Keep body proportions slightly off-perfect**: avoid idealized, symmetrical, mannequin-like AI bodies. Favor subtle human quirks—slightly uneven shoulders, relaxed slouching, subtle facial asymmetry, and expressive gestural energy over textbook perfection.
- **Lock an explicit gaze vector & facial commitment**: never let a character stare blankly into mid-air. Always state the exact physical target of their eyes (`eyes focused directly into the hallway ahead` or `glancing sideways at the other character`) plus a concrete micro-expression (`slightly furrowed brow`, `trembling broken lip line`, `parted lips mid-sigh`).
- **Keep catchlights consistent** with the single light source and **simplify tiny accessories** prone to melting.

### 5. Asymmetric Panel Layout & Strict Character Clipping (Fix "Panel Overflow" & "Stacked Boxes")
- **Keep characters strictly clipped inside crisp panel borders**: by default, all characters, limbs, hair, and clothing MUST stay cleanly contained inside sharp black rectangular or subtly slanted panel borders—do **NOT** let characters randomly poke or overflow outside their panel frames. (Only an intentional full-bleed hero panel may extend to the outer page edge.)
- **Only SFX & speech bubbles may cross borders**: on high-impact or comedic beats, bold hand-drawn SFX (`HUH!?!`, `SOB`, `FWIP`) or speech bubbles may overlap panel borders/gutters to carry sound energy across the page.
- **Never stack equal-sized rectangular panels**: vary panel sizes and shapes (dominant hero panel, small insert/breather panel, asymmetric split reaction panels) to control pacing. See [manga-page-layout.md](references/manga-page-layout.md).
- **Prompt a verb, not a pose**: every panel must capture a *moment mid-action* with consistent `eye level` and generous open white space for crisp post-production lettering.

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
2. **Assign Panel Weights, Clipping & Detail Tiers**: Choose an asymmetric panel layout with **strict character clipping inside borders**, and assign each panel a detail tier (`High / Hero`, `Medium / Standard`, or `Low / Simplified-Deformed`).
3. **Build the Prompt**: Combine `[Panel Role, Clipping & Detail Tier] + [Camera, 3D Position & Handedness] + [Active Verb, Joint/Fabric Tension & Committed Gaze] + [Expressive Non-Linear Ink / Hard-Cut Dot Screentone / White Space Rules] + [Negative Constraints]`. Consult [prompt-modifiers.md](references/prompt-modifiers.md).
4. **Generate & Audit**: Inspect every panel against [qa-checklist.md](references/qa-checklist.md), checking for gradient screentones, mechanical lines, stiff wrists/elbows, characters overflowing panel borders, AI halos, and 3D/mechanical errors.
5. **Targeted Fix**: Prefer localized inpainting or lettering edits for minor flaws; tighten the 3D Blocking, Line/Tone rules, or Panel Clipping and regenerate if structural issues persist.
