# Anime & Manga Art Direction Skill (Anti-AI-Look)

A standard `SKILL.md` **Agent Skill** that guides AI agents when writing image prompts, generating anime/manga art, or directing multi-panel comic pages so the output avoids telltale "AI-generated" artifacts and reads like authentic serialized Japanese manga.

## What AI Tells Does It Fix?

1. **AI halo bleed, plastic shine & uniform line weight:** Enforces razor-sharp binary G-pen ink edges (zero soft glow/airbrush halo around characters), clear foreground-vs-background line weight hierarchy, subtle pen overshoots, and generous pure white space—eliminating both sterile plastic shine and heavy Western cross-hatching.
2. **Mechanical black-dot screentones & broken lighting:** Uses clean, flat fine halftone screentone selectively for hair, dark garments, and cast shadows, eliminates muddy grey gradients, and locks a single directional light source.
3. **Over-rendering ("detail spam"):** Applies **Detail Budgeting & Intentional Simplification**—investing high detail in emotional hero panels while deliberately stripping backgrounds to pure white and simplifying distant/comedic/breather panels.
4. **Too-perfect mannequin anatomy, wax-figure stare & melted micro-details:** Encourages slightly off-perfect human body proportions, locks an explicit physical gaze vector and facial micro-expression, aligns eye catchlights, and simplifies complex props prone to melting.
5. **Equal-sized stacked boxes instead of manga storytelling:** Replaces uniform stacked rectangles with **asymmetric panel layouts** (dominant hero panel, insert/breather panel, dynamic slants, split reactions), active mid-motion beats, and border-breaking speech bubbles/SFX.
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
