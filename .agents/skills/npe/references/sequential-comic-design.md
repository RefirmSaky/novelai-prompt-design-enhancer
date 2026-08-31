# 顺序视觉与漫画：页面、分格、时间、连续性与文字归属

本模块处理漫画、四格、双格对照、分镜页、情绪九宫格、角色多视图和主图加插入格。单幅图的构图只组织一次观看；顺序视觉还必须组织“先读哪格、时间如何推进、信息在哪里转折”。全页风格与版式仍优先使用标签，只有格数/位置、逐格动作与对白归属使用短自然语言。

## 一、顺序视觉标签池

### 成品形态

```text
comic, manga, comic strip, comic page,
4koma, 2koma, multiple panels, multiple views,
storyboard, character sheet, expression sheet,
sequence, before and after, split screen, inset
```

除 `comic`, `4koma`, `multiple views` 等常见标签外，其他复合词以 NovelAI 自动补全为准；未识别时由一句短版式声明补足。

### 页面骨架

```text
grid layout, modular layout, symmetrical layout,
asymmetrical layout, vertical layout, horizontal layout,
equal panels, varied panel sizes, large main panel,
small inset panel, panel borders, white borders,
black borders, gutters, wide gutters,
full-bleed panel, borderless panel
```

### 格内镜头

```text
establishing shot, wide shot, medium shot,
cowboy shot, upper body, portrait, close-up,
extreme close-up, detail shot, reaction shot,
from above, from below, from side, from behind,
point of view, over-the-shoulder shot, dutch angle
```

每格只选一个景别、一个主角度和一个视觉中心。整页允许格间变化，但变化必须承担时间、信息或情绪职责。

### 漫画图形语言

```text
speech bubble, thought bubble, narration box,
caption, sound effects, emphasis lines,
speed lines, motion lines, impact lines,
sweatdrop, anger vein, sparkle, question mark,
exclamation mark, ellipsis, emanata,
panel break, breaking the fourth wall
```

`narration box`, `emanata` 等若模型不熟悉，改为简单的可见短语，如 `rectangular caption box`, `small symbols around head`。

### 黑白、网点与印刷

```text
monochrome, greyscale, black and white,
lineart, ink (medium), no color,
screentone, halftone, crosshatching,
solid black shadows, white background,
high contrast, print texture, newsprint
```

### 彩色漫画

```text
full color, limited palette, spot color,
flat color, cel shading, color-coded panels,
colored gutters, colored lineart,
consistent palette, page-wide color harmony
```

### 文字与气泡

```text
text, english text, japanese text, chinese text,
readable text, bold text, handwritten text,
uppercase text, small text, large text,
jagged speech bubble, round speech bubble,
small speech bubble, large speech bubble,
speech bubble tail, text-free panel
```

英文气泡的大小写、字重和短句节奏由 [英文排版](english-typesetting.md) 决定。精确字符串仍遵循官方 `Text:` 绝对末尾规则。

## 二、先写节拍，不先填格子

每页先压成 2–6 个叙事节拍：

```text
setup: 建立人物、地点或常态
development: 动作开始或线索出现
turn: 预期被打断
reaction: 角色或环境给出可见反应
payoff: 最后一格完成笑点、冲击、揭示或安静余韵
```

四格最稳的起点是 `setup → development → turn → payoff`。双格适合 `before/after`、`action/reaction` 或 `cause/result`。九宫格不适合讲八次独立事件，更适合一个中心锚加八种表情、角度、季节或状态变化。

每格只承担一个不可替代的新信息。若删掉某格故事仍完全不变，合并或删除它。

## 三、页面层级

格子面积就是叙事音量：

- 大格用于建立空间、关键动作、转折或情绪停留。
- 小格用于细节、短反应、时间碎片或视线切换。
- 等大格产生规律、喜剧节拍、观察记录或机械重复。
- 突然破格、无边框或跨格只用于一次最大转折。
- 页边和沟槽 gutter 是时间停顿，不是剩余空白。

