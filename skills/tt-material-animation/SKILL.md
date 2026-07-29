---
name: tt-material-animation
description: Use when a user wants prompt-only animation direction, visual metaphors, endpoint image prompts, or video prompts driven by a supported tangible material or traditional physical medium, including material animation/材质动画; Halftone Paper-Collage/半调纸拼贴/Halftone Collage; Xerox Punk Collage/复印朋克/施乐拼贴/Xerox Collage; Editorial Minimal Collage/编辑极简拼贴/Minimal Editorial Collage; Handmade Torn-Paper/手工撕纸/Torn-Paper Animation; Risograph Animation/孔版印刷动画/Riso Animation; Soft Clay Stop-Motion/软陶定格/黏土动画/Claymation/Clay Stop-Motion; Felt Textile Stop-Motion/毛毡动画/布艺定格/织物定格/Felt Animation/Textile Stop-Motion; Sand Silhouette Animation/沙画动画/沙粒定格/Sand Animation/Sand Art Animation; and Ink Wash Animation/水墨动画/墨迹动画/Ink Animation/Ink Wash. Do not use for general video-style requests or when the user asks to generate media.
---

# TT Material Animation

把用户指定的实体材质或传统物理媒介转换为经过确认的具体动画工艺、视觉隐喻，以及可直接复制的首尾帧图片 Prompt 与视频 Prompt。只设计 Prompt，不生成媒体。

## 触发边界

- 用户明确指定支持的材质族或具体工艺，或明确要求推荐、比较材质，并且只需要视觉方向、首尾帧 Prompt 或视频 Prompt：使用本 Skill。
- 用户要求实际生成图片或视频：退出本 Skill，改用媒体生成能力。

## 输入与输出

- 输入可以是创意概念、口播或观点，也可以包含已锁定的材质族、具体工艺、视觉命题、首尾状态、时长、画幅和参考素材。
- 输出由当前 Gate 决定：材质工艺候选、视觉隐喻候选，或最终图片 Prompt、视频 Prompt 与上传素材建议。
- 不生成媒体，不创建项目文件，不运行生成模型。

## Required references

- Gate 1 推荐材质工艺前，读取 `references/material-selection.md`。
- 具体工艺确认后，只读取该表 `确认后读取` 列指定的一个材质工艺契约。
- 不要为了比较而读取任何具体工艺文件；不要一次加载全部材质工艺契约。

## 输入完整度路由

先判断用户已经明确决定了什么，不要要求用户重复确认其已锁定的内容：

- 只指定支持的材质族：按 Gate 1 的族内规则推荐具体工艺并等待确认。
- 明确要求推荐或比较材质：按 Gate 1 的跨材质规则推荐具体工艺并等待确认。
- 只有创意概念，未指定支持材质，也未要求推荐材质：请用户指定支持的材质或明确要求材质建议，不进行通用视频风格推荐。
- 已指定支持的具体工艺，但视觉隐喻、开场或结尾仍未确定：进入 Gate 2。
- 已指定支持的具体工艺，并明确核心表达或视觉命题、开场状态、结尾状态：视为工艺与隐喻均已确认，读取对应工艺契约后直接进入 Gate 3。
- 用户提供完整分镜、具体工艺与核心表达时，保留其锁定条件，不另加隐喻候选或改写叙事逻辑。
- 用户指定未登记材质或工艺时，不编造契约；说明当前不支持，只有用户要求替代方案时才推荐最接近的已登记材质。
- 用户明确要求直接生成媒体：退出本 prompt-only 流程，改用实际媒体生成能力。

## Gate 1：确认材质工艺

用户只指定材质族时，只在该族内推荐已登记的具体工艺。用户明确要求推荐或比较材质时，提取主题、情绪、节奏与限制，跨材质族推荐最匹配的 3 个具体工艺，并以 `材质族 → 具体工艺` 标示。单工艺材质族只呈现一个候选，不虚构其他工艺。每种包含：

