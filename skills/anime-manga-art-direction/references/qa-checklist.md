# Post-Generation QA Checklist

Run this audit on every generated manga page or anime frame before accepting it.

## A. Linework, Screentone & White Space
- [ ] **Authentic Japanese manga ink (NOT heavy Western cross-hatching)**: crisp, decisive primary character lines with light/omitted secondary lines; walls, desks, and clothes are NOT covered in dense cross-hatching or messy pencil scribbles.
- [ ] **Generous pure white space**: page feels airy and readable; unnecessary backgrounds on reaction/comedic panels are dropped to pure white.
- [ ] **Subtle organic human marks**: natural variable line weight with tiny pen overshoots or slight hand imperfection—neither sterile vector perfection nor messy noise.
- [ ] **Clean flat halftone screentone**: fine, intentional halftone fills on hair/jackets/cast shadows; no muddy grey airbrush gradients or noisy black dots dumped everywhere.
- [ ] **No plastic/airbrushed sheen** and **single light source holds** across highlights, cast shadows, and eye reflections.

## B. Detail Budgeting & Simplification
- [ ] **Detail matches emotional weight**: high detail is reserved for the hero/serious panel; minor, distant, or comedic panels are deliberately simplified (minimal clothing folds, no obsessive wood-grain/chair-leg clutter, simplified or chibi-leaning expressions when appropriate).

## C. Proportions, Anatomy, Eyes & Details
- [ ] **Natural, slightly off-perfect proportions**: body and face feel human, gestural, and subtly asymmetric rather than a mathematically perfect mannequin.
- [ ] **Eyes match and feel alive**: catchlights align with the light source; pupils look at the same target; expression matches the scene beat (not staring blankly at camera).
- [ ] **Hands & limbs**: correct finger count, natural joint angles, objects actually gripped rather than fused into fingers.
- [ ] **Continuity of lines & accessories**: straight edges don't kink behind occluders; hair strands connect logically to the scalp; earrings/buttons/patterns stay consistent.

## D. 3D Spatial & Physical Cause-and-Effect Continuity (Multi-Panel)
- [ ] **Zero spatial teleportation**: characters stay on the logically correct side of doors, walls, and tables from panel to panel (e.g., someone opening a door from *inside* does not suddenly walk *in from the hallway* in the next panel).
- [ ] **Consistent 3D orientation & 180-degree rule**: desks, chairs, and camera eye level remain physically coherent across cuts.
- [ ] **Locked architecture**: doors, windows, and room structures do not mutate (e.g., a 2-panel wooden sliding door does not turn into a single glass-walled door).
- [ ] **Character identity & art style hold**: face shape, hair silhouette, outfit details, ink weight, and contrast match across neighboring panels.

## E. Asymmetric Paneling, Pacing & Lettering
- [ ] **Asymmetric panel hierarchy (NOT equal-sized stacked boxes)**: panel sizes vary deliberately to create emphasis, breathers, and reading rhythm.
- [ ] **Silent-panel test**: covering the speech bubbles still tells you *what is happening* visually.
- [ ] **Border-breaking energy & clean lettering**: impactful bubbles/SFX can overlap panel borders naturally; no garbled text; bubbles don't cover faces or clip edges; tails point to the speaking character (mouth open).

## Repair Rule
- **Minor localized defect** (eyes, hands, stray prop, typo): use inpainting or manual lettering edit — do not regenerate the whole page.
- **Structural failure** (3D teleportation, mutated room/door architecture, equal stacked boxes, heavy all-over cross-hatching, over-rendered minor panels): tighten the **3D Blocking Table**, **Asymmetric Layout**, and **Detail Tier**, then regenerate.
