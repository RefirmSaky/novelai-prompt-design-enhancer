# 色彩设计：整体风格、人物服装与叙事配色

本模块提供色彩标签储备与搭配说明，同时管理人物、服装、背景、空间、光色和特效色。最终 Prompt 以色盘关系、主色块、强调色、饱和度和明度标签表达，不写 color-script 长句。特效色必须从既有色盘取得职责，不能另开一套彩虹系统；来源与扩散规则见 [特殊效果](effects-design.md)。

## 色彩标签池

### 总体色彩倾向

```text
colorful, vibrant colors, vivid colors, saturated colors,
muted colors, subdued colors, pastel colors, pale colors,
dark colors, deep colors, bright colors, warm colors, cool colors,
monochrome, greyscale, limited palette, colorful background
```

### 色彩关系

```text
complementary colors, analogous colors, split complementary colors,
triadic colors, duotone, two-tone, monochromatic,
warm and cool colors, color contrast, high contrast,
low contrast, spot color, accent color, color blocking
```

### 常用综合色盘块

```text
red and black, black and white, red and white, blue and orange,
blue and gold, purple and gold, green and pink,
cyan and magenta, teal and orange, black and gold,
navy blue and ivory, burgundy and black, crimson and obsidian black,
pastel pink and blue, earth tones, jewel tones, neon colors
```

组合色块使用 2–3 个色彩 tag 即可；再用服装与背景具体色名分配位置。

### 明度与饱和度

```text
high-key, low-key, high contrast, low contrast,
dark background, bright background, deep shadows,
bright highlights, silhouette, spot color,
desaturated, muted colors, vibrant colors, saturated colors
```

### 背景与主体分色

```text
solid color background, vibrant background, dark background,
light background, color block background, gradient background,
contrasting background, red background, black background,
white background, blue background, yellow background
```

### 光色

```text
warm lighting, cool lighting, colored lighting,
red lighting, blue lighting, purple lighting,
warm highlights, cool shadows, colored shadows,
neon lighting, sunset lighting, golden hour
```

### 堆叠方式

```text
总体关系 + 主导色块 + 服装/主体颜色 + 小面积强调 + 光色

limited palette, red and black, solid vibrant red background,
black clothes, dark red cape, silver accents, high contrast
```

不要同时加入过多相邻色名。若 `vibrant colors` 已让全图失控，改用 `limited palette, spot color` 而不是继续加色。

## 一、先建立 color-script 标签块

在选具体颜色前，先读取故事节拍、空气状态与主光来源，再确定主导情绪、明度键、色温、强调色位置与变化方向。颜色是光照、距离、材料和事件的共同结果，不是独立套上的“情绪色”。最后直接翻成标签，不把分析句放进 Prompt：

```text
calm mood, low-key, cool color palette, deep teal background, dark teal clothes, warm amber accents, amber eyes, gold earrings, warm doorway light, limited palette
```

这个标签块让大色面、强调色位置和灯光方向同时成立。强调色优先落在主光揭示的动作、证据或去向上；不要让全画面最鲜艳的颜色出现在无关角落。若颜色不承担情绪推进，也要承担层级：`muted cool grey background, dark red clothes, pale skin, ivory gloves, face focus, limited palette`。

## 二、颜色相对性

同一个颜色会因邻近色、面积、明度和材质而显得不同。不要孤立判断色名：

- 灰色靠近蓝色会显暖，靠近橙色会显冷。
- 小面积高饱和色比大面积同色更尖锐。
- 两色相不同但明度接近，灰度下可能融在一起。
- 同一固有色在暖主光与冷阴影下应发生统一偏移。
- 服装色是否高级，取决于它和肤色、背景、光源的关系，不取决于色名本身。

因此每次配色至少同时检查色相、明度、饱和度和面积。

## 三、四个控制轴

| 轴 | 决定 | 常见错误 |
|---|---|---|
| Hue 色相 | 色彩家族与冷暖关系 | 只换色相，不检查灰度 |
| Value 明度 | 可读性、体积、焦点 | 全画面同明度，主体融入背景 |
| Saturation 饱和度 | 注意力、鲜/灰关系 | 全部 `vibrant`，失去层级 |
| Quantity 面积 | 主导、辅助、强调职责 | 三色等面积、等强度 |

主焦点不需要在四轴上都最强。通常占两项优势即可，例如“最高局部明度差 + 唯一小面积高饱和”。

## 四、主导色来源优先级

1. 用户指定颜色或角色不可变识别色。
2. 场景中不可改变的环境/主光源色。
3. 叙事情绪与转折。
4. [审美 DNA](aesthetic-direction.md) 中的当前方向。

