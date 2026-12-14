# Post-Generation QA Checklist

Run this audit on every generated manga page or anime frame before accepting it.

## A. Expressive Ink, Hard-Cut Screentone & White Space
- [ ] **Expressive non-linear hand-inked strokes (NOT mechanical CAD lines)**: lines taper organically with fast wrist flicks, subtle angular breaks, and tiny open contour gaps—not overly smooth, linear, mathematically sterile curves.
- [ ] **Hard-cut visible dot-grid screentone (NOT smooth gradient grey)**: hair and clothing (cardigans, blazers) use flat visible black-dot halftone sheets with crisp cut edges, solid black ink (`beta`) shadow wedges, or pure white—zero smooth airbrush gradients blending across hair or clothes.
- [ ] **ZERO AI Halo / Airbrush Glow Bleed**: character shoulders, bags, and hair meet the background with razor-sharp binary black ink edges—no soft white glow, mist, or blurred separation aura bleeding into the background.
- [ ] **Foreground vs. Background line weight contrast**: foreground character contours are clearly bolder (2–3× thicker) than background desks, windows, and chalkboards (hairline/ultra-thin or omitted)—not uniform thickness everywhere.
- [ ] **No heavy Western cross-hatching** and **generous pure white space**: unnecessary backgrounds on reaction/comedic panels are dropped to pure white.
- [ ] **No plastic/airbrushed sheen** and **single light source holds** across highlights, cast shadows, and eye reflections.

## B. Detail Budgeting & Emotional Deformation
- [ ] **Detail matches emotional weight**: high detail is reserved for the hero/serious panel; minor, distant, or comedic panels are deliberately simplified (minimal clothing folds, no obsessive wood-grain/chair-leg clutter, expressive deformation like deadpan/chibi faces or shaky panic lines when appropriate).

## C. Proportions, Joints, Committed Gaze & Details
- [ ] **Natural, slightly off-perfect proportions**: body and face feel human, gestural, and subtly asymmetric rather than a mathematically perfect mannequin.
- [ ] **Natural elbow/wrist articulation & fabric tension**: bent arms and tugging hands show realistic converging V-folds at the inner elbow crease, taut outer sleeves, and natural wrist/hand posture—not stiff tubular arms or rigid mannequin hands.
- [ ] **Committed gaze & alive expression (no wax stare)**: eyes look at a clear physical target matching the action (not staring blankly into empty mid-air), with natural facial micro-tension and aligned catchlights.
- [ ] **Hands & limbs**: correct finger count, natural joint angles, objects actually gripped rather than fused into fingers.
- [ ] **Continuity of lines & accessories**: straight edges don't kink behind occluders; hair strands connect logically to the scalp; earrings/buttons/patterns stay consistent.

## D. 3D Spatial, Mechanical Physics & Handedness Continuity (Multi-Panel)
- [ ] **Zero spatial teleportation**: characters stay on the logically correct side of doors, walls, and tables from panel to panel.
- [ ] **Strict handedness continuity**: the same hand (`LEFT` or `RIGHT`) grips/pulls the object across wide shots, insert close-ups, and follow-up panels (no left-to-right hand swap).
- [ ] **Strict mechanical prop physics**: sliding doors slide flat in their track and NEVER morph into hinged swing doors or folding panels; handles/latches move WITH the sliding panel.
- [ ] **Consistent 3D orientation & locked architecture**: desks, chairs, camera eye level, doors, and windows stay physically coherent across cuts.
- [ ] **Character identity & art style hold**: face shape, hair silhouette, outfit details, ink weight, and contrast match across neighboring panels.

## E. Asymmetric Paneling, Strict Clipping & Lettering
- [ ] **Characters strictly clipped inside crisp panel borders**: heads, limbs, and clothes stay cleanly inside their panel frames (not accidentally poking/overflowing out of panel boxes); only speech bubbles or bold SFX overlap borders.
- [ ] **Asymmetric panel hierarchy (NOT equal-sized stacked boxes)**: panel sizes vary deliberately to create emphasis, breathers, and reading rhythm.
- [ ] **Silent-panel test**: covering the speech bubbles still tells you *what is happening* visually.
- [ ] **Clean lettering**: no garbled text; bubbles don't cover faces or clip edges; tails point to the speaking character (mouth open).

## Repair Rule
- **Minor localized defect** (eyes, hands, stray prop, typo): use inpainting or manual lettering edit — do not regenerate the whole page.
- **Structural failure** (3D teleportation, mutated room/door architecture, equal stacked boxes, heavy all-over cross-hatching, over-rendered minor panels): tighten the **3D Blocking Table**, **Asymmetric Layout**, and **Detail Tier**, then regenerate.
