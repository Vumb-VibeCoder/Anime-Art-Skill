# Post-Generation QA Checklist

Run this audit on every generated manga page or anime frame before accepting it.

## A. Expressive Ink, Hard-Cut Screentone & White Space
- [ ] **Expressive non-linear hand-inked strokes (NOT mechanical CAD lines)**: lines taper organically with fast wrist flicks, subtle angular breaks, and tiny open contour gaps—not overly smooth, linear, mathematically sterile curves.
- [ ] **Hard-cut visible dot-grid screentone (NOT smooth gradient grey)**: hair and clothing (cardigans, blazers) use flat visible black-dot halftone sheets with crisp cut edges, solid black ink (`beta`) shadow wedges, or pure white—zero smooth airbrush gradients blending across hair or clothes.
- [ ] **ZERO AI Halo / Airbrush Glow Bleed**: character shoulders, bags, and hair meet the background with razor-sharp binary black ink edges—no soft white glow, mist, or blurred separation aura bleeding into the background.
- [ ] **Foreground vs. Background line weight contrast**: foreground character contours are clearly bolder (2–3× thicker) than background desks, windows, and chalkboards (hairline/ultra-thin or omitted)—not uniform thickness everywhere.
- [ ] **No heavy Western cross-hatching**, **no digital motion blur** (use crisp comic motion arcs/repeated outlines instead), and **generous pure white space**.
- [ ] **No plastic/airbrushed sheen** and **single light source holds** across highlights, cast shadows, and eye reflections.

## B. Detail Budgeting, Tonal Whiplash & Crowd Falloff
- [ ] **Detail matches emotional weight**: high detail is reserved for the hero/serious panel; minor, distant, or comedic panels are deliberately simplified (chibi/deadpan deformation, shaky panic lines, pure white backgrounds) creating strong tonal contrast across the page.
- [ ] **Crowd & depth detail falloff**: only foreground lead characters have full facial/eye detail; midground and distant background people drop cleanly to simplified or minimal-stroke silhouettes.

## C. Organic Facial/Body Micro-Skew, Joints, Committed Gaze & Details
- [ ] **Natural facial & body micro-skew (NOT mirror-symmetric)**: eyes, nose placement, mouth curve, jawline, shoulders, and limb proportions show subtle hand-drawn asymmetry and gestural skew rather than a mathematically mirrored anime oval or 3D-rigged mannequin.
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

## E. Asymmetric Paneling, Headroom, Clipping & Bubble Language
- [ ] **Clean clipping (or intentional borderless cutout)**: in framed panels, heads/limbs stay strictly clipped inside crisp black borders (never accidentally poking out); if an unframed borderless hero cutout is used, it floats cleanly on pure white space.
- [ ] **Asymmetric panel hierarchy & breathing headroom**: panel sizes vary deliberately; quiet/nostalgic panels allow generous 50–70% empty headroom instead of stuffing every box to the top edge.
- [ ] **Silent-panel test**: covering the speech bubbles still tells you *what is happening* visually.
- [ ] **Speech bubble shape language & clean lettering**: bubble shapes match vocal tone (tall ovals, jagged shout bursts, thin narration boxes, tiny handwritten asides); no garbled text; bubbles don't cover faces; tails point to the active speaker (mouth open).

## Repair Rule
- **Minor localized defect** (eyes, hands, stray prop, typo): use inpainting or manual lettering edit — do not regenerate the whole page.
- **Structural failure** (3D teleportation, mutated room/door architecture, equal stacked boxes, heavy all-over cross-hatching, over-rendered minor panels): tighten the **3D Blocking Table**, **Asymmetric Layout**, and **Detail Tier**, then regenerate.
