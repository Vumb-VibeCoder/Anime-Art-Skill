# Prompt Modifiers Reference (Anti-AI-Look)

Use these modular phrases to steer image generators away from generic AI anime aesthetics (both overly plastic rendering AND heavy Western-style cross-hatched clutter) toward authentic serialized Japanese manga/anime craft.

## 1. Authentic Japanese Manga Linework & White Space (Counter: Plastic & Heavy Hatching)
- **B&W Japanese Manga**: `authentic serialized Japanese manga page, crisp fine G-pen and maru-pen ink linework, clear separation between primary character lines and light secondary lines, variable line weight (thicker on shadow contours, thinner on lit edges), subtle tiny pen overshoots at corners and slight organic hand imperfections, generous pure white negative space, clean open readability`
- **Anime / Cel-Shaded Color**: `hand-drawn 2D anime keyframe, slightly rough organic pencil/ink linework with subtle occasional stray strokes and open line gaps, matte cel-shading, grounded color palette, slight film grain`

## 2. Clean Screentone & Locked Lighting (Counter: Cross-Hatching Noise / Muddy Grey)
- **B&W Screentone**: `clean flat fine halftone screentone applied selectively to hair, dark garments, and crisp cast shadows; pure white unshaded skin and light areas; no dense cross-hatching, no muddy grey airbrush gradients`
- **Lighting Lock**: `single clear directional light source from [upper-left / far window / overhead], consistent cast shadows, no artificial rim-light glow`

## 3. Detail Budgeting & Intentional Simplification (Counter: Over-Rendering)
- **Hero / Serious Panel**: `high emotional focus, detailed expressive eyes and flying hair strands, radial speed lines directing gaze to face`
- **Breather / Comedic / Reaction Panel**: `deliberately simplified drawing, minimal clean facial strokes (lightly chibi/caricatured for comedic timing), background completely omitted to pure white, simplified clothing shapes without excess wrinkle clutter`

## 4. Slightly Imperfect Proportions, Expressions & Eyes (Counter: Too Perfect / Vacant)
- **Human Imperfection & Proportions**: `slightly off-perfect natural body proportions, subtle anatomical asymmetry, relaxed slightly slouched posture, expressive gestural anatomy over mannequin perfection, authentic human silhouette`
- **Gaze & Emotion**: `mid-sentence with mouth slightly open, glancing toward [object/character], asymmetric natural expression, matching eye catchlights aligned with light source`
- Avoid generic quality-spam tags like `masterpiece, ultra-detailed, 8k, hyper-detailed background, perfect anatomy, intricate cross-hatching, shiny skin, glowing aura` (these trigger either glossy AI plastic or cramped over-rendered hatching).

## 5. Asymmetric Page Layout & Panel Flow (Counter: Equal Stacked Boxes)
- **Page Composition**: `asymmetric Japanese manga page layout with varied panel sizes (large dominant hero panel, smaller breather panel, asymmetric split reaction panels), dynamic pacing, speech bubbles and bold hand-drawn SFX overlapping panel borders`
- **Action / Moment**: `caught mid-motion, [fabric/hair/hand] moving with clear cause-and-effect momentum, subtle speed lines only along motion path`
- **Space for Dialogue**: `composed with generous open white space for speech bubbles, no garbled text`

## 6. Negative Prompt / Constraints Block
Include or adapt these constraints when the generator supports negative prompts or explicit exclusions:
```text
avoid: dense all-over cross-hatching, heavy Western comic hatching, cramped noisy background lines, over-rendered distant figures or wood grain clutter, equal-sized stacked rectangular panels, uniform repetitive grid layout, character teleporting across doorway or room sides, mutating door/window architecture between panels, overly clean sterile vector ink, mathematically perfect mannequin proportions, airbrushed skin, plastic glossy highlights, muddy grey gradient blur, uniform line weight, excessive random black halftone dots everywhere, symmetrical staring portrait, stiff mannequin pose, mismatched eye catchlights, extra or fused fingers, floating hair strands, melted background props, nonsensical text or garbled letters
```