强版权角色或原创角色已有三种以上识别色时，不再额外发明完整新色盘：背景改为中性或角色主色邻近色，新强调色限制为一个小面积。

## 五、先定明度键

色相之前选择 value key：

| 明度键 | 面积分布 | 情绪与用途 | 风险控制 |
|---|---|---|---|
| High-key 高调 | 大面积亮 + 少量中暗 | 轻盈、洁净、春夏、神圣 | 暗色只用于五官、边线、鞋或小配饰 |
| Mid-key 中调 | 中明度为主 + 清楚亮暗 | 时尚、自然、商业编辑 | 用局部对比而非整体加黑聚焦 |
| Low-key 低调 | 大面积暗 + 小面积高亮 | 神秘、成熟、危险、舞台 | 保护脸、手和暗服装结构 |
| Bimodal 双峰 | 大亮面 + 大暗面，少中调 | 图形、海报、强冲突 | 让边界服务轮廓，不切碎人物 |

把画面压成明/中/暗三块，面积不平均，可从 60/30/10 或 70/30 起步。灰度失败时禁止用更多颜色补救。

## 六、色彩和声

| 和声 | 结构 | 适合 | 控制方式 |
|---|---|---|---|
| 单色 | 一个色相的明暗与纯灰变化 | 克制、奢华、忧郁 | 靠明度、材质和温度微差避免单调 |
| 邻近色 | 相邻 2–3 色 | 统一、成熟、柔和 | 加一个明度或小面积温度反差做焦点 |
| 互补 | 色轮相对两色 | 广告感、危险、动作冲突 | 一方大面积降饱和，另一方小面积鲜艳 |
| 分裂互补 | 主色 + 互补色两侧 | 有对比但较细腻 | 三色不能等面积、等饱和 |
| 三角色 | 等距三色 | 活泼、群像、图形化 | 只让一色主导，压低另两色纯度 |
| 无彩 + 单色 | 黑白灰 + 一个色相 | 冷硬、现代、编辑 | 强调色只服务一个焦点系统 |
| 受控冷暖 | 同一明度家族中的暖/冷分区 | 空间、亲疏、内外对比 | 说明哪种温度占主导 |

实际提示词必须写具体颜色、职责和位置，不能只写 `complementary colors`。

## 七、60/30/10 是职责，不是装饰比例

- **60% 主导色**：背景、天空、最大外套、墙面或大色块；建立总体情绪。
- **30% 辅助色**：内搭、次级环境、阴影家族；建立结构和过渡。
- **10% 强调色**：脸周、眼睛、手势、首饰、关键道具或标题中的一个位置系统。

比例指视觉面积和注意力，不是精确像素。若强调色同时出现在鞋、天空、标题、眼睛、饰品和粒子上，它已经变成第二主导色。

## 八、整体气质与服装颜色怎样相遇

### 1. 先分角色，再分色

| 画面部分 | 色彩职责 | 默认策略 |
|---|---|---|
| 背景大面 | 情绪与安静区 | 主导色，通常较低饱和 |
| 外套/最大衣片 | 人物轮廓 | 主导色同家族或清楚反差 |
| 内搭/第二衣片 | 身体结构 | 辅助色，和背景/外套只形成一种主要对比 |
| 肤色与脸周 | 生理可信与焦点 | 保持局部干净度，避免被同温同明背景吞没 |
| 发色 | 一级识别 | 与头后背景至少有明度、温度、饱和度中的一项分离 |
| 配饰/关键道具 | 叙事强调 | 使用 10% 强调色或最亮材质高光 |
| 字排 | 构图信息 | 借用现有主/辅/强调色，不开新色盘 |

### 2. 服装色不是独立小海报

整体色盘先有主导，服装在其中承担角色：

- **同化式**：服装接近背景色相，用局部明度、材质和轮廓光分离；适合成熟、神秘。
- **对比式**：服装与背景形成互补/温度反差；适合主视觉和行动场景，但背景必须降饱和。
- **桥接式**：外套承接背景主色，内搭或配饰引入强调色；最适合时装编辑。
- **反转式**：环境暖、服装冷，或环境冷、服装暖；用脸周光统一两边。

### 3. 人物头部局部比较

| 冲突 | 优先修复 |
|---|---|
| 深发 + 深背景 | 头后浅色块、门缝光、降低背景饱和或窄轮廓光 |
| 浅发 + 浅背景 | 压暗局部背景、加入中暗标题块或边框 |
| 肤色 + 暖橙背景 | 背景转灰/暗/偏红紫，保持肤色清洁 |
| 高饱和服装 + 高饱和场景 | 场景降饱和，最高纯度集中脸手附近 |
| 多彩角色 + 多彩环境 | 环境收敛为邻近色或中性，只留一个环境强调 |

