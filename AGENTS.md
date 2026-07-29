# AGENTS.md

Guidance for AI coding agents (Claude Code, Cursor, Codex, etc.) working in this repository. Read this before editing anything.

## What this repo is

This is a **portable, prompt-only Agent Skill** that turns a user-specified tangible material or traditional physical medium into an approved material technique, visual metaphor, and copy-ready first/last-frame **image prompts** and **video prompts**. It is packaged for installation via `npx skills add pbwheel/tt-design`.

**Hard boundary:** the skill *designs prompts only*. It never calls image/video generation tools, never generates media, never creates project directories, contact sheets, or QA files. Preserve this boundary in every change.

## Repository layout

```
tt-design/
├── AGENTS.md                 # this file
├── LICENSE                   # MIT, holder: pbwheel
├── README.md                 # primary documentation (Chinese, GitHub default render)
├── README.en.md              # English mirror
├── package.json              # version + metadata only (no build step)
├── .gitignore
├── assets/examples/          # sample Gate-3 outputs (example-*.md) + demo GIFs shown in the READMEs
└── skills/
    └── tt-material-animation/   # the skill itself (npx skills locates it here)
        ├── SKILL.md               # entry point + three-gate flow
        ├── references/
        │   ├── material-selection.md  # master material table + routing rules
        │   └── materials/<family>/<technique>.md   # per-material visual contracts
        ├── agents/
        │   └── openai.yaml         # platform interface descriptor
        └── evals/
            └── evals.md           # trigger / non-trigger cases and boundary assertions
```

## Editing the skill

### `SKILL.md`
- Entry point. Defines the **input-completeness routing** and the three gates:
  - **Gate 1** confirm material technique → stops for confirmation.
  - **Gate 2** confirm visual metaphor → stops for confirmation.
  - **Gate 3** merge & deliver (`Image Prompt` / `Video Prompt` / `Images to upload`), both prompts fully self-contained.
- Keep the "stop and wait for confirmation" discipline. Do not skip gates even if the user rushes.
- The default endpoint is the **two-panel endpoint sheet** (one image, left = opening frame, right = ending frame). The explicit "dual-image endpoint" exception exists only when the user asks for two images.

### Material contracts — `references/materials/<family>/<technique>.md`
Each contract defines the visual signature for one specific material technique using these sections: `Signature`, `Color, light, and composition`, `Motion`, `Endpoint design`, `Prompt requirements`, `Avoid`, `Failure correction`. Only read a contract after its technique is confirmed (see routing).

### `references/material-selection.md` — the routing table
One row per supported material. Columns: 材质族 (family), 具体工艺 (technique), 常见别名 (aliases — used as triggers), 最适合 (best for), 材质特征 (material traits), 色彩方向 (color), 运动语言 (motion), 主要取舍 (trade-off), 确认后读取 (path to the contract file). This is the single source of truth for what materials exist.

### `agents/openai.yaml`
Platform interface descriptor (display name, short description, default prompt). Harmless to other harnesses; keep it in sync if you rename the skill.

## Conventions

- **Language:** skill content is Chinese. Keep it Chinese. Add English aliases to the routing table only where they aid discovery.
- **Prompt-only:** never add steps that call tools, generate media, or create files/directories.
- **Don't pre-load:** never read a material contract "for comparison" or load all contracts at once. Load only the one referenced by `确认后读取` after confirmation.
- **Self-contained prompts:** every delivered image/video prompt must embed all visual invariants; never depend on chat context.
- **Gate discipline:** preserve the explicit stop-and-confirm boundaries in `SKILL.md`.

## Adding a new material technique

1. Create `references/materials/<family>/<technique-slug>.md` with the standard sections (Signature; Color, light, and composition; Motion; Endpoint design; Prompt requirements; Avoid; Failure correction).
2. Add one row to `references/material-selection.md` with its family, canonical name, Chinese + English aliases (these are triggers), best-for, traits, color, motion, trade-off, and the `确认后读取` path.
3. Make aliases discoverable — include both Chinese and English forms users are likely to say.
4. Do **not** modify `SKILL.md`'s trigger `description` frontmatter unless the new technique needs a new activation keyword.

## Documentation

- `README.md` is the primary doc (Chinese, the file GitHub renders by default); `README.en.md` is its English mirror. Keep both in sync when you change capabilities or the material table.
- Example outputs live in `assets/examples/`: `example-*.md` are sample Gate-3 text outputs (regenerate them if the Gate-3 format changes); the `*.gif` files are demo clips embedded in the READMEs — keep the GIF filenames stable, or update both READMEs when they change.

## Releasing

- Bump `"version"` in `package.json` following semver.
- Record user-facing changes in **commit messages** (and optionally annotated tags); there is no `CHANGELOG` file — the git history is the changelog.
- Commit with a clear message, then `git push` to `main`.
- Tagging releases is recommended: `git tag vX.Y.Z && git push --tags`.

## License

MIT. Keep `LICENSE` and its copyright holder (`pbwheel`) intact. Do not introduce code with incompatible licenses.