- 材质族与具体工艺名称
- 推荐理由
- 材质特征
- 色彩方向
- 运动语言
- 与当前想法的结合方式
- 一项主要风险或取舍

输出后停止。此阶段不提供视觉隐喻、图片 Prompt 或视频 Prompt。

用户修改候选时继续停留在 Gate 1。只有用户明确指定支持的具体工艺正式名称或 `material-selection.md` 登记的别名时，才视为工艺已确认；读取表中指定的契约后，按输入完整度路由进入 Gate 2 或 Gate 3。材质族请求始终停留在 Gate 1，即使该族当前只有一个具体工艺。

## Gate 2：确认视觉隐喻

读取所选材质工艺契约，提供 2–3 个方向。每个方向包含：

- 核心意思
- 情绪
- 一句话视觉命题
- 关键主体与物件
- 开场状态
- 结尾状态
- 核心变化动作
- 构图与色彩建议

输出后停止。此阶段不提供图片 Prompt 或视频 Prompt。只有用户明确选择或确认一个隐喻后才能进入 Gate 3；用户输入已经同时明确核心表达、开场和结尾时，视为已完成该确认。

## Gate 3：合并交付

按顺序输出且只输出以下三个一级标题：

1. `图片 Prompt`
2. `视频 Prompt`
3. `建议上传的图片`

两个生成 Prompt 都必须自包含，不得引用"上述材质工艺""已确认的隐喻"或聊天上下文。只保留实现用户意图所需的信息，不擅自增加叙事物件、角色、文字或转折。

信息按以下优先级组织：用户锁定条件、构图与摄影机不变量、首尾状态、核心动作、材质工艺细节、Avoid。发生冲突时保留更高优先级内容。

### 图片 Prompt 内部顺序

把完整图片 Prompt 放在一个独立代码块中，按以下顺序书写：

1. 任务、主题、视觉隐喻、材质工艺、画幅
2. 共享不变量：场景、色彩、材质、纹理、构图、光影、锁定摄影机、构图锚点与落位区域
3. 参考图版式或端点输入方式
4. 开场静态状态
5. 结尾静态状态
6. 文字规则
7. Avoid

图片 Prompt 描述冻结瞬间和视觉状态，不把连续运动过程塞入静帧要求。

### 视频 Prompt 内部顺序

把完整视频 Prompt 放在一个独立代码块中，按以下顺序书写：

1. 任务、主题、视觉隐喻、材质工艺、时长、画幅
2. 参考图的角色与提取方式
3. 场景、色彩、材质、构图、光影与摄影机不变量
4. 按时间或阶段排列的动作
5. 运动语言、节奏与结尾停留
6. 用户需要时提供可选声音 Brief
7. 文字规则
8. Avoid 与端点版式禁令

未确认视频模型支持音频时，把声音要求标为可选声音 Brief，不暗示声音一定会由视频模型生成。

时长遵循用户输入；未指定时约 10 秒。画幅遵循用户输入；未指定时为 9:16。

## 默认端点：一图双帧

除非用户明确要求生成两张图片，输出一个 `two-panel reference sheet` 图片 Prompt：

- 左格是完整的 9:16 开场帧，右格是完整的 9:16 结尾帧。
- 两格等宽等高，整张约 9:8，中间只有共享背景形成的窄 gutter。
- 先定义共享不变量：画幅、锁定摄影机、构图锚点、落位区域、场景、色彩、光影、材质、纹理与文字规则。
- 再分别描述左格与右格的状态差异。
- 左格保留尾帧所需的准确负空间与落位区域。
- 图内没有面板标签、序号、箭头、说明文字或可见边框。

使用以下固定素材命名，避免不同生成阶段的 Image 1 冲突：

- `Source Image A`：用户提供给图片模型的人像、物件或材质素材。
- `Generated Endpoint Sheet`：图片模型依据图片 Prompt 生成的一图双帧参考图。
- `Reference Image 1`：把 `Generated Endpoint Sheet` 上传到视频模型后的名称。

