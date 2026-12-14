# Prompt Modifiers Reference (Anti-AI-Look)

Use these modular phrases to steer image generators away from generic AI anime aesthetics (both overly plastic rendering AND heavy Western-style cross-hatched clutter) toward authentic serialized Japanese manga/anime craft.

## 1. Authentic Japanese Manga Linework, Hard Edges & White Space (Counter: AI Halo & Uniform Lines)
- **B&W Japanese Manga**: `authentic serialized Japanese manga page, razor-sharp binary black G-pen and maru-pen ink on matte paper with ZERO soft glow or white halo bleed around character contours, strong depth-based line weight hierarchy (bold foreground character contours, thin tapering inner folds, ultra-thin hairline background lines for desks/windows/chalkboard), subtle tiny pen overshoots at line intersections and slight organic hand imperfections, generous pure white negative space`
- **Anime / Cel-Shaded Color**: `hand-drawn 2D anime keyframe, slightly rough organic pencil/ink linework with subtle occasional stray strokes and open line gaps, matte cel-shading, grounded color palette, slight film grain`

## 2. Clean Screentone & Locked Lighting (Counter: Cross-Hatching Noise / Muddy Grey)
- **B&W Screentone**: `clean flat fine halftone screentone applied selectively to hair, dark garments, and crisp cast shadows; pure white unshaded skin and light areas; hard binary ink edges with no airbrush mist or background separation glow, no dense cross-hatching, no muddy grey gradients`
- **Lighting Lock**: `single clear directional light source from [upper-left / far window / overhead], consistent cast shadows, no artificial rim-light glow`

## 3. Detail Budgeting & Intentional Simplification (Counter: Over-Rendering)
- **Hero / Serious Panel**: `high emotional focus, detailed expressive eyes and flying hair strands, radial speed lines directing gaze to face`
- **Breather / Comedic / Reaction Panel**: `deliberately simplified drawing, minimal clean facial strokes (lightly chibi/caricatured for comedic timing), background completely omitted to pure white, simplified clothing shapes without excess wrinkle clutter`

## 4. Slightly Imperfect Proportions, Committed Gaze & Expressions (Counter: Wax Face / Vacant)
- **Human Imperfection & Proportions**: `slightly off-perfect natural body proportions, subtle anatomical asymmetry, relaxed slightly slouched posture, expressive gestural anatomy over mannequin perfection, authentic human silhouette`
- **Committed Gaze & Emotion**: `eyes locked onto a clear physical target ([looking straight out into hallway / glancing back at empty desks]), concrete micro-expression ([slightly furrowed brow / parted lips mid-sigh / quiet tension]), matching eye catchlights aligned with light source`
- Avoid generic quality-spam tags like `masterpiece, ultra-detailed, 8k, hyper-detailed background, perfect anatomy, intricate cross-hatching, shiny skin, glowing aura` (these trigger glossy AI plastic, soft halo glow, or cramped over-rendered hatching).

## 5. Asymmetric Page Layout & Panel Flow (Counter: Equal Stacked Boxes)
- **Page Composition**: `asymmetric Japanese manga page layout with varied panel sizes (large dominant hero panel, smaller insert/breather panel, subtle dynamic slanted borders, asymmetric split reaction panels), dynamic pacing, speech bubbles and bold hand-drawn SFX overlapping panel borders`
- **Action / Moment**: `caught mid-motion, [fabric/hair/hand] moving with clear cause-and-effect momentum, consistent [LEFT/RIGHT] hand across cuts, physically accurate sliding-door track mechanics`
- **Space for Dialogue**: `composed with generous open white space for speech bubbles, no garbled text`

## 6. Negative Prompt / Constraints Block
Include or adapt these constraints when the generator supports negative prompts or explicit exclusions:
```text
avoid: soft white halo or airbrush glow bleed around character outlines, blurred background-separation aura, feathered edge mask, uniform line thickness between foreground characters and background desks/windows, zero pen overshoots, sliding door morphing into hinged swinging or folding door, left hand swapping into right hand in close-up insert, vacant wax-figure stare looking into empty mid-air, dense all-over cross-hatching, heavy Western comic hatching, cramped noisy background lines, over-rendered distant figures or wood grain clutter, equal-sized stacked rectangular panels, character teleporting across doorway or room sides, mutating door/window architecture between panels, overly clean sterile vector ink, mathematically perfect mannequin proportions, airbrushed skin, plastic glossy highlights, muddy grey gradient blur, excessive random black halftone dots everywhere, symmetrical staring portrait, mismatched eye catchlights, extra or fused fingers, floating hair strands, melted background props, nonsensical text or garbled letters
```
