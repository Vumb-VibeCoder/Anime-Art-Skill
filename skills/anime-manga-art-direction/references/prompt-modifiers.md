# Prompt Modifiers Reference (Anti-AI-Look)

Use these modular phrases to steer image generators away from sterile, mechanical AI anime/manga defaults and toward authentic serialized Japanese manga craft.

## 1. Expressive Non-Linear Japanese Manga Ink & Hard Edges (Counter: Mechanical Lines & AI Halo)
- **B&W Japanese Manga**: `authentic serialized Japanese manga page, expressive non-linear hand-inked G-pen and maru-pen strokes with fast wrist-flick tapering to needle points, slight angular breaks and tiny open contour gaps at hair and collar junctions, subtle pen overshoots and organic human imperfection, razor-sharp binary black ink edges with ZERO soft glow or white halo bleed, strong depth-based line weight hierarchy (bold foreground character contours, thin tapering inner folds, ultra-thin hairline background lines), generous pure white negative space`
- **Anime / Cel-Shaded Color**: `hand-drawn 2D anime keyframe, expressive slightly rough organic pencil/ink linework with tapered flicks and occasional open line gaps, matte cel-shading, grounded color palette, slight film grain`

## 2. Hard-Cut Visible Dot-Grid Screentone & Pure Black/White Hair (Counter: Smooth Gradient Tone)
- **Clothing & Shadows**: `flat visible black-dot halftone screentone sheets with razor-sharp hard-cut edges on cardigans, blazers, and cast shadows; solid pure black ink (beta) shadow wedges under collars and chins; zero smooth airbrushed grey gradients on clothing or hair, no dense cross-hatching`
- **Hair**: `light hair rendered pure white with crisp tapered black ink strand lines (no grey gradient); dark hair rendered solid pure black ink (beta) with sharp hand-drawn white highlight streaks`
- **Lighting Lock**: `single clear directional light source from [upper-left / far window / overhead], consistent cast shadows, no artificial rim-light glow`

## 3. Detail Budgeting, Emotional Deformation & Natural Joints (Counter: Too Perfect / Stiff Arms)
- **Hero / Serious Panel**: `high emotional focus, expressive tapered hair strands, watery tear puddles, delicate diagonal hand-drawn blush hatching under eyes, radial speed lines directing gaze to face`
- **Breather / Comedic / Reaction Panel**: `deliberately simplified drawing with elastic manga deformation, slightly wobbly expressive ink on panic, simplified deadpan or chibi-leaning facial expressions, background completely omitted to pure white, clean simplified clothing shapes`
- **Natural Joints & Fabric Tension**: `natural bent elbow with 2-3 sharp converging V-shaped fabric folds pinching at the inner crease, taut outer sleeve tension, relaxed wrist articulation emerging naturally from loose cuff, organically splayed expressive fingers`

## 4. Slightly Imperfect Proportions, Committed Gaze & Expressions (Counter: Wax Face / Vacant)
- **Human Imperfection & Proportions**: `slightly off-perfect natural body proportions, subtle anatomical asymmetry, relaxed slightly slouched posture, expressive gestural anatomy over mannequin perfection, authentic human silhouette`
- **Committed Gaze & Emotion**: `eyes locked onto a clear physical target ([looking straight out into hallway / glancing back at empty desks]), concrete micro-expression ([trembling broken lip line / slightly furrowed brow / parted lips mid-sigh]), matching eye catchlights aligned with light source`
- Avoid generic quality-spam tags like `masterpiece, ultra-detailed, 8k, hyper-detailed background, perfect anatomy, smooth shading, soft gradient, intricate cross-hatching, shiny skin, glowing aura`.

## 5. Asymmetric Page Layout & Strict Character Clipping (Counter: Panel Overflow & Stacked Boxes)
- **Page Composition**: `asymmetric Japanese manga page layout with varied panel sizes (dominant hero panel, smaller insert/breather panel, asymmetric split reaction panels), crisp black panel borders with ALL characters and limbs strictly clipped cleanly inside their panel frames (no characters poking outside borders), only bold hand-drawn SFX and speech bubbles may overlap borders`
- **Action / Moment**: `caught mid-motion, [fabric/hair/hand] moving with clear cause-and-effect momentum, consistent [LEFT/RIGHT] hand across cuts, physically accurate sliding-door track mechanics`
- **Space for Dialogue**: `composed with generous open white space for speech bubbles, no garbled text`

## 6. Negative Prompt / Constraints Block
Include or adapt these constraints when the generator supports negative prompts or explicit exclusions:
```text
avoid: smooth gradient grey shading on hair or clothing, soft airbrushed screentone, characters overflowing or poking outside panel borders, mechanical linear vector-smooth strokes, sterile overly perfect linework, stiff tubular arms without elbow-crease fabric folds, rigid mannequin wrists and hands, soft white halo or airbrush glow bleed around character outlines, blurred background-separation aura, uniform line thickness between foreground characters and background desks/windows, sliding door morphing into hinged swinging or folding door, left hand swapping into right hand in close-up insert, vacant wax-figure stare looking into empty mid-air, dense all-over cross-hatching, heavy Western comic hatching, over-rendered distant figures or wood grain clutter, equal-sized stacked rectangular panels, character teleporting across doorway or room sides, mutating door/window architecture between panels, mathematically perfect mannequin proportions, plastic glossy highlights, muddy grey gradient blur, mismatched eye catchlights, extra or fused fingers, floating hair strands, melted background props, nonsensical text or garbled letters
```
