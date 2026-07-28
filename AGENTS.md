# AGENTS.md

Guidance for AI coding agents (Claude Code, Cursor, Codex, etc.) working in this repository. Read this before editing anything.

## What this repo is

This is a **portable, prompt-only Agent Skill** that turns short-video ideas into approved visual direction plus copy-ready first/last-frame **image prompts** and **video prompts**. It is packaged for installation via `npx skills add pbwheel/creative-video-prompts`.

**Hard boundary:** the skill *designs prompts only*. It never calls image/video generation tools, never generates media, never creates project directories, contact sheets, or QA files. Preserve this boundary in every change.

## Repository layout

```
creative-video-prompts/
├── AGENTS.md                 # this file
├── LICENSE                   # MIT, holder: pbwheel
├── README.zh-CN.md           # primary documentation (Chinese)
├── README.md                 # English mirror
├── CHANGELOG.zh.md           # Chinese changelog
├── CHANGELOG.md              # English changelog
├── package.json              # version + metadata only (no build step)
├── .gitignore
├── assets/examples/          # sample Gate-3 outputs (text, no media)
└── skills/
    └── creative-video-prompts/   # the skill itself (npx skills locates it here)
        ├── SKILL.md               # entry point + three-gate flow
        ├── references/
        │   ├── style-selection.md  # master style table + routing rules
        │   └── styles/<family>/<style>.md   # per-style visual contracts
        └── agents/
            └── openai.yaml         # platform interface descriptor
```

## Editing the skill

### `SKILL.md`
- Entry point. Defines the **input-completeness routing** and the three gates:
  - **Gate 1** confirm visual style → stops for confirmation.
  - **Gate 2** confirm visual metaphor → stops for confirmation.
  - **Gate 3** merge & deliver (`Image Prompt` / `Video Prompt` / `Images to upload`), both prompts fully self-contained.
- Keep the "stop and wait for confirmation" discipline. Do not skip gates even if the user rushes.
- The default endpoint is the **two-panel endpoint sheet** (one image, left = opening frame, right = ending frame). The explicit "dual-image endpoint" exception exists only when the user asks for two images.

### Style contracts — `references/styles/<family>/<style>.md`
Each contract defines the visual signature for one specific style using these sections: `Signature`, `Color/light/composition`, `Motion`, `Endpoint design`, `Prompt requirements`, `Avoid`. Only read a contract after its style is confirmed (see routing).

### `references/style-selection.md` — the routing table
One row per supported style. Columns: 风格族 (family), 具体风格 (style), 常见别名 (aliases — used as triggers), 最适合 (best for), 视觉特征, 色彩方向, 运动语言, 主要取舍, 确认后读取 (path to the contract file). This is the single source of truth for what styles exist.

### `agents/openai.yaml`
Platform interface descriptor (display name, short description, default prompt). Harmless to other harnesses; keep it in sync if you rename the skill.

## Conventions

- **Language:** skill content is Chinese. Keep it Chinese. Add English aliases to the routing table only where they aid discovery.
- **Prompt-only:** never add steps that call tools, generate media, or create files/directories.
- **Don't pre-load:** never read a style contract "for comparison" or load all contracts at once. Load only the one referenced by `确认后读取` after confirmation.
- **Self-contained prompts:** every delivered image/video prompt must embed all visual invariants; never depend on chat context.
- **Gate discipline:** preserve the explicit stop-and-confirm boundaries in `SKILL.md`.

## Adding a new visual style

1. Create `references/styles/<family>/<style-slug>.md` with the standard sections (Signature, Color/light/composition, Motion, Endpoint design, Prompt requirements, Avoid).
2. Add one row to `references/style-selection.md` with its family, canonical name, Chinese + English aliases (these are triggers), best-for, traits, color, motion, trade-off, and the `确认后读取` path.
3. Make aliases discoverable — include both Chinese and English forms users are likely to say.
4. Do **not** modify `SKILL.md`'s trigger `description` frontmatter unless the new style needs a new activation keyword.

## Documentation

- `README.zh-CN.md` is the primary doc; `README.md` is its English mirror. Keep both in sync when you change capabilities or the style table.
- Update `CHANGELOG.zh.md` and `CHANGELOG.md` together on every user-facing change.
- Example outputs live in `assets/examples/` as **text only** (no generated images). Regenerate them if the Gate-3 format changes.

## Releasing

- Bump `"version"` in `package.json` following semver.
- Add matching entries to both changelogs.
- Commit with a clear message, then `git push` to `main`.
- Tagging releases is optional but recommended: `git tag vX.Y.Z && git push --tags`.

## License

MIT. Keep `LICENSE` and its copyright holder (`pbwheel`) intact. Do not introduce code with incompatible licenses.
