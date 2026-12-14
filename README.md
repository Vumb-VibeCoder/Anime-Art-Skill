# Anime & Manga Art Direction Skill (Anti-AI-Look)

A standard `SKILL.md` **Agent Skill** that guides AI agents when writing image prompts, generating anime/manga art, or directing multi-panel comic pages so the output avoids telltale "AI-generated" artifacts and reads like authentic serialized Japanese manga.

## What AI Tells Does It Fix?

1. **Overly clean / plastic rendering & heavy Western cross-hatching:** Enforces crisp Japanese G-pen/maru-pen linework with subtle organic stray/overshoot strokes, generous pure white space, and matte surfaces—eliminating both sterile plastic shine and cramped all-over cross-hatching.
2. **Mechanical black-dot screentones & broken lighting:** Uses clean, flat fine halftone screentone selectively for hair, dark garments, and cast shadows, eliminates muddy grey gradients, and locks a single directional light source.
3. **Over-rendering ("detail spam"):** Applies **Detail Budgeting & Intentional Simplification**—investing high detail in emotional hero panels while deliberately stripping backgrounds to pure white and simplifying distant/comedic/breather panels.
4. **Too-perfect mannequin anatomy, vacant eyes & melted micro-details:** Encourages slightly off-perfect, natural human body proportions and asymmetry, aligns eye catchlights with the light source, and simplifies complex props prone to melting.
5. **Equal-sized stacked boxes instead of manga storytelling:** Replaces uniform stacked rectangles with **asymmetric panel layouts** (dominant hero panel + breather panel + split reactions), active mid-motion beats, and border-breaking speech bubbles/SFX.
6. **3D spatial teleportation & room/architecture mutation:** Enforces a **3D Blocking & Cause-and-Effect Anchor** (tracking which side of doors/tables characters occupy, respecting the 180-degree rule, and locking exact door/window/room architecture across cuts).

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