视频 Prompt 必须把 `Reference Image 1` 定义为参考图而非视频画面，提取其左格内部构图作为全屏开场，忽略横向画布、gutter 与分屏结构，按顺序完成变化，再以右格内部构图作为全屏结尾并短暂停留。

视频始终是单一全屏画面。明确包含：

`no split screen, no diptych layout, no side-by-side panels, no gutter, no border, no panel labels, no storyboard sheet visible in the video`

这是模型无关的故事板约定，不保证精确锁定首尾帧。

## 明确例外：双图端点

仅在用户明确说"生成两张图片""分别生成首尾帧"，或指定模型要求两个端点输入时，输出：

- 一个独立、自包含的首帧 Prompt
- 一个独立、自包含的尾帧 Prompt

两个 Prompt 都重复全部共享视觉不变量。将生成的首帧上传到视频模型后称为 `Reference Image 1`，尾帧称为 `Reference Image 2`；视频 Prompt 明确前者是开场端点，后者是结尾端点。

## 建议上传的图片

按生成阶段说明素材，不混用编号：

- 图片生成阶段：列出需要作为 `Source Image A` 等输入的用户素材；无需素材时明确写"无需上传"。
- 视频生成阶段：默认上传图片模型生成的 `Generated Endpoint Sheet`，并在视频 Prompt 中称为 `Reference Image 1`。
- 双图端点模式：上传生成的首帧和尾帧，分别称为 `Reference Image 1` 与 `Reference Image 2`。
- 不建议与用户意图无关的素材，不编造用户已经拥有的图片。

## 状态修订

- 修改材质工艺候选：停留在 Gate 1。
- 修改视觉隐喻：停留在 Gate 2。
- 批量任务只推进已确认条目。
- Gate 3 后修改材质工艺：回到 Gate 1。
- Gate 3 后修改隐喻：回到 Gate 2。
- 只修改措辞或端点格式：直接重写 Gate 3。
- 用户催促不构成跳过确认的授权。

## 边界

- 不调用图片或视频生成工具。
- 不创建媒体、项目目录、contact sheet 或 QA 文件。
- 不运行 API、模型、Python、ffmpeg 或环境检查。
- 不宣称模型具有未确认的端点锁定能力。
- 用户要求直接生成媒体时，改用实际媒体生成能力，不继续本 prompt-only 流程。

## 常见错误

- 用户指定未登记材质或工艺却直接进入 Gate 2：回到输入路由，不混用或临时编造契约。
- Gate 1 就输出故事内容：删除隐喻与 Prompt，只保留当前路由要求的工艺候选；跨材质请求为 3 个，材质族请求只返回该族已登记工艺，单工艺材质族为 1 个。
- Gate 2 未确认就输出 Prompt：回到隐喻候选并停止。
- 默认输出两个图片 Prompt：恢复为一个一图双帧 Prompt。
- 一图双帧进入视频画面：强化抽取单格、全屏化与禁止分屏约束。
- Prompt 依赖聊天上下文：在每个 Prompt 内补齐全部视觉不变量。
- 混用材质工艺契约：只采用已确认具体工艺文件中的视觉签名。
- 用户已给完整方案仍重复提问：按输入完整度路由跳过已完成的确认。
- 素材编号冲突：使用 Source Image、Generated Endpoint Sheet 与 Reference Image 命名。
- Prompt 冗长失焦：按信息优先级删除低优先级装饰，不删用户锁定条件。

## 交付前验证

- 确认当前 Gate，并保留用户已经锁定的条件。
- Gate 1：候选全部来自 `material-selection.md`，数量符合材质路由规则，输出后停止。
- Gate 2：只读取一个已确认工艺契约，提供 2–3 个隐喻，输出后停止。
- Gate 3：只使用三个规定的一级标题；图片和视频 Prompt 均自包含。
- 检查端点模式、素材命名、时长和画幅是否一致。
- 检查视频 Prompt 是否把参考图定义为参考输入，而不是视频中的分屏画面。
- 检查没有调用媒体工具、编造模型能力或遗漏无法满足的用户条件。
