# Post-Generation QA Checklist

Run this audit on every generated manga page or anime frame before accepting it.

## A. Linework, Hard Edges, Screentone & White Space
- [ ] **ZERO AI Halo / Airbrush Glow Bleed**: character shoulders, bags, and hair meet the background with razor-sharp binary black ink edges—no soft white glow, mist, or blurred Photoshop-like separation aura bleeding into the background.
- [ ] **Foreground vs. Background line weight contrast**: foreground character contours are clearly bolder (2–3× thicker) than background desks, windows, and chalkboards (hairline/ultra-thin or omitted)—not uniform thickness everywhere.
- [ ] **Authentic Japanese manga ink (NOT heavy Western cross-hatching)**: crisp, decisive primary character lines with subtle tiny pen overshoots at corners; walls, desks, and clothes are NOT covered in dense cross-hatching or messy pencil scribbles.
- [ ] **Generous pure white space**: page feels airy and readable; unnecessary backgrounds on reaction/comedic panels are dropped to pure white.
- [ ] **Clean flat halftone screentone**: fine, intentional halftone fills on hair/jackets/cast shadows; no muddy grey airbrush gradients or noisy black dots dumped everywhere.
- [ ] **No plastic/airbrushed sheen** and **single light source holds** across highlights, cast shadows, and eye reflections.

## B. Detail Budgeting & Simplification
- [ ] **Detail matches emotional weight**: high detail is reserved for the hero/serious panel; minor, distant, or comedic panels are deliberately simplified (minimal clothing folds, no obsessive wood-grain/chair-leg clutter, simplified or chibi-leaning expressions when appropriate).

## C. Proportions, Anatomy, Committed Gaze & Details
- [ ] **Natural, slightly off-perfect proportions**: body and face feel human, gestural, and subtly asymmetric rather than a mathematically perfect mannequin.
- [ ] **Committed gaze & alive expression (no wax stare)**: eyes look at a clear physical target matching the action (not staring blankly into empty mid-air), with natural facial micro-tension and aligned catchlights.
- [ ] **Hands & limbs**: correct finger count, natural joint angles, objects actually gripped rather than fused into fingers.
- [ ] **Continuity of lines & accessories**: straight edges don't kink behind occluders; hair strands connect logically to the scalp; earrings/buttons/patterns stay consistent.

## D. 3D Spatial, Mechanical Physics & Handedness Continuity (Multi-Panel)
- [ ] **Zero spatial teleportation**: characters stay on the logically correct side of doors, walls, and tables from panel to panel.
- [ ] **Strict handedness continuity**: the same hand (`LEFT` or `RIGHT`) grips/pulls the object across wide shots, insert close-ups, and follow-up panels (no left-to-right hand swap).
- [ ] **Strict mechanical prop physics**: sliding doors slide flat in their track and NEVER morph into hinged swing doors or folding panels; handles/latches move WITH the sliding panel.
- [ ] **Consistent 3D orientation & locked architecture**: desks, chairs, camera eye level, doors, and windows stay physically coherent across cuts.
- [ ] **Character identity & art style hold**: face shape, hair silhouette, outfit details, ink weight, and contrast match across neighboring panels.

## E. Asymmetric Paneling, Pacing & Lettering
- [ ] **Asymmetric panel hierarchy (NOT equal-sized stacked boxes)**: panel sizes vary deliberately to create emphasis, breathers, and reading rhythm.
- [ ] **Silent-panel test**: covering the speech bubbles still tells you *what is happening* visually.
- [ ] **Border-breaking energy & clean lettering**: impactful bubbles/SFX can overlap panel borders naturally; no garbled text; bubbles don't cover faces or clip edges; tails point to the speaking character (mouth open).

## Repair Rule
- **Minor localized defect** (eyes, hands, stray prop, typo): use inpainting or manual lettering edit — do not regenerate the whole page.
- **Structural failure** (3D teleportation, mutated room/door architecture, equal stacked boxes, heavy all-over cross-hatching, over-rendered minor panels): tighten the **3D Blocking Table**, **Asymmetric Layout**, and **Detail Tier**, then regenerate.
