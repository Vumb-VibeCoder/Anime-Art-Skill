# Anti-Slop Execution Protocol (Making Image AI Actually Obey)

Even a perfect art-direction checklist fails if you dump all rules into one giant multi-panel prompt. Modern image generators fail long art-direction prompts for **5 structural reasons**:

1. **RLHF Aesthetic Bias ("Alignment Tax"):** Reward-tuned models are trained to maximize instant glossy visual appeal (dramatic rim light, airbrushed grey gradients, lens flares, packed ArtStation-style detail). Text alone struggles to override this bias.
2. **Latent-Space Averaging:** Fine organic imperfections (wrist-flick ink taper, tiny pen overshoots, 1-bit crisp halftone dots, subtle facial skew) look like mathematical noise in latent space and get smoothed out into sterile perfection.
3. **Pink-Elephant Negative Prompt Bug:** Natural-language generators (Gemini, ChatGPT/GPT-Image, Flux without dedicated negative fields) activate the very concepts you tell them to avoid—writing *"NO smooth gradient, NO cross-hatching, NO halo"* often *injects* gradients, hatching, and halos.
4. **Prompt Dilution:** Cramming 25+ constraints or 4 panels into one prompt dilutes attention; the model locks onto 3–4 broad nouns (`samurai, dragon, lightning, manga`) and drops every subtle craft rule.
5. **No 3D World Model:** Asking for 3–4 panels in a single generation guarantees teleportation, left/right hand swaps, and mutating architecture because the model stitches 2D pixel patterns rather than simulating 3D space.

---

## The 3 Non-Negotiable Execution Rules

### Rule 1: One Panel Per Generation (Panel-by-Panel Assembly)
- **NEVER generate a full 3–5 panel manga page in one shot** when quality and continuity matter.
- Generate **one single panel at a time** at the exact aspect ratio of its slot on the page (wide, tall 65%-headroom vertical, square reaction, or tight insert).
- Assemble the finished panels onto a crisp white page canvas, draw clean black panel borders (strictly clipping characters inside framed panels), and add speech bubbles + SFX lettering in post-production.

### Rule 2: Compact Positive-Only Prompts (60–90 Words Max)
When prompting natural-language image models (Gemini, GPT-Image, Flux, Midjourney):
- **Strip out negative lists** (`no X`, `avoid Y`, `don't Z`) from the main prompt. Only use the Negative Constraints block in [prompt-modifiers.md](prompt-modifiers.md) on engines with a **separate dedicated Negative Prompt field** (e.g., SDXL / ComfyUI / NovelAI).
- Pick **only the 4–5 highest-impact positive visual anchors** for that specific panel:
  ```text
  [1. Shot & 3D Position/Handedness]
  [2. Active Verb, Committed Gaze & Micro-Expression]
  [3. Ink & Tone Anchor: crisp binary black G-pen ink, flat visible dot-grid halftone, pure white background/headroom]
  [4. Human Imperfection Anchor: subtle facial/jaw skew, tapered wrist-flick strokes, elbow V-folds]
  ```
- **Example (Good — 58 words, positive-only, single panel):**
  > `Medium B&W Japanese manga panel, seated eye level inside classroom. High school boy stands inside the doorway, LEFT hand pulling the flat wooden sliding door straight sideways along its track, eyes looking out into the hallway with a subtle sigh. Crisp binary G-pen ink with bold foreground contour, hairline background desks, flat visible dot halftone cardigan, pure white light hair, subtle natural facial asymmetry.`

### Rule 3: Visual Grounding (Attach Real Human Manga Reference Plates)
One real human-drawn manga reference image overrides RLHF aesthetic bias better than 500 words of prompt text:
1. **Stage your own local reference images** (personal sketches, public-domain manga, or licensed reference plates you own) in `assets/local-references/` (gitignored so copyrighted commercial scans are never pushed to public repos):
   - `style-ink-tone.png` — shows target G-pen lineweight contrast, hard-cut dot screentone, and pure white space.
   - `character-sheet.png` — locked character face, hair silhouette, and outfit.
   - `prev-panel.png` — the immediately preceding panel (for 3D room & handedness continuity).
2. **Attach 1–2 references per panel call** and instruct the model concisely: *"Match the binary G-pen linework, flat visible dot screentone, and generous pure white space of Reference 1; keep the exact character and room layout of Reference 2."*
3. **Iterate via localized edits, not endless full re-rolls:** If 85% of a panel is right and only the hand, eye gaze, or door track broke, use targeted inpainting/editing on that single region instead of regenerating from scratch.
