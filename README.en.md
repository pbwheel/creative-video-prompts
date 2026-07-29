# tt-material-animation

Turn a user-specified **tangible material or traditional physical medium** into **approved material technique, visual metaphor, and copy-ready first/last-frame image prompts and a video prompt**.

> This skill **designs prompts only — it generates no media**. It never calls image or video generation tools and creates no project or media files. What you get is plain text you can paste straight into an image/video model.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Best with Opus 4.8](https://img.shields.io/badge/Best%20with-Opus%204.8-d97757)
![Harness](https://img.shields.io/badge/Cursor%20%C2%B7%20Claude%20Code%20%C2%B7%20Codex-supported-1f6feb)

[English](README.en.md) · [简体中文](README.md)

## What it does

Give it a creative concept, spoken line, or opinion, or already-locked material family / concrete technique / visual proposition / opening & ending states / duration / aspect ratio / reference asset. Through a three-gate confirmation flow it produces:

- **Material technique**: recommends the best-matching candidates from 9 material families/techniques (3 across families, or within one family if you named it), with reasoning, material traits, color direction, motion language, and trade-offs;
- **Visual metaphor**: 2–3 directions, each with a core meaning, opening state, ending state, and key change action;
- **Copy-ready prompts**: self-contained **Image Prompt** + **Video Prompt** + **images-to-upload** list, model-agnostic and free of chat-context dependencies.

## Install

### Option 1: npx skills (recommended)

```bash
# Install into the current project (auto-detects your agent)
npx skills add pbwheel/tt-design

# Or install globally, for every project
npx skills add pbwheel/tt-design -g

# Target a specific agent
npx skills add pbwheel/tt-design --agent claude-code
npx skills add pbwheel/tt-design --agent cursor

# Just list what's in the repo first
npx skills add pbwheel/tt-design --list
```

Install path: `.claude/skills/` for Claude Code, `.agents/skills/` for Cursor / Codex-style agents (add `-g` for user-level `~/` install).

### Option 2: Manual copy

Copy the `skills/tt-material-animation/` directory from this repo into your `.claude/skills/` or `.agents/skills/`.

### Option 3: Hand the repo URL to your agent

Paste this to your agent and let it fetch the skill itself:

> Read https://github.com/pbwheel/tt-design and follow its `skills/tt-material-animation/SKILL.md` to turn this material-animation idea into approved image and video prompts: "…"

## How it works

The skill lives in `skills/tt-material-animation/`:

```
skills/tt-material-animation/
├── SKILL.md                  # Entry point — orchestrates the whole flow
├── references/
│   ├── material-selection.md  # Master material table + routing rules
│   └── materials/            # Per-material visual contracts (read one on demand)
│       ├── collage/
│       ├── paper-craft/
│       ├── printmaking/
│       ├── clay/
│       ├── felt-textile/
│       ├── sand-granular/
│       └── ink-wet-media/
├── agents/
│   └── openai.yaml            # Platform interface descriptor (harmless to other harnesses)
└── evals/
    └── evals.md              # Trigger / non-trigger cases and boundary assertions
```

On request, the agent reads `SKILL.md`, routes by **input completeness** (what you've already locked), then walks three gates:

- **Gate 1 · Confirm material technique**: recommends candidates when you name a family or ask for recommendations, then stops for confirmation;
- **Gate 2 · Confirm visual metaphor**: reads the chosen technique contract, offers 2–3 metaphor directions, then stops;
- **Gate 3 · Merge & deliver**: outputs only three top-level sections — `Image Prompt` / `Video Prompt` / `Images to upload` — both prompts fully self-contained.

Each gate has an explicit "stop and wait for confirmation" boundary. By default it uses the **two-panel endpoint sheet** convention: one image where the left cell is the opening frame and the right cell is the ending frame; once uploaded to the video model, a single cell is extracted for a full-screen continuous transformation, avoiding split-screen leakage.

## Material catalog

| Family | Technique | Aliases | Best for | Main trade-off |
| --- | --- | --- | --- | --- |
| Paper & Photo Collage | Halftone Paper-Collage | halftone collage | metaphor, opinion, absurd twist | too many objects weaken the metaphor |
| Paper & Photo Collage | Xerox Punk Collage | xerox collage | anxiety, rebellion, info overload | can get out of control / hard to read |
| Paper & Photo Collage | Editorial Minimal Collage | minimal editorial | brand, philosophy, restraint | impact depends on the concept itself |
| Paper Craft | Handmade Torn-Paper | torn-paper | warm, healing, childlike | not for cold tech aesthetics |
| Printmaking | Risograph Animation | riso animation | indie publishing, art experiment | complex realistic content gets muddy |
| Clay | Soft Clay Stop-Motion | claymation | cute, witty, tactile change | easily becomes smooth CGI |
| Felt & Textile | Felt Textile Stop-Motion | felt animation | healing, intimate, childlike | easily flattens or simulates fabric poorly |
| Sand & Granular | Sand Silhouette Animation | sand animation | memory, fading, time | easily becomes smoke or liquid |
| Ink & Wet Media | Ink Wash Animation | ink wash | emotion, poetry, memory | easily degrades to generic fluid FX |

## Example

Input:

> I want an 8-second vertical short in "Soft Clay Stop-Motion" about "information anxiety, I want to hit pause".

Output (excerpt): Gate 1 confirms Soft Clay Stop-Motion → Gate 2 confirms the "red PAUSE tab pinched into a little door curtain" metaphor → Gate 3 delivers a self-contained image prompt (two-panel sheet) and video prompt, noting "no user asset needed for the image stage; upload the generated Endpoint Sheet as Reference Image 1 for the video stage."

Full examples: [`assets/examples/`](assets/examples/).

## Boundaries

- Never calls image or video generation tools;
- Creates no media, project directories, contact sheets, or QA files;
- Runs no API, model, Python, ffmpeg, or environment checks;
- Makes no claims about endpoint-locking abilities the model hasn't confirmed;
- When you explicitly ask to generate media, switch to actual media-generation capability — this skill exits its prompt-only flow.

## License

[MIT](LICENSE) · Copyright (c) 2026 pbwheel.
