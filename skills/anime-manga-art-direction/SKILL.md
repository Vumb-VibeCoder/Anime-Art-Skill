---
name: anime-manga-art-direction
description: Art direction, prompt engineering, and QA workflow for generating human-looking anime illustrations and manga comic panels with AI. Use whenever generating, prompting, refining, or reviewing anime/manga art, manga pages, webtoon panels, or sequential character scenes so the output avoids common AI tells (overly clean plastic rendering, uniform line weight, mechanical black-dot screentones, vacant eyes, spatial drift, and stiff illustration-like panels).
---

# Anime & Manga Art Direction (Anti-AI-Look Skill)

Use this skill whenever crafting prompts, directing image-generation tools, or reviewing generated anime/manga artwork and comic panels. Its goal is to replace generic "AI anime" defaults with intentional mangaka craft.

## Core Principles

AI image generators default to hyper-polished, symmetrical, static illustrations. Real manga and anime read as human-made because of **controlled imperfection, visual hierarchy, narrative momentum, and continuity**.

Apply these 5 rules on every generation:

### 1. Linework, Stray Strokes & Surface Texture (Fix "Too Clean / Plastic")
- **Demand variable line weight**: thick ink lines on shadow sides and foreground contours; thin, broken, or tapering lines on lit sides and background details.
- **Keep deliberate stray & overshoot lines**: include subtle human pen overshoots at line intersections, loose sketching/construction marks, broken contour edges, and faint pencil underdrawing or stray ink flicks so the art feels hand-drawn rather than vector-sterile.
- **Embrace controlled imperfection**: avoid hyper-polished, mathematically spotless finishes; slight wobble in long lines, uneven hatching spacing, and natural paper grain sell human craft.
- **Ban plastic/airbrushed shine**: avoid glossy, hyper-reflective skin, hair, and fabric unless the material is explicitly wet, metallic, or latex. Prefer matte cel-shading or crisp black-and-white ink with clear light/dark shapes.

### 2. Shading, Screentones & Lighting (Fix "Mechanical Black Dots")
- **Use screentone with hierarchy, not noise**: specify *where* and *why* tones appear (e.g., light 10–20% halftone for skin/clothing midtones, denser 40–60% tone or solid black ink fills for cast shadows and mood), leaving clean white breathing room.
- **Never mix soft airbrushed grey gradients into crisp B&W manga** unless intentional; muddy grey blurs immediately betray AI.
- **Lock one clear light source**: explicitly state light direction (e.g., `single directional sunlight from upper-left window`) so shadows, rim light, and eye catchlights agree across the entire panel.

### 3. Imperfect Proportions, Eyes & Micro-Details (Fix "Too Perfect / Vacant / Melted")
- **Keep body proportions slightly off-perfect**: avoid idealized, symmetrical, mannequin-like AI bodies. Give characters subtle, believable human quirks—slightly uneven shoulders or posture, lanky or stocky limbs, slightly asymmetrical facial features, slouching weight distribution, or expressive gestural exaggeration that favors energy over textbook perfection.
- **Intentional expression over symmetry**: describe *where* the character is looking and the micro-emotion (`eyes narrowed in suspicion, glancing sideways at the door`) rather than generic tags like `detailed eyes, masterpiece`.
- **Keep catchlights consistent**: both eyes must share the same light direction and matching catchlight logic.
- **Simplify small accessories**: avoid prompting complex filigree, intricate lace, tiny text, or crowded jewelry that melts into artifacts.

### 4. Panel Composition & Visual Storytelling (Panel ≠ Poster)
- **Prompt a verb, not a pose**: every comic panel must capture a *moment mid-action* (reaching, turning mid-sentence, wind blowing a page, rain splashing) rather than a character standing still facing the camera.
- **Direct the camera**: specify shot type and angle (`wide establishing shot`, `over-the-shoulder reverse shot`, `low-angle dramatic close-up`) and maintain a consistent `eye level` within the same scene.
- **Design for reading flow & gutters**: keep 3–5 panels per page max when generating multi-panel layouts, vary panel sizes for pacing (small panels = fast beat, large/bleed panel = impact), and leave deliberate negative space for speech bubbles.
- **Handle text outside the image model when possible**: prompt clean empty speech bubbles or open negative space, then letter dialogue and SFX in post-production so typography is crisp and bubble tails point to the active speaker (with mouth open).

### 5. Multi-Panel Continuity (Fix Character & Room Drift)
Before generating a sequence of 2+ panels, define and reuse a **Scene Anchor Block**:
1. **Character Anchor**: fixed silhouette/shape language, hair silhouette, outfit details, and reference image(s). Never rewrite character traits differently across panels.
2. **Style Anchor**: one locked style string copied verbatim into every prompt (e.g., `traditional B&W Japanese manga ink, G-pen variable line weight, selective halftone screentone, crisp paper grain`).
3. **Floor Plan Anchor**: list fixed room landmarks (`window on back wall, bookshelf on left wall, door on right wall, low table in center`) and derive each panel's background from the camera's position in that floor plan.

---

## Step-by-Step Workflow

1. **Clarify the beat**: Write one sentence with an active verb describing what happens in the panel. If you cover the dialogue and nothing is happening visually, revise the beat.
2. **Lock Anchors**: Set the Character, Style, and Floor Plan anchors (reuse verbatim for multi-panel scenes).
3. **Build the Prompt**: Combine `[Shot & Camera] + [Active Moment & Expression] + [Linework/Tone/Lighting Rules] + [Negative Constraints]`. Consult [prompt-modifiers.md](references/prompt-modifiers.md) for tested positive/negative tokens.
4. **Generate & Audit**: Inspect the output against [qa-checklist.md](references/qa-checklist.md).
5. **Targeted Fix**: Prefer localized inpainting or lettering edits over regenerating the whole page when only eyes, hands, bubbles, or a single background prop failed.
