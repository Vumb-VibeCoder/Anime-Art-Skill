# Prompt Modifiers Reference (Anti-AI-Look)

Use these modular phrases to steer image generators away from generic, over-polished AI anime aesthetics and toward authentic hand-drawn manga/anime craft.

## 1. Authentic Linework & Ink (Counter: Too Clean / Uniform Lines)
- **B&W Manga**: `traditional hand-inked Japanese manga, G-pen and maru-pen linework, variable line weight (thick shadow contours, thin lit edges), subtle expressive ink imperfections, natural hand-drawn hatching, matte manga paper texture`
- **Anime / Cel-Shaded Color**: `hand-drawn 2D anime keyframe, clean cel-shading with subtle pencil/ink line variation, matte color finish, grounded color palette, slight film grain`

## 2. Intentional Shading & Screentone (Counter: Random Black Dots / Muddy Grey)
- **B&W Manga**: `selective halftone screentone used sparingly for depth, high-contrast solid black ink shadows, clean white negative space, directional cross-hatching only in deep shadows`
- **Lighting Lock**: `single clear directional light source from [upper-left / window behind / overhead lamp], consistent cast shadows, no artificial rim-light glow`

## 3. Natural Expressions & Eyes (Counter: Vacant / Posing)
- Specify gaze target and emotional tension: `mid-sentence with mouth slightly open, glancing toward [object/character], asymmetric natural expression, matching eye catchlights aligned with light source`
- Avoid generic quality-spam tags like `masterpiece, ultra-detailed, 8k, hyper-detailed eyes, shiny skin, glowing aura` (these trigger the glossy AI look).

## 4. Dynamic Panel Framing (Counter: Static Portrait)
- **Action / Moment**: `caught mid-motion, [fabric/hair/paper] moving with momentum, subtle hand-drawn speed lines only along motion path`
- **Camera**: `cinematic manga framing, [wide establishing shot / over-the-shoulder shot / dutch angle / tight reaction close-up], consistent seated eye level`
- **Space for Dialogue**: `composed with open negative space in upper-right for speech bubble, no garbled text`

## 5. Negative Prompt / Constraints Block
Include or adapt these constraints when the generator supports negative prompts or explicit exclusions:
```text
avoid: airbrushed skin, plastic glossy highlights, overly smooth digital gradient shading, muddy grey blur, uniform vector-like line weight, excessive random halftone dots everywhere, symmetrical staring portrait, stiff mannequin pose, mismatched eye catchlights, extra or fused fingers, floating hair strands, melted background props, nonsensical text or garbled letters, overcrowded details
```
