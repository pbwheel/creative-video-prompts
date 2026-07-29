# 示例 4 · Ink Wash Animation

> 输入想法：「用水墨动画表现『焦虑像墨滴晕开困住人』，10 秒竖屏。」

下面是从 Gate 1（确认 Ink Wash Animation）→ Gate 2（确认隐喻）→ Gate 3 交付后，**技能实际产出的文字**（仅示意，未调用任何生成工具）。

---

## 图片 Prompt

```text
[two-panel reference sheet — 约 9:8]

共享不变量：
- 画幅：左/右格均为 9:16；锁定摄影机平视、居中锚点。
- 材质：吸水纸、黑墨浓淡渗化、干湿边缘。
- 光影：自然漫射，纸面留白。

左格（开场帧）：画面下方一滴浓墨刚刚落纸，边缘开始洇开。

右格（结尾帧）：墨色已晕染成一座半透明迷宫，中央一个小小的人形剪影被线条围困。

图内无面板标签、无箭头、无边框。
```

## 视频 Prompt

```text
[单一全屏视频，10 秒，9:16]
Reference Image 1 = 生成的 Endpoint Sheet；提取其左格内部构图作为全屏开场。

场景不变量：吸水纸、黑墨浓淡、毛细渗化、自然漫射光。

动作（按阶段）：
- 0–3s：墨滴落纸，边缘以毛细方式向外洇开。
- 3–7s：墨色积叠成墙与回廊，线条向中心合围。
- 7–10s：人形剪影显现于迷宫中心，结尾停留约 1.5s。

运动语言：落笔、扩散、渗化、积墨、干燥。

Avoid：generic fluid simulation, smoke effect, CGI gloss。

no split screen, no diptych layout, no side-by-side panels, no gutter, no border, no panel labels, no storyboard sheet visible in the video。
```

## 建议上传的图片

- 图片生成阶段：无需上传用户素材。
- 视频生成阶段：上传图片模型生成的 `Generated Endpoint Sheet`，在视频 Prompt 中称为 `Reference Image 1`。
