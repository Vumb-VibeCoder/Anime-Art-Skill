# Anime & Manga Art Direction Skill (Anti-AI-Look)

A standard `SKILL.md` **Agent Skill** that guides AI agents when writing image prompts, generating anime/manga art, or directing comic panels so the output avoids telltale "AI-generated" artifacts and reads like authentic hand-drawn work.

## What AI Tells Does It Fix?

1. **Overly clean / plastic rendering:** Enforces variable G-pen/maru-pen line weight, organic hand-inked imperfections, and matte surfaces instead of uniform vector lines and airbrushed shine.
2. **Mechanical black-dot screentones & broken lighting:** Uses screentone with intentional tonal hierarchy, eliminates muddy grey gradients, and locks a single directional light source.
3. **Vacant eyes & melted micro-details:** Aligns eye catchlights with the light source, directs natural gaze and micro-expressions, and simplifies complex props prone to melting.
4. **Static portraits instead of comic panels:** Requires every panel to depict an active moment (a verb), intentional camera framing, and negative space for lettering.
5. **Character & room drift across panels:** Introduces a reusable **Scene Anchor Block** (Character Anchor, Style Anchor, and Floor Plan Anchor) to keep faces, outfits, room geometry, and eye level consistent across sequential panels.

## Repository Structure

```text
anime-manga-art-direction/
├── LICENSE
├── README.md
└── skills/
    └── anime-manga-art-direction/
        ├── SKILL.md
        └── references/
            ├── prompt-modifiers.md   # Positive & negative prompt tokens to remove the AI look
            └── qa-checklist.md       # Post-generation audit & targeted repair checklist
```

## Installation & Usage

### 1. Install from GitHub
```bash
npx skills add Vumb-VibeCoder/anime-manga-art-direction
```

### 2. Use directly in your project (Antigravity / Claude Code / Codex / Cursor)
Copy `skills/anime-manga-art-direction` into your project's skills directory:
- Antigravity: `.agents/skills/anime-manga-art-direction/`
- Claude Code: `.claude/skills/anime-manga-art-direction/`

## License

ASA License — see [LICENSE](./LICENSE) for details.
