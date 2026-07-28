# 示例 1 · Halftone Paper-Collage

> 输入想法：「我想做一个关于『信息焦虑，想按下暂停键』的 15 秒竖屏短视频。」

下面是从 Gate 1（推荐 Halftone Paper-Collage）→ Gate 2（确认隐喻）→ Gate 3 交付后，**技能实际产出的文字**（仅示意，未调用任何生成工具）。

---

## 图片 Prompt

```text
[two-panel reference sheet — 约 9:8]

共享不变量：
- 画幅：左/右格均为 9:16；锁定摄影机平视、居中构图锚点。
- 场景：米白新闻纸背景，半调网点纹理，撕纸边缘。
- 色彩：黑+白结构，单一语义点色 = 信号红。
- 光影：顶部柔光，统一方向。

左格（开场帧）：一个安静的人坐在稀疏漂浮的报纸剪贴之间，双手自然垂放，神情平和；右上保留大块负空间，为尾帧文字落位预留。

右格（结尾帧）：同一人，一只手抬起，一张红色「PAUSE」撕纸标签像帘幕一样拉下遮住场景，剪贴定格在半空，平静维持。

图内无面板标签、无箭头、无边框、无可 storyboard 痕迹。
```

## 视频 Prompt

```text
[单一全屏视频，15 秒，9:16]
Reference Image 1 = 生成的 Endpoint Sheet；提取其左格内部构图作为全屏开场，忽略横向画布、gutter 与分屏结构。

场景不变量：米白新闻纸、半调网点、撕纸、顶部柔光、锁定平视摄影机。

动作（按阶段）：
- 0–4s：剪贴缓慢飘入。
- 4–11s：剪贴轻柔向上盘旋，人物保持静止。
- 11–15s：红色 PAUSE 标签从顶部滑入，剪贴冻结，停留约 2s。

运动语言：纸张滑入、组装、对齐；结尾停留于冻结的平静。

no split screen, no diptych layout, no side-by-side panels, no gutter, no border, no panel labels, no storyboard sheet visible in the video.
```

## 建议上传的图片

- 图片生成阶段：无需上传用户素材。
- 视频生成阶段：上传图片模型生成的 `Generated Endpoint Sheet`，在视频 Prompt 中称为 `Reference Image 1`。
