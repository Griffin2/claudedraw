# claudedraw

A Claude Skill that draws anything — from a text prompt or a reference photo — in a distinctive hand-drawn scribble style: angled hatching fills, wobbly ink outlines, and film grain, rendered as pure SVG.

<p align="center">
  <img src="examples/duck.png" width="200" alt="A cute yellow duckling on grass">
  <img src="examples/fox.png" width="200" alt="A fox portrait on a teal background">
  <img src="examples/mountain-lake.png" width="200" alt="A mountain lake with pine trees">
  <img src="examples/ribbons.png" width="200" alt="Colorful abstract wavy ribbons">
</p>

## What it does

Say "draw a frog" and Claude imagines a composition and renders it. Give it a photo and it traces the subject in the same style. Either way, the output is a single self-contained SVG — no raster step, no external renderer beyond what's needed to preview it.

- **Two modes**: draw from imagination (no reference image needed) or trace an existing photo — Claude views the photo directly and classifies the subject itself, no API key needed
- **Five subject categories**, each with its own composition guidance: portrait, landscape, object, abstract, other
- **A fixed 21-color palette**, hand-wobbled ink outlines (Ornstein-Uhlenbeck random walk, not just jitter), 45°-angled scribble hatching, and SVG-native grain via `feTurbulence`
- **A hard style rule**: no straight lines or sharp corners anywhere — every drawn shape is authored as a curve, never a polygon, so it always reads as hand-drawn rather than vector-clean
- **Zero dependencies**: the rendering engine is pure Python stdlib, so the skill runs anywhere Python 3 runs — including sandboxed code-execution environments

The skill lives in [`draw/skills/draw/`](draw/skills/draw/), packaged as a Claude Code plugin ([`draw/`](draw/)) and distributed through this repo's own plugin marketplace; everything else here (this README, the example images, the license) is packaging.

## Before & after: the same prompt, with and without the skill

Ask plain Claude for an SVG and you get clean, flat vector clipart. Ask with claudedraw installed and you get a hand-drawn scribble illustration — same model, same prompt.

| prompt | without the skill | with claudedraw |
|---|---|---|
| `"draw a dog"` | <img src="comparisons/dog-before.png" width="280" alt="Flat vector clipart dog"> | <img src="comparisons/dog-after.png" width="280" alt="Scribble-art dog with hatched fills and wobbly outlines"> |
| `"draw a bearded man with glasses"` | <img src="comparisons/portrait-before.png" width="280" alt="Flat vector avatar of a man"> | <img src="comparisons/portrait-after.png" width="280" alt="Scribble-art portrait of a bearded man with round glasses"> |
| `"draw a city street"` | <img src="comparisons/city-before.png" width="280" alt="Flat vector city skyline with rectangular buildings"> | <img src="comparisons/city-after.png" width="280" alt="Scribble-art city street with wobbly colorful buildings"> |

## Install in Claude Code (plugin marketplace)

This repo is its own plugin marketplace. Inside Claude Code, run:

```
/plugin marketplace add Griffin2/claudedraw
/plugin install draw@claudedraw
```

Or, to install just the bare skill without the plugin system:

```
cp -r draw/skills/draw ~/.claude/skills/draw
```

No pip installs needed — the renderer is stdlib-only. (To preview the SVG output as PNG locally, any SVG rasterizer works, e.g. `cairosvg`.)

## Install in Claude apps (claude.ai / desktop / mobile)

1. Zip the skill folder:
   ```
   git clone https://github.com/Griffin2/claudedraw && cd claudedraw/draw/skills && zip -r draw.zip draw
   ```
2. In claude.ai, go to **Settings → Capabilities**, enable **Code execution**, and upload `draw.zip` under **Skills**.
3. Ask Claude to draw something.

## Usage

Just ask Claude to draw something:

- `"draw a dog"` — no image needed, Claude imagines the composition
- `"draw @path/to/photo.png"` (or attach a photo in the app) — Claude classifies the subject and traces it in the same style

Claude follows the skill's own instructions (`draw/skills/draw/SKILL.md`) end to end: pick a category, author an SVG description of the composition, and render it via `draw.py`, which applies all the styling (fills, wobble, grain) as pure SVG markup.

## How it works

- `draw/skills/draw/SKILL.md` — the instructions Claude reads: palette, composition budget, the wobbly-lines rule, and the step-by-step drawing process (including a one-pass self-verification step when tracing a photo, comparing the render against the source before finishing)
- `draw/skills/draw/instructions/*.md` — composition guidance specific to each of the five categories
- `draw/skills/draw/draw.py` / `canvas.py` — the rendering engine. Claude authors a plain, undecorated SVG (shapes with semantic classes like `fill`, `stroke-sil`, `stroke-int`); `canvas.py` replaces each classed shape with 45°-angled scribble hatching and Ornstein-Uhlenbeck wobble, entirely as SVG markup — there's no rasterization step anywhere in the pipeline

Every image in the gallery above was drawn by the skill itself from a one-line prompt.

## License

MIT — see [LICENSE](LICENSE).
