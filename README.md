# tt-material-animation

把用户指定的**实体材质或传统物理媒介**，转成「已确认的具体工艺 + 视觉隐喻 + 可直接复制的首尾帧图片 Prompt 与视频 Prompt」，并在可用时按确认直接生成端点图片。

> 本技能以 Prompt 设计为主。当前会话存在 `image_gen` 且你明确同意时，可以直接生成端点图片；不会生成视频，也不会创建项目目录、contact sheet 或 QA 文件。

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Best with Opus 4.8](https://img.shields.io/badge/Best%20with-Opus%204.8-d97757)
![Harness](https://img.shields.io/badge/Cursor%20%C2%B7%20Claude%20Code%20%C2%B7%20Codex-supported-1f6feb)

[English](README.en.md) · [简体中文](README.md)

<p align="center">
  <img src="assets/examples/halftone-paper-collage.gif" height="260" alt="Halftone Paper-Collage">
  <img src="assets/examples/xerox-punk-collage.gif" height="260" alt="Xerox Punk Collage">
  <img src="assets/examples/soft-clay-stop-motion.gif" height="260" alt="Soft Clay Stop-Motion">
</p>

## 它能做什么

输入一个创意概念、口播或观点，或已锁定的材质族 / 具体工艺 / 视觉命题 / 首尾状态 / 时长 / 画幅 / 参考素材，它会通过三段式确认流程，产出：

- **材质工艺**：从 7 个材质族 / 9 种工艺中推荐最匹配的候选（跨材质推荐 3 个，指定材质族则只在该族内推荐），并说明理由、材质特征、色彩方向、运动语言与取舍；
- **视觉隐喻**：2–3 个方向，每个含核心意思、开场状态、结尾状态与核心变化动作；
- **可直接复制的 Prompt**：自包含的「图片 Prompt」+「视频 Prompt」+「建议上传的图片」清单，模型无关，不依赖聊天上下文；
- **可选端点图片生成**：检测到可调用的 `image_gen` 时，先征得你的同意并确认端点模式，再生成图片；图片确认后才交付视频 Prompt。

## 核心特性

- **首尾帧双端点 Prompt**：不直接生成图片时默认交付「一图双帧」——整张约 9:8 的 two-panel reference sheet，左格为完整开场帧、右格为完整结尾帧。当你明确要求两张图（或目标模型需要双端点输入）时，切换为两个独立 Prompt；直接使用 `image_gen` 时优先推荐两张独立首尾帧，但仍由你确认端点模式。
- **画幅随你定**：默认竖屏 9:16，支持横屏 16:9、方形 1:1 等任意画幅。画幅写进共享不变量，图片两格与视频全屏保持一致；视频 Prompt 内置 `no split screen, no diptych layout, no side-by-side panels…` 版式禁令，确保始终是单一全屏画面。
- **时长随你定**：未指定时约 10 秒；视频 Prompt 按时间 / 阶段拆解动作，含运动语言、节奏与结尾停留。
- **自包含、模型无关**：每个 Prompt 内嵌全部视觉不变量（材质特征、色彩方向、光影、构图、锁定摄影机、Avoid 清单），不引用聊天上下文，可直接粘贴进任意图像 / 视频模型。
- **固定素材命名，跨阶段不冲突**：`Source Image A`（你提供的素材）→ `Generated Endpoint Sheet`（图片模型产出）→ `Reference Image 1`（上传视频模型后的引用名）；双图端点模式另有 `Reference Image 2`。

## 安装

### 方式一：npx skills（推荐）

```bash
# 安装到当前项目（自动识别你的 agent）
npx skills add pbwheel/tt-design

# 或全局安装，对所有项目生效
npx skills add pbwheel/tt-design -g

# 指定 agent
npx skills add pbwheel/tt-design --agent claude-code
npx skills add pbwheel/tt-design --agent cursor

# 先看看仓库里有什么
npx skills add pbwheel/tt-design --list
```

安装位置：Claude Code 写入 `.claude/skills/`，Cursor / Codex 类写入 `.agents/skills/`（加 `-g` 为用户级 `~/` 安装）。

### 方式二：手动复制

把仓库里的 `skills/tt-material-animation/` 整个目录，复制到你的 `.claude/skills/` 或 `.agents/skills/` 下即可。

### 方式三：把仓库 URL 丢给 agent

直接把下面这句话发给 agent，让它自己读取技能：

> Read https://github.com/pbwheel/tt-design and follow its `skills/tt-material-animation/SKILL.md` to turn this material-animation idea into approved image and video prompts: 「……」

## 工作原理

技能本体位于 `skills/tt-material-animation/`：

```
skills/tt-material-animation/
├── SKILL.md                  # 入口：编排整体流程
├── references/
│   ├── material-selection.md  # 材质总表 + 路由规则
│   └── materials/            # 各材质工艺的视觉契约（按需只读一个）
│       ├── collage/
│       ├── paper-craft/
│       ├── printmaking/
│       ├── clay/
│       ├── felt-textile/
│       ├── sand-granular/
│       └── ink-wet-media/
├── agents/
│   └── openai.yaml            # 平台接口描述（对其它 harness 无害）
└── evals/
    └── evals.md              # 触发/非触发用例与边界断言
```

当你提出需求时，agent 读取 `SKILL.md`，按**输入完整度路由**判断你已经锁定了什么，然后走三段式 Gate：

- **Gate 1 · 确认材质工艺**：只在你指定材质族或要求推荐时推荐候选，输出后停下等你确认；
- **Gate 2 · 确认视觉隐喻**：读取对应工艺契约，给 2–3 个隐喻方向，输出后停下；
- **Gate 3 · 图片与视频交付**：没有 `image_gen` 或你拒绝直接生成时，仍一次输出「图片 Prompt / 视频 Prompt / 建议上传的图片」；有 `image_gen` 且你同意时，先生成并确认图片，再输出「视频 Prompt / 建议上传的图片」。

每一步都有明确的「停止并等待确认」边界。非直接生成分支默认采用**一图双帧（two-panel endpoint sheet）**；直接生成分支推荐两张独立首尾帧，并在图片确认前禁止提前交付视频 Prompt。

## 材质目录

| 材质族 | 具体工艺 | 常见别名 | 最适合 | 主要取舍 |
| --- | --- | --- | --- | --- |
| Paper & Photo Collage / 纸张摄影拼贴 | Halftone Paper-Collage | 半调纸拼贴 | 隐喻、观点、荒诞反转 | 物件过多会削弱隐喻 |
| Paper & Photo Collage / 纸张摄影拼贴 | Xerox Punk Collage | 复印朋克、施乐拼贴 | 焦虑、反叛、信息过载 | 容易失控或难以阅读 |
| Paper & Photo Collage / 纸张摄影拼贴 | Editorial Minimal Collage | 编辑极简拼贴 | 品牌、哲思、克制表达 | 冲击力依赖概念本身 |
| Paper Craft / 纸艺 | Handmade Torn-Paper | 手工撕纸 | 温暖、治愈、童趣 | 不适合冷硬科技质感 |
| Printmaking / 版画与印刷 | Risograph Animation | 孔版印刷动画 | 独立出版、艺术实验 | 复杂写实内容会变浑浊 |
| Clay / 黏土 | Soft Clay Stop-Motion | 软陶定格、黏土动画 | 可爱、诙谐、触感变化 | 容易生成光滑 CGI |
| Felt & Textile / 毛毡与织物 | Felt Textile Stop-Motion | 毛毡动画、布艺定格 | 治愈、亲密、童趣 | 容易扁平化或布料失控 |
| Sand & Granular / 沙粒与颗粒 | Sand Silhouette Animation | 沙画动画、沙粒定格 | 记忆、消逝、时间 | 容易变成烟雾或液体 |
| Ink & Wet Media / 水墨与湿性媒介 | Ink Wash Animation | 水墨动画、墨迹动画 | 情绪、诗意、记忆 | 容易退化成普通流体特效 |

## 效果展示

9 种已登记工艺，一一对应：

<table align="center">
  <tr>
    <td align="center"><img src="assets/examples/halftone-paper-collage.gif" width="230" alt="Halftone Paper-Collage"><br><sub><b>Halftone Paper-Collage</b><br>半调纸拼贴</sub></td>
    <td align="center"><img src="assets/examples/xerox-punk-collage.gif" width="230" alt="Xerox Punk Collage"><br><sub><b>Xerox Punk Collage</b><br>复印朋克</sub></td>
    <td align="center"><img src="assets/examples/editorial-minimal-collage.gif" width="230" alt="Editorial Minimal Collage"><br><sub><b>Editorial Minimal Collage</b><br>编辑极简拼贴</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/examples/handmade-torn-paper.gif" width="230" alt="Handmade Torn-Paper"><br><sub><b>Handmade Torn-Paper</b><br>手工撕纸</sub></td>
    <td align="center"><img src="assets/examples/risograph-animation.gif" width="230" alt="Risograph Animation"><br><sub><b>Risograph Animation</b><br>孔版印刷动画</sub></td>
    <td align="center"><img src="assets/examples/soft-clay-stop-motion.gif" width="230" alt="Soft Clay Stop-Motion"><br><sub><b>Soft Clay Stop-Motion</b><br>软陶定格</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/examples/felt-textile-stop-motion.gif" width="230" alt="Felt Textile Stop-Motion"><br><sub><b>Felt Textile Stop-Motion</b><br>毛毡动画</sub></td>
    <td align="center"><img src="assets/examples/sand-silhouette-animation.gif" width="230" alt="Sand Silhouette Animation"><br><sub><b>Sand Silhouette Animation</b><br>沙画动画</sub></td>
    <td align="center"><img src="assets/examples/ink-wash-animation.gif" width="230" alt="Ink Wash Animation"><br><sub><b>Ink Wash Animation</b><br>水墨动画</sub></td>
  </tr>
</table>

## 使用示例

输入：

> 我想用「软陶定格」做一个关于「信息焦虑，想按下暂停键」的 8 秒竖屏短视频。

产出（节选）：经过 Gate 1 确认 Soft Clay Stop-Motion → Gate 2 确认「红色 PAUSE 标签被捏成小门帘」隐喻 → Gate 3 交付自包含的图片 Prompt（一图双帧）与视频 Prompt，并说明「图片阶段无需上传素材；视频阶段上传生成的 Endpoint Sheet 作为 Reference Image 1」。

完整示例见 [`assets/examples/`](assets/examples/)。

## 边界

- 只有当前会话存在 `image_gen`，且你明确同意生成并确认端点模式时，才调用图片生成工具；
- 不调用视频生成工具，不生成视频；
- 不创建项目目录、contact sheet 或 QA 文件；
- 不通过 shell、环境变量、Python 或 API 探测宿主或工具；
- 不宣称模型具有未确认的端点锁定能力；
- 当你明确要求生成视频时，请改用实际视频生成能力。

## License

[MIT](LICENSE) · Copyright (c) 2026 pbwheel。

## 参考的开源项目

本技能的「纸张摄影拼贴（Paper & Photo Collage）」材质族与三闸门确认流程，在设计思路上参考了以下开源项目：

| 项目 | 说明 | 主要启发 |
| --- | --- | --- |
| [gbro-collage-broll](https://github.com/pyang5166/gbro-collage-broll) | 半调纸拼贴 B-roll 生成 skill：三闸门审批，Gemini Omni Flash 首尾帧组装动画 | 三阶段「隐喻确认 → 静帧确认 → 视频生成」审批机制；半调纸拼贴的视觉语言与逐件滑入组装的定格质感 |