优先改局部背景和明度，不增加第四、第五种颜色。

## 九、饱和度路由

把饱和度当作路线图：

```text
低饱和背景 → 中饱和人物大色块 → 高饱和小焦点 → 视线回到脸/手
```

- 同一画面最多一个区域拥有最高饱和度。
- 高饱和互补色若都占大面积会产生视觉振动；一方降饱和或转暗。
- 远景通常减饱和，前景可稍强；但主角仍拥有唯一集中纯色点。
- `vibrant colors` 应改写为 `vibrant amber accent against muted teal and charcoal supporting colors` 之类的职责关系。

## 十、冷暖与空间

暖色倾向前进、活跃和亲近，冷色倾向后退、安静和疏离；它是空间工具而非固定心理公式。

可用结构：

- 冷背景 + 暖脸/首饰焦点。
- 暖环境 + 冷服装轮廓。
- 暖主光 + 冷环境填充。
- 冷主光 + 暖实用灯。
- 冷前景框景 — 暖中景人物 — 冷背景。

最多建立一个主导温度。冷暖在每个区域等分会让画面失去情绪方向。

## 十一、材料与颜色

- 哑光布承担大面积主色，让金属、皮革和眼睛拥有局部对比。
- 丝缎和漆皮会形成强明暗跳变；高饱和时缩小面积。
- 薄纱继承皮肤、背景和光源色，不另起一套纯色。
- 金属用中性固有色 + 环境反射色；小面积即可显得昂贵。
- 透明材质要说明透过它看到什么色、边缘反射什么光。
- 花纹先服从衣片大色块；远景不用细碎多色纹样。

## 十二、色彩节奏与叙事变化

单张画面也能有色彩“前后”：

| 变化 | 视觉含义 | 设计方法 |
|---|---|---|
| 冷 → 暖 | 接近、希望、危险或启示 | 暖色集中于人物将要去的门/物件 |
| 暖 → 冷 | 离开、安全感消退 | 人物仍带少量暖色，背景吞入冷色 |
| 灰 → 鲜 | 觉醒、发现、控制权出现 | 强调色只在被发现的线索上 |
| 多色 → 单色 | 决断、压迫、清晰 | 场景越接近中心越减少色相 |
| 暗 → 亮 | 揭露、暴露、进入公共空间 | 亮区必须是叙事目的地 |

不要用泛滥渐变代替清楚变化；变化需要空间边界、光源或事件节点。

## 十三、高级审美的配色策略

“高级”通常来自控制而非奢华色名：

- 大面积降低纯度，小面积保留高纯度。
- 让黑不是纯黑，而带主导色温；让白不是纯白，而属于环境光。
- 同一色相用 2–3 个明度家族形成体积，不把阴影简单染黑。
- 限制高亮面积，保护最亮点的稀缺性。
- 肤色与角色识别色优先，背景围绕它们收敛。
- 金、银、珍珠是材质，不是平涂色名；必须由反射与高光解释。
- 使用“一个大胆关系 + 其余克制”，例如低调蓝绿中只有暖琥珀眼耳焦点。

## 十四、可复用色盘原型

以下是职责起点，不是固定答案：

| 取向 | 60% | 30% | 10% | 明度键 |
|---|---|---|---|---|
| 戏剧武装 | 深酒红/炭黑背景 | 黑色服装结构 | 旧金脸手配饰 | 低调 |
| 圣洁锋利 | 冷皇家蓝空间 | 象牙服装 | 小面积金 | 中高调 |
| 成熟珠宝 | 深蓝绿背景/外套 | 黑曜灰内搭 | 珍珠白或暖琥珀 | 低调 |
| 轻盈街拍 | 灰薄荷环境 | 淡桃或天蓝服装 | 珊瑚小点 | 高调 |
| 冷硬编辑 | 黑白灰大面 | 石墨衣片 | 单一红或酸黄 | 双峰 |
| 雨夜电影 | 低饱和青蓝 | 湿黑/灰紫服装 | 钨丝橙门灯 | 低调 |

使用时至少更换一项以服从角色与场景。不要把表格当预设套色。

## 十五、让一组颜色慢慢成立