页面先选择一种主结构：

```text
equal four-panel strip
large establishing panel + two reaction panels
one hero panel + one small inset
three vertical beats
central anchor + surrounding variations
```

不要同时使用等格、自由拼贴、跨页大图和多个插入格。

## 四、阅读路径与气泡顺序

阅读顺序由版式、角色视线、动作方向、明暗和气泡共同建立：

1. 先声明左到右/上到下、右到左或垂直四格。
2. 格内视线和动作尽量把眼睛带向下一格，而不是带出页面。
3. 气泡按阅读顺序放置；同格多个气泡不要交叉尾巴。
4. 气泡不能遮脸、手、关键动作、物件握点或格间转折。
5. 气泡位置也能连接相邻格；靠近格边的两只气泡会加强连续阅读。

内部检查 `eye trace`：页首入口 → 格内焦点 → 气泡 → 下一格 → 最终停留。若阅读必须靠编号猜，页面结构没有成立。

## 五、格间连续性

连续画面维护五类锚：

```text
identity: 发、衣、配饰、物件归属
screen direction: 人物移动与视线的左右方向
space: 门窗、家具、地平线和人物相对位置
action state: 准备、接触、结果、恢复
light and color: 主光方向与整页色盘
```

同一角色跨格只保留一份稳定外观块；每格只写发生变化的动作、表情、裁切与局部状态。除非故意跳轴，不要让人物在相邻格无解释地左右翻转。交接物件时明确上一格谁持有、接触格两人的手、下一格归属结果。

## 六、格内构图要服从全页

每格可以独立好看，但不能全部当封面：

- 一页只保留一个最大对比格和一个最终停留点。
- 建立格可深空间，反应格可压成特写，动作格可用对角线。
- 连续三格全是正面中景会僵硬；连续三格都极端机位会失去空间连续性。
- 同一条动作线可跨格延续，但每格必须有清楚支撑、遮挡和裁切。
- 多格信息量高时，单格背景、媒介纹理和服装细节做减法。

格内使用 [构图](composition-design.md)；跨格路径和节拍由本模块统筹。

## 七、对白与精确文字

对白同时需要两种绑定：

```text
speaker binding: 谁说
panel binding: 哪一格说
```

粗标签 `speech bubble, english text` 不能单独解决绑定。允许为每格写一条短句，紧接该格标签块：

```text
Panel 2: upper body, surprised, wide eyes, open mouth, jagged speech bubble beside the girl reading "I'M LATE!"
```

规则：

- 每格最多一句短对白；格越多，文字越短。
- 当格声明气泡形状、说话者、相对位置和字重，不把所有台词集中到开头。
- 无文字格用 `text-free panel`；若串格严重，句中补 `No text in this panel.`。
- 把全部精确字符串再次放在 base Prompt 末尾的 `Text:`，之后不再追加标签。
- Quality Tags 自动 `no text` 会与漫画文字冲突，必须检查。
- 文本不能代替表情、动作或环境证据；画面应在去掉气泡后仍能读懂大部分事件。

## 八、标签优先的 V5 写法

先写全页标签块：

```text
4koma, comic, vertical layout, four equal panels,
1girl, school uniform, classroom,
full color, flat color, clean lineart,
speech bubble, english text, visual hierarchy
```

再只为无法标签化的布局与逐格事件补一行一格：

```text
The page reads top to bottom in four equal panels.
Panel 1: medium shot, sleeping at desk, cheek on open book, text-free panel.
Panel 2: upper body, alarm clock ringing, jolting upright, messy hair, text-free panel.
Panel 3: close-up, wide eyes, open mouth, jagged speech bubble reading "I'M LATE!"
Panel 4: empty chair, fallen book, toast in mid-air, motion lines, small off-panel speech bubble reading "BYE!"

Text: I'M LATE!

BYE!
```

