# Anime & Manga Art Direction Skill (Anti-AI-Look)

A standard `SKILL.md` **Agent Skill** with built-in visual craft diagrams and an **Anti-Slop Execution Engine** that guides AI agents when directing anime/manga art and multi-panel comic pages—so outputs break free from RLHF glossy AI slop and read like authentic serialized Japanese manga.

## Why Most Prompts Still Produce AI Slop (And How This Skill Fixes It)

Modern image models ignore long, multi-panel "NO X" prompts due to **RLHF glossy aesthetic bias, latent-space averaging, the pink-elephant negative-prompt bug, prompt dilution, and lack of a 3D world model**. This skill fixes that at the execution layer:
- **Panel-by-Panel Generation:** Generate 1 panel at a time at its target aspect ratio, then assemble & letter in post-production.
- **Compact Positive-Only Prompts (60–90 words):** Feed 4–5 high-signal positive visual anchors on natural-language models (Gemini, GPT-Image, Flux) instead of triggering pink-elephant negations.
- **Visual Reference Grounding:** Pair prompts with 1–2 real human-drawn manga reference images staged locally in `assets/local-references/` (gitignored for DMCA safety) plus the built-in SVG craft plates below.

## Built-In Visual Craft Plates

![Manga Page Layout Templates](skills/anime-manga-art-direction/assets/panel-layouts.svg)
![Ink Lineweight and Screentone Craft](skills/anime-manga-art-direction/assets/ink-and-screentone.svg)
![Analog G-Pen Imperfection and Micro-Skew](skills/anime-manga-art-direction/assets/organic-line-imperfection.svg)
![Speech Bubble Shape Language](skills/anime-manga-art-direction/assets/speech-bubbles.svg)
![3D Spatial Blocking and Mechanical Physics](skills/anime-manga-art-direction/assets/3d-blocking-door.svg)

## What AI Tells Does It Fix?

1. **Overly sharp uniform digital lines, AI halo bleed & plastic shine:** Replaces sterile CAD-smooth uniform outlines and airbrushed halos with analog G-pen pressure swell, visible pen overshoots, stray sketch flicks, tiny open contour gaps, foreground-vs-background line weight contrast, and generous pure white space.
2. **Smooth gradient screentone & muddy shading:** Enforces flat, visible dot-grid halftone sheets with hard-cut edges on clothes, solid black (`beta`) shadow wedges, and pure white or solid black hair—banning smooth digital grey gradients and dense Western cross-hatching.
3. **Over-rendering, warped floor tiles & fused mitten hands:** Applies **Detail Budgeting, Tonal Whiplash & Crowd Falloff**, simplifies repeating floor/tactile tile patterns, adds natural elbow-crease V-folds, and articulates separated fingers gripping thin objects.
4. **Mirror-symmetric faces, mannequin anatomy & wax-figure stare:** Introduces subtle hand-drawn micro-skew in eyes, nose placement, mouth, jawline, and shoulder/limb proportions, locks an explicit physical gaze vector and micro-expression, aligns eye catchlights, and simplifies complex props prone to melting.
5. **Cramped boxes, awkward panel overflow & monotone bubbles:** Enforces **strict character clipping inside framed panels** (or an intentional borderless cutout hero floating in pure white space), **50–70% empty headroom** on quiet/nostalgic panels, asymmetric page rhythms, comic motion arcs (no digital blur), and tone-matched speech bubble shapes.
6. **3D teleportation, occluder/track breaks, handedness swaps & broken mechanical physics:** Enforces a **3D Blocking, Occluder, Handedness & Mechanics Lock** (uninterrupted rail/platform lines behind characters, consistent left/right hand across cuts, physically accurate sliding-door tracks, and 180-degree rule).

## Repository Structure

```text
Anime-Art-Skill/
├── .gitignore
├── LICENSE
├── README.md
└── skills/
    └── anime-manga-art-direction/
        ├── SKILL.md
        ├── assets/
        │   ├── panel-layouts.svg             # Asymmetric layouts & headroom templates
        │   ├── ink-and-screentone.svg        # Binary ink & 1-bit halftone vs AI halo/gradient
        │   ├── organic-line-imperfection.svg # G-pen pressure swell, overshoots & micro-skew
        │   ├── speech-bubbles.svg            # 5 Japanese manga speech bubble shapes
        │   ├── 3d-blocking-door.svg          # 3D floor plan, handedness & sliding door physics
        │   └── local-references/             # Drop your own local manga style/character refs here (gitignored)
        └── references/
            ├── anti-slop-execution.md  # Why AI ignores long prompts & 3-rule execution protocol
            ├── manga-page-layout.md    # 3D blocking, asymmetric layouts & detail budgeting
            ├── prompt-modifiers.md     # Positive & negative prompt tokens to remove the AI look
            └── qa-checklist.md         # Post-generation audit & targeted repair checklist
```

## Installation & Usage

### 1. Install from GitHub
```bash
npx skills add Vumb-VibeCoder/Anime-Art-Skill
```

### 2. Use directly in your project (Antigravity / Claude Code / Codex / Cursor)
Copy `skills/anime-manga-art-direction` into your project's skills directory:
- Antigravity: `.agents/skills/anime-manga-art-direction/`
- Claude Code: `.claude/skills/anime-manga-art-direction/`

*(Optional)* Drop 1–2 of your own local manga reference images into `skills/anime-manga-art-direction/assets/local-references/` for visual style grounding—this folder is gitignored so your personal or commercial study scans stay local.

## License

ASA License — see [LICENSE](./LICENSE) for details.
