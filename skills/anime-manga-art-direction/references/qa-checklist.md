# Post-Generation QA Checklist

Run this quick audit on every generated panel or anime frame before accepting it.

## A. Linework, Shading & Texture
- [ ] **Line weight varies naturally** (thicker on shadow/foreground sides, thinner on lit/distant edges) — not uniform vector lines.
- [ ] **Organic stray & overshoot strokes present**: subtle pen overshoots, loose sketch lines, or open line breaks give the drawing human energy instead of sterile perfection.
- [ ] **No plastic/airbrushed sheen** on skin, matte clothes, or hair.
- [ ] **Screentone / shading is intentional**: clean separation of white, selective tone, and solid black — no muddy grey airbrush or noisy black dots dumped everywhere.
- [ ] **Single light source holds**: highlights, cast shadows, and eye reflections all agree.

## B. Proportions, Anatomy, Eyes & Details
- [ ] **Natural, slightly off-perfect proportions**: body and face feel human, gestural, and subtly asymmetric rather than a mathematically perfect mannequin.
- [ ] **Eyes match and feel alive**: catchlights align with the light source; pupils look at the same target; expression matches the scene beat (not staring blankly at camera).
- [ ] **Hands & limbs**: correct finger count, natural joint angles, objects actually gripped rather than fused into fingers.
- [ ] **Continuity of lines & accessories**: straight edges (walls, tables, frames) don't kink behind occluders; hair strands connect logically to the scalp; earrings/buttons/patterns stay consistent.

## C. Sequential Continuity (Multi-Panel)
- [ ] **Character identity holds**: face shape, hair silhouette, proportions, and outfit details match the Character Anchor / previous panels.
- [ ] **Room geometry holds**: doors, windows, furniture, and eye level match the Floor Plan Anchor across camera angle changes.
- [ ] **Art style locked**: ink thickness, shading method, and contrast match neighboring panels.

## D. Comic Storytelling & Lettering
- [ ] **Silent-panel test**: covering the speech bubbles still tells you *what is happening* visually.
- [ ] **Reading flow & pacing**: panel sizes and gutters guide the eye cleanly in reading order.
- [ ] **Text & bubbles**: no garbled text; bubbles don't cover faces or clip edges; bubble tails point to the speaking character (mouth open).

## Repair Rule
- **Minor localized defect** (eyes, hands, stray prop, typo): use inpainting or manual lettering edit — do not regenerate the whole page.
- **Structural failure** (wrong room layout, dead static pose, drifted art style): tighten the Scene Anchor Block and regenerate that panel.
