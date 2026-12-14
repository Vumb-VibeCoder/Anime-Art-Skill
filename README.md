# Anime & Manga Art Direction Skill (Anti-AI-Look)

A standard `SKILL.md` **Agent Skill** that guides AI agents when writing image prompts, generating anime/manga art, or directing multi-panel comic pages so the output avoids telltale "AI-generated" artifacts and reads like authentic serialized Japanese manga.

## What AI Tells Does It Fix?

1. **Mechanical linear ink, AI halo bleed & uniform line weight:** Replaces sterile CAD-smooth curves and airbrushed halos with expressive non-linear hand-inked G-pen flicks, tiny open contour gaps, razor-sharp binary edges, foreground-vs-background line weight contrast, and generous pure white space.
2. **Smooth gradient screentone & muddy shading:** Enforces flat, visible dot-grid halftone sheets with hard-cut edges on clothes, solid black (`beta`) shadow wedges, and pure white or solid black hair—banning smooth digital grey gradients and dense Western cross-hatching.
3. **Over-rendering, rigid realism & uncanny crowds:** Applies **Detail Budgeting, Tonal Whiplash & Crowd Falloff**—contrasting chibi/simplified comedic beats against sudden high-detail emotional close-ups, simplifying distant background figures to minimal silhouettes, and adding natural elbow-crease V-folds and wrist articulation.
4. **Mirror-symmetric faces, mannequin anatomy & wax-figure stare:** Introduces subtle hand-drawn micro-skew in eyes, nose placement, mouth, jawline, and shoulder/limb proportions, locks an explicit physical gaze vector and micro-expression, aligns eye catchlights, and simplifies complex props prone to melting.
5. **Cramped boxes, awkward panel overflow & monotone bubbles:** Enforces **strict character clipping inside framed panels** (or an intentional borderless cutout hero floating in pure white space), **50–70% empty headroom** on quiet/nostalgic panels, asymmetric page rhythms, comic motion arcs (no digital blur), and tone-matched speech bubble shapes.
6. **3D teleportation, handedness swaps & broken mechanical physics:** Enforces a **3D Blocking, Handedness & Mechanics Lock** (consistent left/right hand across wide shots and close-up inserts, physically accurate sliding-door tracks that never morph into hinged doors, 180-degree rule, and locked room architecture).

## Repository Structure

```text
Anime-Art-Skill/
├── LICENSE
├── README.md
└── skills/
    └── anime-manga-art-direction/
        ├── SKILL.md
        └── references/
            ├── manga-page-layout.md  # 3D blocking, asymmetric layouts & detail budgeting
            ├── prompt-modifiers.md   # Positive & negative prompt tokens to remove the AI look
            └── qa-checklist.md       # Post-generation audit & targeted repair checklist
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

## License

ASA License — see [LICENSE](./LICENSE) for details.
