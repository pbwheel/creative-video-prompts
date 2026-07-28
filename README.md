# creative-video-prompts

Turn a short-video idea into **approved visual direction + copy-ready first/last-frame image prompts and a video prompt**.

> This skill **designs prompts only — it generates no media**. It never calls image or video generation tools and creates no project or media files. What you get is plain text you can paste straight into an image/video model.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Best with Opus 4.8](https://img.shields.io/badge/Best%20with-Opus%204.8-d97757)
![Harness](https://img.shields.io/badge/Cursor%20%C2%B7%20Claude%20Code%20%C2%B7%20Codex-supported-1f6feb)

[English](README.md) · [简体中文](README.zh-CN.md) · [Changelog](CHANGELOG.md)

## What it does

Give it a short-video idea ("information anxiety, I want to hit pause"), an opinion, a spoken line, or an abstract concept. Through a three-gate confirmation flow it produces:

- **Visual style**: recommends the best-matching candidates from 8 style families, with reasoning, visual traits, color direction, motion language, and trade-offs;
- **Visual metaphor**: 2–3 directions, each with a core meaning, opening state, ending state, and key change action;
- **Copy-ready prompts**: self-contained **Image Prompt** + **Video Prompt** + **images-to-upload** list, model-agnostic and free of chat-context dependencies.

## Install

### Option 1: npx skills (recommended)

```bash
# Install into the current project (auto-detects your agent)
npx skills add pbwheel/creative-video-prompts

# Or install globally, for every project
npx skills add pbwheel/creative-video-prompts -g

# Target a specific agent
npx skills add pbwheel/creative-video-prompts --agent claude-code
npx skills add pbwheel/creative-video-prompts --agent cursor

# Just list what's in the repo first
npx skills add pbwheel/creative-video-prompts --list
```

Install path: `.claude/skills/` for Claude Code, `.agents/skills/` for Cursor / Codex-style agents (add `-g` for user-level `~/` install).

### Option 2: Manual copy

Copy the `skills/creative-video-prompts/` directory from this repo into your `.claude/skills/` or `.agents/skills/`.

### Option 3: Hand the repo URL to your agent

Paste this to your agent and let it fetch the skill itself:

> Read https://github.com/pbwheel/creative-video-prompts and follow its `skills/creative-video-prompts/SKILL.md` to turn this short-video idea into approved image and video prompts: "…"

## How it works

The skill lives in `skills/creative-video-prompts/`:

```
skills/creative-video-prompts/
├── SKILL.md                  # Entry point — orchestrates the whole flow
├── references/
│   ├── style-selection.md     # Master style table + routing rules
│   └── styles/                # Per-style visual contracts (read one on demand)
│       ├── collage/
│       ├── paper-craft/
│       ├── printmaking/
│       ├── photomontage/
│       ├── clay/
│       └── felt-textile/
└── agents/
    └── openai.yaml            # Platform interface descriptor (harmless to other harnesses)
```

On request, the agent reads `SKILL.md`, routes by **input completeness** (what you've already locked), then walks three gates:

- **Gate 1 · Confirm visual style**: recommends 3 candidates when you only have an idea (or stays within one family if you named one), then stops for confirmation;
- **Gate 2 · Confirm visual metaphor**: reads the chosen style contract, offers 2–3 metaphor directions, then stops;
- **Gate 3 · Merge & deliver**: outputs only three top-level sections — `Image Prompt` / `Video Prompt` / `Images to upload` — both prompts fully self-contained.

Each gate has an explicit "stop and wait for confirmation" boundary. By default it uses the **two-panel endpoint sheet** convention: one image where the left cell is the opening frame and the right cell is the ending frame; once uploaded to the video model, a single cell is extracted for a full-screen continuous transformation, avoiding split-screen leakage.

## Style catalog

| Family | Style | Aliases | Best for | Main trade-off |
| --- | --- | --- | --- | --- |
| Collage | Halftone Paper-Collage | halftone collage | metaphor, opinion, absurd twist | too many objects weaken the metaphor |
| Collage | Xerox Punk Collage | xerox collage | anxiety, rebellion, info overload | can get out of control / hard to read |
| Collage | Editorial Minimal Collage | minimal editorial | brand, philosophy, restraint | impact depends on the concept itself |
| Paper Craft | Handmade Torn-Paper | torn-paper | warm, healing, childlike | not for cold tech aesthetics |
| Printmaking | Risograph Animation | riso animation | indie publishing, art experiment | complex realistic content gets muddy |
| Photomontage | Surreal Photo Montage | surreal montage | dream, stream-of-consciousness | endpoint consistency is hard to control |
| Clay | Soft Clay Stop-Motion | claymation | cute, witty, tactile change | easily becomes smooth CGI |
| Felt & Textile | Felt Textile Stop-Motion | felt animation | healing, intimate, childlike | easily flattens or simulates fabric poorly |

## Example

Input:

> I want a 15-second vertical short about "information anxiety, I want to hit pause".

Output (excerpt): Gate 1 recommends Halftone Paper-Collage → Gate 2 confirms the "red PAUSE tab pulls down like a curtain" metaphor → Gate 3 delivers a self-contained image prompt (two-panel sheet) and video prompt, noting "no user asset needed for the image stage; upload the generated Endpoint Sheet as Reference Image 1 for the video stage."

Full examples: [`assets/examples/`](assets/examples/).

## Boundaries

- Never calls image or video generation tools;
- Creates no media, project directories, contact sheets, or QA files;
- Runs no API, model, Python, ffmpeg, or environment checks;
- Makes no claims about endpoint-locking abilities the model hasn't confirmed;
- When you explicitly ask to generate media, switch to actual media-generation capability — this skill exits its prompt-only flow.

## License

[MIT](LICENSE) · Copyright (c) 2026 pbwheel.