1. 提取发色、瞳色、肤色、服装色和用户指定色等硬约束。
2. 建立 color-script 标签块：情绪、主导明度/色温、强调色位置、变化方向。
3. 选择唯一主导色来源：角色、环境或情绪。
4. 选择 value key，并分出明/中/暗大面积。
5. 选择一种和声。
6. 分配 60/30/10 到背景、服装和焦点。
7. 将服装拆成最大衣片、内搭、配饰，避免每件各用一主色。
8. 检查头发、肤色、手和关键道具的局部分离。
9. 路由饱和度，只留一个最高点。
10. 加入主光色与可选填充色，让固有色统一偏移。
11. 检查材料的反射色与透明叠色。
12. 完成灰度、眯眼、缩略图和强调色计数测试。

## 十六、内部配色卡

```text
Palette intent：<情绪与叙事作用>
Story beat：<要揭示的变化或证据>
Atmosphere：<时间/天气/空气状态及远近衰减>
Harmony：<一种和声>
Value key：<high/mid/low/bimodal>
Dominant 60%：<颜色> — <背景/最大衣片>
Secondary 30%：<颜色> — <内搭/次级环境>
Accent 10%：<颜色> — <脸周/手势/配饰/道具之一>
Skin & hair separation：<局部明度/温度/饱和处理>
Lighting shift：<主光色> + <可选填充色>
Reveal route：<主光与强调色如何带出第一眼、第二眼与余韵>
Material note：<哪种材料如何反射/透过颜色>
```

只要最终提示词时不显示卡片，但必须内部完成。

## 十七、写入 NovelAI V5

```text
limited palette, split-complementary colors, deep teal background, dark teal outerwear,
muted plum inner layer, amber eyes, amber earrings, amber accent text,
low-key, muted colors, face focus, lighter panel behind head,
warm key light, cool fill light, gold jewelry highlights, dark distant background
```

用具体色名 + 主次关系 + 位置 + 光色标签。除非故意黑白主体配单色点缀，不把 `monochrome` 与多彩色盘并列。

## 十八、颜色不对时怎么办

| 症状 | 修复顺序 |
|---|---|
| 灰度糊成一片 | 重分明/中/暗 → 改局部背景 → 再调色相 |
| 颜色廉价刺眼 | 降低大面积纯度 → 缩小强调色 → 减少同时强对比轴 |
| 人物融入背景 | 先改头后局部明度/温度 → 降背景饱和 → 最后加窄轮廓光 |
| 服装像随机拼色 | 让最大衣片承担主导/辅助色，配饰回收为强调色 |
| 肤色脏 | 减少同温高饱和背景反射，保持脸周中性/温度分离 |
| 金属像黄色塑料 | 改为中性固有色 + 环境高光，不大面积平涂“gold” |
| 全图都亮 | 保护最亮点，压低支持区，重做 value key |

## 十九、专业依据

- [Pixar《Toy Story 2》Colorscripts](https://www.pixar.com/toy-story-2)：用连续色彩小稿建立视觉语言，让光色动态反映剧情与情绪。
- [Disney Animation：Lighting](https://disneyanimation.com/process/lighting/)：以色彩、对比和灯光区分自然、类型化与情绪驱动视觉状态，并引导观众视线。
- [National Gallery of Art：The Elements of Art—Color](https://www.nga.gov/educational-resources/elements-art/elements-art-color)：颜色来自反射光，并可通过时间、天气与综合色调传递氛围和情绪。
- [Getty：Landscapes, Classical to Modern](https://www.getty.edu/education/for_teachers/curricula/landscapes/background2.html)：空气透视使远处色彩、明暗对比与饱和度衰减，从而把色彩设计转化为空间感。
- [Josef Albers / Yale：Interaction of Color](https://interactionofcolor.com/)：颜色感知依赖邻接关系、实验与比较，而非孤立色值。
- [Adobe：Color Wheel](https://www.adobe.com/uk/creativecloud/design/discover/color-wheel.html)：色相、明度、饱和度与单色/邻近/互补/三角色和声。
- [Adobe：Complementary Colours](https://www.adobe.com/uk/creativecloud/design/discover/complementary-colors.html)：互补、邻近、三角色及 60/30/10 主辅强调分配。
- [Adobe：Colour Contrast](https://www.adobe.com/uk/creativecloud/design/discover/color-contrast.html)：分别控制色相、明度、饱和度、冷暖与面积对比，并以灰度验证层级。
- [Adobe Color](https://color.adobe.com/create/color-wheel)：以结构化和声生成并比较配色，而非任意挑色。
- [Museum at FIT：Fabric in Fashion](https://www.fitnyc.edu/museum/exhibitions/fabric-in-fashion.php)：织物结构与纤维处理会改变颜色、透明度、光泽和最终轮廓。
- [ARRI：ACES and Image Science](https://www.arri.com/en/learn-help/learn-help-camera-system/image-science/about-aces)：区分场景光色与最终显示色，保持跨阶段的颜色意图一致。
