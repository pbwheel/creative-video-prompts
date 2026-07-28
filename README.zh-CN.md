# creative-video-prompts

把短视频想法，转成「已确认的视觉方向 + 可直接复制的首尾帧图片 Prompt 与视频 Prompt」。

> 本技能**只设计 Prompt，不生成任何媒体**。它不调用图片或视频生成工具，不创建项目目录或媒体文件——你拿到的就是一段可直接粘贴到图像/视频模型里的文字。

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Best with Opus 4.8](https://img.shields.io/badge/Best%20with-Opus%204.8-d97757)
![Harness](https://img.shields.io/badge/Cursor%20%C2%B7%20Claude%20Code%20%C2%B7%20Codex-supported-1f6feb)

[English](README.md) · [简体中文](README.zh-CN.md) · [更新日志](CHANGELOG.zh.md)

## 它能做什么

输入一句短视频想法（"信息焦虑，想按下暂停键"）、一个观点、一句台词，或一个抽象概念，它会通过三段式确认流程，产出：

- **视觉风格**：从 8 个风格族内推荐最匹配的候选，并说明理由、视觉特征、色彩方向、运动语言与取舍；
- **视觉隐喻**：2–3 个方向，每个含核心意思、开场状态、结尾状态与核心变化动作；
- **可直接复制的 Prompt**：自包含的「图片 Prompt」+「视频 Prompt」+「建议上传的图片」清单，模型无关，不依赖聊天上下文。

## 安装

### 方式一：npx skills（推荐）

```bash
# 安装到当前项目（自动识别你的 agent）
npx skills add pbwheel/creative-video-prompts

# 或全局安装，对所有项目生效
npx skills add pbwheel/creative-video-prompts -g

# 指定 agent
npx skills add pbwheel/creative-video-prompts --agent claude-code
npx skills add pbwheel/creative-video-prompts --agent cursor

# 先看看仓库里有什么
npx skills add pbwheel/creative-video-prompts --list
```

安装位置：Claude Code 写入 `.claude/skills/`，Cursor / Codex 类写入 `.agents/skills/`（加 `-g` 为用户级 `~/` 安装）。

### 方式二：手动复制

把仓库里的 `skills/creative-video-prompts/` 整个目录，复制到你的 `.claude/skills/` 或 `.agents/skills/` 下即可。

### 方式三：把仓库 URL 丢给 agent

直接把下面这句话发给 agent，让它自己读取技能：

> Read https://github.com/pbwheel/creative-video-prompts and follow its `skills/creative-video-prompts/SKILL.md` to turn this short-video idea into approved image and video prompts: 「……」

## 工作原理

技能本体位于 `skills/creative-video-prompts/`：

```
skills/creative-video-prompts/
├── SKILL.md                  # 入口：编排整体流程
├── references/
│   ├── style-selection.md     # 风格总表 + 路由规则
│   └── styles/                # 各风格的视觉契约（按需只读一个）
│       ├── collage/
│       ├── paper-craft/
│       ├── printmaking/
│       ├── photomontage/
│       ├── clay/
│       └── felt-textile/
└── agents/
    └── openai.yaml            # 平台接口描述（对其它 harness 无害）
```

当你提出需求时，agent 读取 `SKILL.md`，按**输入完整度路由**判断你已经锁定了什么，然后走三段式 Gate：

- **Gate 1 · 确认视觉风格**：只在你只给想法时推荐 3 个候选（指定风格族则只在该族内推荐），输出后停下等你确认；
- **Gate 2 · 确认视觉隐喻**：读取对应风格契约，给 2–3 个隐喻方向，输出后停下；
- **Gate 3 · 合并交付**：只输出「图片 Prompt / 视频 Prompt / 建议上传的图片」三个一级标题，两个 Prompt 必须自包含。

每一步都有明确的「停止并等待确认」边界，且默认采用**一图双帧（two-panel endpoint sheet）**约定：一张图里左格是开场帧、右格是结尾帧，上传视频模型后抽取单格做全屏连续变化，避免分屏穿帮。

## 风格目录

| 风格族 | 具体风格 | 常见别名 | 最适合 | 主要取舍 |
| --- | --- | --- | --- | --- |
| Collage / 拼贴 | Halftone Paper-Collage | 半调纸拼贴 | 隐喻、观点、荒诞反转 | 物件过多会削弱隐喻 |
| Collage / 拼贴 | Xerox Punk Collage | 复印朋克、施乐拼贴 | 焦虑、反叛、信息过载 | 容易失控或难以阅读 |
| Collage / 拼贴 | Editorial Minimal Collage | 编辑极简拼贴 | 品牌、哲思、克制表达 | 冲击力依赖概念本身 |
| Paper Craft / 纸艺 | Handmade Torn-Paper | 手工撕纸 | 温暖、治愈、童趣 | 不适合冷硬科技质感 |
| Printmaking / 印刷 | Risograph Animation | 孔版印刷动画 | 独立出版、艺术实验 | 复杂写实内容会变浑浊 |
| Photomontage / 摄影蒙太奇 | Surreal Photo Montage | 超现实摄影蒙太奇 | 梦境、意识流、第一眼奇观 | 端点一致性较难控制 |
| Clay / 黏土 | Soft Clay Stop-Motion | 软陶定格、黏土动画 | 可爱、诙谐、触感变化 | 容易生成光滑 CGI |
| Felt & Textile / 毛毡与织物 | Felt Textile Stop-Motion | 毛毡动画、布艺拼贴 | 治愈、亲密、童趣 | 容易扁平化或布料失控 |

## 使用示例

输入：

> 我想做一个关于「信息焦虑，想按下暂停键」的 15 秒竖屏短视频。

产出（节选）：经过 Gate 1 推荐 Halftone Paper-Collage → Gate 2 确认「红色 PAUSE 标签拉下帘幕」隐喻 → Gate 3 交付自包含的图片 Prompt（一图双帧）与视频 Prompt，并说明「图片阶段无需上传素材；视频阶段上传生成的 Endpoint Sheet 作为 Reference Image 1」。

完整示例见 [`assets/examples/`](assets/examples/)。

## 边界

- 不调用图片或视频生成工具；
- 不创建媒体、项目目录、contact sheet 或 QA 文件；
- 不运行 API、模型、Python、ffmpeg 或环境检查；
- 不宣称模型具有未确认的端点锁定能力；
- 当你明确要求直接生成媒体时，请改用实际媒体生成能力，本技能会退出 prompt-only 流程。

## License

[MIT](LICENSE) · Copyright (c) 2026 pbwheel。
