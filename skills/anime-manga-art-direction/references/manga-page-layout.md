# Manga Page Layout, Detail Budgeting & 3D Blocking Reference

Use this guide whenever directing multi-panel manga pages so they read like real serialized Japanese manga instead of stacked AI illustrations.

---

## 1. 3D Spatial & Physical Cause-and-Effect Blocking

Before prompting panels, write a short **3D Blocking Table** and enforce it verbatim across every panel:

```text
ARCHITECTURE & MECHANICS LOCK:
- Room: Japanese classroom, desks facing front chalkboard (left), windows along far wall, two-panel opaque wooden sliding door on right wall leading to hallway (no glass partition).
- Door mechanism: Sliding door ONLY—panel slides straight sideways inside its flat top/bottom wall track behind the adjacent panel. NEVER swings outward on hinges, NEVER folds. Recessed handle moves WITH the sliding door panel.
- Light source: Daylight entering from far windows (consistent across all panels).

BLOCKING, HANDEDNESS & CAUSE-AND-EFFECT:
- Panel 1 (Wide): Character A stands INSIDE classroom by the right wall, facing right, LEFT hand gripping the recessed handle of the closed sliding door. Eyes looking straight at the door edge.
- Panel 2 (Insert Close-up): Tight shot of the SAME LEFT hand (thumb positioned anatomically for a left hand) pulling the wooden sliding door straight sideways along its flat track; narrow vertical gap of hallway begins to appear.
- Panel 3 (Medium): Camera stays inside classroom (180-degree rule); sliding door panel has slid flat sideways into the wall track (open rectangular doorway, NO hinged door swinging out). Character A remains INSIDE the threshold, LEFT hand still resting on the slid-open door's recessed handle, head and eyes clearly directed OUT into the hallway with a subtle sigh.
```

### Continuity Rules
- **No teleportation across boundaries**: If a character starts *inside* a room, they cannot appear *outside* walking in without an explicit transition beat.
- **Strict handedness continuity**: Lock which hand (`LEFT` or `RIGHT`) touches a prop across wide shots and close-up inserts—never swap left/right hands between panels.
- **Strict mechanical physics**: Sliding doors must slide flat in a track (never morph into hinged swinging doors or folding walls), and attached handles/latches must move with the moving panel.
- **No architectural mutation**: Count and lock door panels, window shapes, desk directions, and wall materials once.
- **Consistent eye level**: Keep camera eye level consistent within a conversation (e.g., seated eye level throughout a seated scene).

---

## 2. Asymmetric Panel Layout & Pacing Patterns

**Ban uniform stacked rectangles** (e.g., 3 identical horizontal strips). Use asymmetric proportions to guide the reader's eye and control emotional tempo:

- **Emotional Climax + Breather + Split Reaction** *(classic rom-com / drama page)*:
  - **Top (~45–50% page height)**: Large hero panel with tight emotional close-up, radial speed lines or screentone mood gradient, high detail.
  - **Middle (~20% page height)**: Smaller horizontal or inset breather panel—simplified/minimal drawing, clean white background, exposition or beat pause.
  - **Bottom (~30–35% page height)**: Asymmetric vertical split (e.g., 35% left shock reaction / 65% right two-character awkward reaction), with backgrounds dropped to pure white.
- **Strict Panel Clipping vs. Selective Border-Breaking**:
  - **Characters stay strictly clipped inside crisp black panel borders** by default—never let heads, arms, or shoulders randomly spill out of panel boxes. (Only an intentional full-bleed hero panel may bleed to the outer page edge.)
  - **Only speech bubbles and bold hand-lettered SFX** (`HUH!?!`, `SOB`, `FWIP`) may overlap panel borders and gutters to carry sound and comedic energy across the page.

---

## 3. Detail Budgeting & Emotional Deformation Matrix

Real mangaka control reader focus by deciding what **NOT** to draw and letting art style flex with emotion:

| Panel Role | Linework, Face & Joint Detail | Background Treatment | Screentone / White Space |
| :--- | :--- | :--- | :--- |
| **Hero / Serious Beat** | High detail: tapered hand-flicked hair strands with tiny open gaps, watery tear highlights, delicate diagonal blush hatching, sharp elbow/collar V-folds | Radial speed lines or atmospheric tone | High contrast: hard-cut flat dot screentone + pure solid black shadow wedges (`beta`) + crisp white highlights |
| **Standard Story Beat** | Medium detail: clean non-linear ink silhouette, natural joint/sleeve tension folds only where fabric pulls | Minimal key architectural landmarks (1–2 anchors) | Balanced: generous pure white space, flat visible dot-grid halftone on dark clothes, pure white light hair |
| **Breather / Comedy / Distant** | Low detail & elastic deformation: wobbly/shaky ink on panic, simplified deadpan dot/`T T` eyes or chibi-leaning faces, small handwritten margin asides | **Omit background completely** (pure white or simple dot/effect backdrop) | Mostly pure white—never cram wood grain, chair legs, smooth grey gradients, or wrinkle noise |

---

## 4. Human Manga Micro-Craft Signatures (Anti-Mechanical Look)
- **Non-linear wrist-flick ink**: lines taper to razor needle points and break slightly at hair/collar intersections instead of forming closed, mathematically smooth vector loops.
- **Hard-cut 1-bit halftone sheets**: sweaters, blazers, and ribbons use flat, visible dot-grid screentone with sharp cut edges—zero smooth gradient shading on clothing or hair.
- **Pure white or solid black (`beta`) hair**: light hair is left pure white with crisp black ink lines; dark hair is filled solid black with sharp hand-drawn white highlight streaks.
- **Articulated joints & fabric tension**: bent elbows and tugging hands show 2–3 sharp converging V-folds on the inner crease, taut outer sleeves, and natural wrist-to-cuff gaps.
