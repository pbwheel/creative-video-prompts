# Material Selection

Gate 1 selects a concrete material technique. A material family describes the dominant tangible material or traditional physical image-making process; it is not itself a prompt contract.

## Supported material families and techniques

| 材质族 | 具体工艺 | 常见别名 | 最适合 | 材质特征 | 色彩方向 | 运动语言 | 主要取舍 | 确认后读取 |
|---|---|---|---|---|---|---|---|---|
| Paper & Photo Collage / 纸张摄影拼贴 | Halftone Paper-Collage | 半调纸拼贴、Halftone Collage | 隐喻、观点、荒诞反转 | 摄影剪贴、半调网点、撕纸边缘 | 黑白或低饱和主体，加 1–2 种语义点色 | 滑入、翻折、组装、错位替换 | 物件过多会削弱隐喻 | `references/materials/collage/halftone-paper-collage.md` |
| Paper & Photo Collage / 纸张摄影拼贴 | Xerox Punk Collage | 复印朋克、施乐拼贴、Xerox Collage | 焦虑、反叛、信息过载 | 高反差复印、划痕、胶带、油墨 | 黑白为结构，荧光红、黄或绿单色点缀 | 复制、扫描撕裂、跳切、爆炸放大 | 容易失控或难以阅读 | `references/materials/collage/xerox-punk-collage.md` |
| Paper & Photo Collage / 纸张摄影拼贴 | Editorial Minimal Collage | 编辑极简拼贴、Minimal Editorial Collage | 品牌、哲思、克制表达 | 少量摄影剪片、纯色纸面、几何形 | 中性限定色，加一个克制强调色 | 精确平移、对齐、重组 | 冲击力依赖概念本身 | `references/materials/collage/editorial-minimal-collage.md` |
| Paper Craft / 纸艺 | Handmade Torn-Paper | 手工撕纸、Torn-Paper Animation | 温暖、治愈、童趣 | 彩纸、手撕纤维、实体纸影 | 自然低饱和或明亮童趣配色 | 撕开、展开、揉皱、重新拼装 | 不适合冷硬科技质感 | `references/materials/paper-craft/handmade-torn-paper.md` |
| Printmaking / 版画与印刷 | Risograph Animation | 孔版印刷动画、Riso Animation | 独立出版、艺术实验、节奏图形 | 限色孔版印刷、颗粒、错版 | 2–3 种专色油墨，叠印产生附加色 | 色层分离、套色对齐、重复印刷 | 复杂写实内容会变浑浊 | `references/materials/printmaking/risograph-animation.md` |
| Clay / 黏土 | Soft Clay Stop-Motion | 软陶定格、黏土动画、Claymation、Clay Stop-Motion | 可爱、诙谐、触感变化、形态转化 | 指纹、手捏痕迹、圆润实体造型 | 克制触感配色，相邻造型保持清晰色值差 | 压扁、拉伸、揉捏、逐帧重塑 | 容易生成光滑 CGI 或液体变形 | `references/materials/clay/soft-clay-stop-motion.md` |
| Felt & Textile / 毛毡与织物 | Felt Textile Stop-Motion | 毛毡动画、布艺定格、织物定格、Felt Animation、Textile Stop-Motion | 治愈、亲密、童趣、生活感 | 毛毡纤维、布片、针脚、缝线 | 温暖限定织物色，相邻铺层保持明度对比 | 折叠、缝合、牵引、铺层 | 容易扁平化或出现失控布料模拟 | `references/materials/felt-textile/felt-textile-stop-motion.md` |
| Sand & Granular / 沙粒与颗粒 | Sand Silhouette Animation | 沙画动画、沙粒定格、Sand Animation、Sand Art Animation | 记忆、消逝、时间、形态转化 | 可见沙粒、堆积密度、扫除负空间 | 单色或土色沙粒，与底面保持清晰明度差 | 铺撒、扫开、聚拢、刮除、颗粒迁移 | 容易变成烟雾、液体或无重量粒子 | `references/materials/sand-granular/sand-silhouette-animation.md` |
| Ink & Wet Media / 水墨与湿性媒介 | Ink Wash Animation | 水墨动画、墨迹动画、Ink Animation、Ink Wash | 情绪、诗意、记忆、自然变化 | 吸水纸、笔触、浓淡渗化、干湿边缘 | 黑墨、单色颜料或一个克制点色 | 落笔、扩散、渗化、积墨、干燥 | 容易变成普通流体特效或数字烟雾 | `references/materials/ink-wet-media/ink-wash-animation.md` |

## Routing

- 用户指定具体工艺正式名称或登记别名：视为该工艺已确认，读取表中对应契约后，按 `SKILL.md` 的输入完整度路由进入 Gate 2 或 Gate 3。
- 用户只指定材质族：只推荐该族已登记的具体工艺；该族只有一个工艺时呈现一个候选，然后停止并等待确认，不虚构其他候选。
- 只有用户明确要求"推荐材质""比较材质"或等价表达时，才跨材质族推荐最匹配的 3 个具体工艺，并以 `材质族 → 具体工艺` 标示。
- 用户只给创意概念但未指定材质，也未明确要求推荐材质时，不进行通用风格推荐；请用户指定支持的材质或明确要求材质建议。
- 用户指定未登记材质或工艺时，不编造契约；说明当前不支持，只有用户要求替代方案时才推荐最接近的已登记材质。
- 每项推荐必须说明与当前想法的具体联系和一项真实取舍。
