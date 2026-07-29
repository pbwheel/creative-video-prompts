# 示例 3 · Sand Silhouette Animation

> 输入想法：「用沙画表现『记忆的消逝』，12 秒竖屏。」

下面是从 Gate 1（确认 Sand Silhouette Animation）→ Gate 2（确认隐喻）→ Gate 3 交付后，**技能实际产出的文字**（仅示意，未调用任何生成工具）。

---

## 图片 Prompt

```text
[two-panel reference sheet — 约 9:8]

共享不变量：
- 画幅：左/右格均为 9:16；锁定摄影机平视、居中锚点。
- 材质：单色沙粒，与深色底面保持清晰明度差，可见颗粒堆积密度。
- 光影：顶侧柔光，沙粒边缘有细微高光。

左格（开场帧）：一双手的沙画剪影清晰完整，掌心托着一座微缩沙堡。

右格（结尾帧）：同一双手的剪影，沙堡已被扫开，只余几道被风带走的沙痕与空荡的底面。

图内无面板标签、无箭头、无边框。
```

## 视频 Prompt

```text
[单一全屏视频，12 秒，9:16]
Reference Image 1 = 生成的 Endpoint Sheet；提取其左格内部构图作为全屏开场。

场景不变量：单色沙粒、深色底面、清晰明度差、顶侧柔光。

动作（按阶段）：
- 0–4s：沙堡轮廓被指尖缓缓抚平，颗粒向四周迁移。
- 4–9s：整座沙堡被扫开，沙痕左右流动后逐渐稀疏。
- 9–12s：底面归于空荡，仅留一道被风带走的沙痕，结尾停留约 2s。

运动语言：铺撒、扫开、聚拢、刮除、颗粒迁移。

Avoid：smoke, liquid morphing, weightless particles, CGI gloss。

no split screen, no diptych layout, no side-by-side panels, no gutter, no border, no panel labels, no storyboard sheet visible in the video。
```

## 建议上传的图片

- 图片生成阶段：无需上传用户素材。
- 视频生成阶段：上传图片模型生成的 `Generated Endpoint Sheet`，在视频 Prompt 中称为 `Reference Image 1`。