这是自然语言例外，不是把所有外貌、服装、色盘和画风改写成句子。重复的稳定属性只放全页标签或角色栏。

## 九、常用页面原型

### 纵向四格喜剧

```text
4koma, comic, vertical layout, four equal panels,
clean borders, simple background, chibi,
flat color, limited palette, speech bubble,
emphasis lines, clear expressions
```

### 主图加反应插格

```text
comic, large main panel, small inset panel,
dynamic action, reaction shot, diagonal composition,
panel borders, full color, cel shading,
speech bubble, sound effects
```

### 情绪九宫格

```text
expression sheet, multiple views, 3x3 grid,
nine portraits, central neutral expression,
varied expressions, color-coded panels,
consistent character design, simple background
```

### 无字电影分镜

```text
storyboard, sequential art, three panels,
establishing shot, action shot, reaction shot,
monochrome, ink (medium), high contrast,
no text, cinematic composition
```

## 十、失败诊断

| 症状 | 修正 |
|---|---|
| 格子数量错误 | 减少格数，前置 `4koma/comic`，用一句明确版式声明 |
| 每格像同一张复制 | 让景别、动作状态或信息功能至少一项推进 |
| 角色跨格漂移 | 稳定外观只写一份，逐格只写变化；减少每格服装描述 |
| 左右方向突然翻转 | 统一 screen direction，加入环境锚或过渡格 |
| 台词串到别格 | 每格一条短对白，当格绑定说话者/气泡；无字格显式排除 |
| 全页没有重点 | 扩大转折/收尾格，降低其他格对比和细节 |
| 单格太糊 | 减少格数、对白、背景道具和表面纹理 |
| 气泡遮住动作 | 先留气泡负形，再排人物和手势 |
| 阅读顺序含糊 | 简化网格，让视线、动作、气泡和明暗指向同一下一步 |

## 十一、输出前检查

- 格数、排列和阅读方向是否唯一？
- 每格是否只承担一个新节拍？
- 页内是否有一个最大格/最大对比点和一个最终停留？
- 角色身份、空间、方向、物件归属与光色是否连续？
- 每格景别、相机和裁切是否服务该节拍？
- 气泡是否同时绑定说话者和格子？
- 无字格是否避免相邻文字侵入？
- 多格导致的信息量是否通过简化媒介和背景得到补偿？
- `Text:` 是否位于绝对最后，且不存在 `no text` 冲突？

## 十二、资料依据

- [NovelAI：V5 Models](https://docs.novelai.net/en/image/models/)：V5 支持多角色、改进文字渲染并可一次生成完整分格漫画；页面仍受提示词与文字容量限制。
- [NovelAI：Text Rendering](https://docs.novelai.net/en/image/textrendering/)：语言标签、base Prompt 文字、重复自然语言与 `Text:` 绝对末尾规则。
- [Danbooru：Image Composition](https://danbooru.donmai.us/wiki_pages/tag_group%3Aimage_composition)：comic、4koma、multiple views、构图格式与技法标签。
- [Library of Congress：Comic Art—120 Years of Panels and Pages](https://www.loc.gov/exhibitions/comic-art/about-this-exhibition/)：漫画以格与页发展出多种视觉和叙事形式。
- [Library of Congress：Wisdom from the Old Master](https://www.loc.gov/loc/lcib/0305/storyteller.html)：顺序艺术通过连续图像、文字和气泡组织叙事。
- [Dialogue in Comics](https://tile.loc.gov/storage-services/master/gdc/gdcebookspublic/20/20/71/82/24/2020718224/2020718224.pdf)：格子排列、气泡位置与相互关系共同改变阅读顺序、叙事时间和格间连接。
- [Library of Congress：Image Description Best Practices](https://www.loc.gov/nls/services-and-resources/studio-resources/image-description-best-practices/)：先建立场景、避免重复、只描述关键变化并控制信息推进。
