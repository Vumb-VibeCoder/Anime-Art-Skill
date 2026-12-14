# Manga Page Layout, Detail Budgeting & 3D Blocking Reference

Use this guide whenever directing multi-panel manga pages so they read like real serialized Japanese manga instead of stacked AI illustrations.

---

## 1. 3D Spatial & Physical Cause-and-Effect Blocking

Before prompting panels, write a short **3D Blocking Table** and enforce it verbatim across every panel:

```text
ARCHITECTURE LOCK:
- Room: Japanese classroom, desks facing front chalkboard (left), windows along far wall, two-panel opaque wooden sliding door on right wall leading to hallway (no glass partition).
- Light source: Daylight entering from far windows (consistent across all panels).

BLOCKING & CAUSE-AND-EFFECT:
- Panel 1 (Wide): Character A stands INSIDE classroom by the right wall, facing right, hand gripping the wooden sliding door handle to open it.
- Panel 2 (Close-up): Tight shot of Character A's hand sliding the same wooden door open from INSIDE; hallway edge begins to reveal.
- Panel 3 (Medium): Camera stays inside classroom (respecting 180-degree rule); door is now open, Character A is still standing INSIDE the threshold looking out into the hallway (NOT teleported outside walking in).
```

### Continuity Rules
- **No teleportation across boundaries**: If a character starts *inside* a room, they cannot appear *outside* walking in without an explicit transition beat.
- **No architectural mutation**: Count and lock door panels, window shapes, desk directions, and wall materials once—never let a 2-panel sliding door morph into a single glass door.
- **Consistent eye level**: Keep camera eye level consistent within a conversation (e.g., seated eye level throughout a seated scene).

---

## 2. Asymmetric Panel Layout & Pacing Patterns

**Ban uniform stacked rectangles** (e.g., 3 identical horizontal strips). Use asymmetric proportions to guide the reader's eye and control emotional tempo:

- **Emotional Climax + Breather + Split Reaction** *(classic rom-com / drama page)*:
  - **Top (~45–50% page height)**: Large hero panel with tight emotional close-up, radial speed lines or screentone mood gradient, high detail.
  - **Middle (~20% page height)**: Smaller horizontal or inset breather panel—simplified/minimal drawing, clean white background, exposition or beat pause.
  - **Bottom (~30–35% page height)**: Asymmetric vertical split (e.g., 35% left shock reaction / 65% right two-character awkward reaction), with backgrounds dropped to pure white.
- **Border-Breaking Energy**:
  - Let emphatic speech bubbles, jagged shock bubbles, and bold hand-lettered SFX (`HUH!?!`, `SOB`, `FWIP`) overlap panel borders and gutters so motion and sound feel alive.

---

## 3. Detail Budgeting Matrix (Intentional Simplification)

Real mangaka control reader focus by deciding what **NOT** to draw:

| Panel Role | Linework & Face Detail | Background Treatment | Screentone / White Space |
| :--- | :--- | :--- | :--- |
| **Hero / Serious Beat** | High detail: individual hair strands, tear highlights, blush, crisp variable ink | Focus lines, radial speed lines, or atmospheric tone | High contrast: selective fine screentone + clean white focal highlights |
| **Standard Story Beat** | Medium detail: clean silhouette, essential folds only | Minimal key architectural landmarks (1–2 anchors) | Balanced: generous pure white space, flat halftone on dark clothes/hair |
| **Breather / Comedy / Distant** | Low detail: simplified shapes, minimal facial strokes or chibi-leaning expression | **Omit background completely** (pure white or 2–3 simple effect lines) | Mostly pure white—never cram wood grain, chair legs, or wrinkle noise |
