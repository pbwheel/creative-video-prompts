# 示例 2 · Soft Clay Stop-Motion

> 输入想法：「做一个可爱诙谐的小产品（一杯咖啡）发布短片，8 秒竖屏。」

下面是从 Gate 1（推荐 Soft Clay Stop-Motion）→ Gate 2（确认隐喻）→ Gate 3 交付后，**技能实际产出的文字**（仅示意，未调用任何生成工具）。

---

## 图片 Prompt

```text
[two-panel reference sheet — 约 9:8]

共享不变量：
- 画幅：左/右格均为 9:16；锁定摄影机略俯视、居中锚点。
- 材质：柔和粉彩黏土配色，指纹与手捏痕迹，圆润实体造型。
- 光影：温暖主光，软阴影。

左格（开场帧）：一只带睡眼的可爱黏土咖啡杯，热气是小小的黏土卷曲，置于小碟上。

右格（结尾帧）：同一只杯睁大眼、咧嘴大笑、挑起一边眉毛，热气卷曲成一个小「!」形。

图内无面板标签、无箭头、无边框。
```

## 视频 Prompt

```text
[单一全屏视频，8 秒，9:16]
Reference Image 1 = 生成的 Endpoint Sheet；提取其左格内部构图作为全屏开场。

场景不变量：柔和粉彩黏土、指纹纹理、温暖主光、锁定略俯视摄影机。

动作（按阶段）：
- 0–3s：杯子缓慢压扁再重塑（黏土涂抹感）。
- 3–6s：眼睛由睡眼转为睁大，嘴角上扬成大笑。
- 6–8s：热气卷曲上升并变形为「!」，结尾停留约 1.5s 于大笑定格。

运动语言：压扁、拉伸、揉捏、逐帧重塑。

Avoid：smooth CGI gloss, liquid morphing, identity drift。

no split screen, no diptych layout, no side-by-side panels, no gutter, no border, no panel labels, no storyboard sheet visible in the video.
```

## 建议上传的图片

- 图片生成阶段：无需上传用户素材。
- 视频生成阶段：上传图片模型生成的 `Generated Endpoint Sheet`，在视频 Prompt 中称为 `Reference Image 1`。
