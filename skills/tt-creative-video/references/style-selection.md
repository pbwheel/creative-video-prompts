# Style Selection

Gate 1 selects a specific style. A style family describes the dominant material or image-making mechanism; it is not itself a prompt contract.

## Supported families and styles

| 风格族 | 具体风格 | 常见别名 | 最适合 | 视觉特征 | 色彩方向 | 运动语言 | 主要取舍 | 确认后读取 |
|---|---|---|---|---|---|---|---|---|
| Collage / 拼贴 | Halftone Paper-Collage | 半调纸拼贴、Halftone Collage | 隐喻、观点、荒诞反转 | 摄影剪贴、半调网点、撕纸边缘 | 黑白或低饱和主体，加 1–2 种语义点色 | 滑入、翻折、组装、错位替换 | 物件过多会削弱隐喻 | `styles/collage/halftone-paper-collage.md` |
| Collage / 拼贴 | Xerox Punk Collage | 复印朋克、施乐拼贴、Xerox Collage | 焦虑、反叛、信息过载 | 高反差复印、划痕、胶带、油墨 | 黑白为结构，荧光红、黄或绿单色点缀 | 复制、扫描撕裂、跳切、爆炸放大 | 容易失控或难以阅读 | `styles/collage/xerox-punk-collage.md` |
| Collage / 拼贴 | Editorial Minimal Collage | 编辑极简拼贴、Minimal Editorial Collage | 品牌、哲思、克制表达 | 少量摄影主体、纯色纸面、几何形 | 中性限定色，加一个克制强调色 | 精确平移、对齐、重组 | 冲击力依赖概念本身 | `styles/collage/editorial-minimal-collage.md` |
| Paper Craft / 纸艺 | Handmade Torn-Paper | 手工撕纸、Torn-Paper Collage | 温暖、治愈、童趣 | 彩纸、手撕纤维、实体纸影 | 自然低饱和或明亮童趣配色 | 撕开、展开、揉皱、重新拼装 | 不适合冷硬科技质感 | `styles/paper-craft/handmade-torn-paper.md` |
| Printmaking / 印刷 | Risograph Animation | 孔版印刷动画、Riso Animation | 独立出版、艺术实验、节奏图形 | 限色孔版印刷、颗粒、错版 | 2–3 种专色油墨，叠印产生附加色 | 色层分离、套色对齐、重复印刷 | 复杂写实内容会变浑浊 | `styles/printmaking/risograph-animation.md` |
| Photomontage / 摄影蒙太奇 | Surreal Photo Montage | 超现实摄影蒙太奇、Surreal Montage | 梦境、意识流、第一眼奇观 | 写实摄影、尺度错位、错误空间 | 统一真实色温与颗粒，使用有限点色 | 空间折叠、无缝变形、持续推进 | 端点一致性较难控制 | `styles/photomontage/surreal-photo-montage.md` |
| Clay / 黏土 | Soft Clay Stop-Motion | 软陶定格、黏土动画、Claymation、Clay Stop-Motion | 可爱、诙谐、触感变化、形态转化 | 指纹、手捏痕迹、圆润实体造型 | 克制触感配色，相邻造型保持清晰色值差 | 压扁、拉伸、揉捏、逐帧重塑 | 容易生成光滑 CGI 或液体变形 | `styles/clay/soft-clay-stop-motion.md` |
| Felt & Textile / 毛毡与织物 | Felt Textile Stop-Motion | 毛毡动画、布艺拼贴、织物定格、Felt Animation、Textile Collage | 治愈、亲密、童趣、生活感 | 毛毡纤维、布片、针脚、缝线 | 温暖限定织物色，相邻铺层保持明度对比 | 折叠、缝合、牵引、铺层 | 容易扁平化或出现失控布料模拟 | `styles/felt-textile/felt-textile-stop-motion.md` |

## Routing

- 用户指定具体风格正式名称或别名：视为该风格已确认，读取表中对应文件后，按 `SKILL.md` 的输入完整度路由进入 Gate 2 或 Gate 3。
- 用户只指定风格族：从该族推荐最多 3 个具体风格；该族只有一个具体风格时呈现一个候选，然后停止并等待确认，不虚构其他候选。
- `黏土类型`、`黏土风格`、`毛毡类型` 等“风格族名称 + 类型/风格”表述属于风格族请求；`黏土动画`、`毛毡动画` 等表中登记的别名属于具体风格请求。
- 用户只给创意概念：跨风格族推荐最匹配的 3 个具体风格，以 `风格族 → 具体风格` 标示。
- 不为追求风格族多样性而牺牲与用户想法的匹配度。
- 每项推荐必须说明与当前想法的具体联系和一项真实取舍。
