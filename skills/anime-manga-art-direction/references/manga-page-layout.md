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

## 2. Asymmetric Page Layouts, Extreme Headroom & Clipping Rules

**Ban uniform stacked rectangles** (e.g., 3 identical horizontal strips). Choose from proven serialized Japanese manga page rhythms:

- **Pattern A — Tonal Whiplash (Comedy → Sudden Heartbeat Beat)**:
  - **Top (~25%)**: Wide open panel with tiny simplified/chibi figures in bottom 40% and huge light-tone headroom holding dialogue.
  - **Middle (~30%)**: Two asymmetric comedic panic panels (`> <` eyes, wobbly lines, blank/simple background).
  - **Bottom (~45%)**: Two tall high-detail emotional close-ups (soft warm expression, delicate eyelashes and hair strands) that land quietly after the comedy.
- **Pattern B — Borderless Hero Cutout + Framed Beats**:
  - **Small framed panels** cleanly clipped inside crisp black borders establish the beat or silent pause.
  - **One Borderless Cutout Hero** (no panel box at all) floats cleanly on pure white space with soft floating breath puffs or light particles, overlapping a corner of a smaller framed panel for emotional intimacy.
- **Pattern C — Vertical Silence / High-Headroom Panels**:
  - In quiet, awkward, or nostalgic beats, place standing figures in the **bottom 30–40%** of tall vertical panels; leave the **upper 60–70% pure white** or faint atmospheric snow/dots holding sparse narration or silent ellipses (`......`).

### Panel Clipping & Border-Breaking Rules
- **Framed Panels (default)**: Characters, heads, limbs, and clothes stay **strictly clipped inside crisp black panel borders**—never randomly spilling out of boxes.
- **Borderless Cutouts**: Only use an unframed cutout intentionally for a single hero emotional peak floating in pure white space.
- **Speech Bubbles & SFX**: Bold hand-lettered SFX (`HUH!?!`, `FWIP`, `SOB`) and emphatic bubbles may overlap panel borders and gutters.

---

## 3. Speech Bubble Shape Language

Never use one generic oval for every line of dialogue:
- **Normal speech**: tall, clean vertical oval with thin uniform border.
- **Shouting / Shock**: jagged spiky burst or thick angled polygon.
- **Pause / Hesitation**: linked twin vertical ovals (`......` → `.........?`).
- **Narration / Internal monologue**: crisp thin rectangular box (can float semi-transparently over a borderless hero panel).
- **Quiet mumble / Aside**: tiny borderless handwritten text (`Again?`, `Haaa...`, `fufu`, `drip`) floating freely in open white space.

---

## 4. Detail Budgeting, Crowd Falloff & Emotional Deformation Matrix

| Panel / Subject Role | Linework, Face & Joint Detail | Background Treatment | Screentone / White Space |
| :--- | :--- | :--- | :--- |
| **Hero / Serious Beat** | High detail: tapered hand-flicked hair strands with tiny open gaps, delicate eyelashes, watery tear highlights, diagonal blush hatching, sharp elbow/collar V-folds | Radial speed lines, subtle floating particles, or pure white | Hard-cut flat dot screentone + pure solid black shadow wedges (`beta`) + crisp white highlights |
| **Standard Story Beat** | Medium detail: clean non-linear ink silhouette, natural joint/sleeve tension folds only where fabric pulls | Minimal key architectural landmarks (1–2 anchors) | Generous pure white space, flat visible dot-grid halftone on dark clothes, pure white light hair |
| **Breather / Comedy / Distant** | Low detail & elastic deformation: wobbly/shaky ink on panic, simplified deadpan dot/`T T`/`> <` eyes or chibi-leaning faces, tiny handwritten asides | **Omit background completely** (pure white or simple dot backdrop) | 50–70% pure white/open space—never cram wood grain, chair legs, smooth gradients, or wrinkle noise |
| **Background Crowds** | **Depth detail falloff**: midground = simpler eyes & lighter ink; far background = minimal-stroke or faceless silhouettes | Ultra-thin hairline or omitted | Minimal tone so foreground hero pops instantly |

---

## 5. Human Manga Micro-Craft Signatures (Anti-Mechanical Look)
- **Non-linear wrist-flick ink**: lines taper to razor needle points and break slightly at hair/collar intersections instead of forming closed, mathematically smooth vector loops.
- **Hard-cut 1-bit halftone sheets**: sweaters, blazers, and ribbons use flat, visible dot-grid screentone with sharp cut edges—zero smooth gradient shading on clothing or hair.
- **Pure white or solid black (`beta`) hair & stippled dark knits**: light hair = pure white + crisp ink strands; dark hair = solid black + sharp white highlight streaks; dark knit scarves = solid black with tiny hand-stippled white dots.
- **Comic motion cues (no digital blur)**: show waving hands or quick movement with crisp repeated hand-inked contours + 2–3 tiny curved motion arcs.
- **Organic facial & body micro-skew**: eyes, nose dash, mouth, jawline, and shoulder/limb proportions carry subtle hand-drawn skew and gestural asymmetry rather than mathematically mirrored 3D-rigged symmetry.
- **Articulated joints & fabric tension**: bent elbows and tugging hands show 2–3 sharp converging V-folds on the inner crease, taut outer sleeves, and natural wrist-to-cuff gaps.
