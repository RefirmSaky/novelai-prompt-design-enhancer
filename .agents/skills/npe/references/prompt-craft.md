# NovelAI Diffusion V5 标签写法

本模块只接收 [扩写与编排](creative-studio.md) 已经筛选出的单一成图蓝图，并把它编译成 V5 易读的 Prompt：逗号分隔的 Danbooru 风格标签承担已知锚点，短自然语言承担氛围、关系与压缩，两者按固定类别逐行组成一套堆栈。未经筛选的扩写候选、被淘汰的方向和模块示例不得进入这里。

## 一、标签与自然语言的分工

NovelAI 官方说明已知标签能提供更强控制和一致性，并会在输入时显示模型熟悉程度；同时 V5 原生支持自然语言。两者分工：

1. 模型熟知的锚点用已知 tag：NovelAI 自动补全中的 tag、常见 Danbooru 风格多词 tag（`looking at viewer`、`from below`、`holding sword`）。
2. 简短、原子化、可见的英文词组补充，如 `large black tassels`。
3. 氛围、感觉、tag 覆盖不到的场景与关系，用一句短自然语言。
4. 信息密度过高时，用一句短语收敛一组碎标签，而不是继续堆。

不要把稳定标签改写成句子——`white hair, very long hair, wind, flowing hair` 比描述头发如何在风中展开的长句更直接。也不要把氛围硬拆成碎 tag——`the drowsy heat of a summer afternoon` 比一串温度、光线、空气的小词更有力。判断标准：哪种写法更准、更省。

## 二、标准堆栈

### 单人图

```text
<product form/count/subject/identity>,

<expression/gaze/appearance/identity anchors>,

<outfit/accessories/clothing materials>,

<objects/action/pose/motion response>,

<framing/view angle/lens or focus>,

<spatial relations/scene/weather/story evidence>,

<2d composition/form rhythm/graphic/layout/text tags>,

<palette/value/saturation>,

<lighting/atmosphere>,

<special effects>,

<render/medium/texture>,

<complexity/quality tags>,

Text: <exact text when required>
```

**指定角色的省略规则**：用户指定了确定角色但没有指定服装时，角色外观锁开启。身份模块只保留角色标签和用户原有锚点；不得为填满堆栈而新增任何外观、体型、头发、服装、配饰、颜色、材质或角色设计元词。外观行或服装行没有用户原始内容时整行省略，不输出占位符。用户只要求一个局部外观变化时，仅保留该变化，不能顺带生成其他角色设计词。

实际交付必须遵守以上类别顺序：整个 Prompt 放在独立的 Markdown `text` 围栏代码块中；每个非空类别构成一个 Tag 模块，占一行，模块之间恰好空一行。行内是连续标签，最后一个 tag 后仍保留英文逗号，不加小标题、序号或中文分类名。没有内容的类别整段省略；不得输出尖括号占位符，不得把相邻类别合成一整条。换行不具有逗号的分隔作用。`Text:` 只在需要准确文字时出现，并作为绝对最后一段且不要求尾逗号。

编译顺序固定为：**组内逗号分隔 → 每行补尾逗号 → 模块间插入空行 → 最终逐行复检**。例如：

```text
1girl, solo, artist, painter, character design,

confident, slight smirk, looking at viewer, chin up, bright amber eyes,

standing, contrapposto, holding paintbrush, relaxed posture,
```

若写成三行但三行末尾没有 `,`，仍属于未完成的格式，不能交付。

### 无人物图

无人物图先决定数据语境。偏摄影的风景、动物肖像或静物可把 V5 的 `background dataset` 放在 base Prompt 最开头；动画、平面或绘画式无人物图不用它，直接从 `no humans`、主体物或地点开始：

```text
background dataset, no humans, abandoned train station,

wide shot,

one-point perspective, vanishing point, foreground railing, night, rain, empty platform, wet floor, vending machine, reflections,

diagonal composition,

blue and orange,

low-key lighting, backlit rain,

fake photograph, subtle film grain,

high complexity, detailed background,
```

### 版权角色

官方推荐前部顺序是人数、角色、作品、其他内容：

```text
girl, solo, character_name (series), <desired visible anchors>, <rest of stack>,
```

用户要求换装、重设计或精确外观时，显式写出需要保留或覆盖的特征。不要因为模型认识角色就省略用户真正关心的标签。

## 三、怎样拆复杂元素

模型熟知的属性拆成相邻标签——这是标签的主场：

```text
原句概念：黑红半透明暗纹披肩，风中展开
标签块：dark red capelet, sheer cape, patterned cape, wind, flowing fabric
```

拆之前先问两个问题：这个物件是不是英雄物件？拆开的每个属性是否都改变画面？陪衬物件收敛成一句即可：

```text
英雄物件：katana, sheathed sword, black scabbard, red tassels
陪衬物件：an old sheathed katana
```

拆分后检查每一项是否能在画面中单独看见；看不见的属性删掉。

## 四、什么时候使用短句

短句是常规工具，不是例外：

| 问题 | 先想 | 短句什么时候更好 |
|---|---|---|
| 氛围与感觉 | 少数几个氛围 tag | 一句概括更有力、不碎（`a quiet, rain-soaked night`） |
| 信息密度 | 一组属性标签 | 五六个碎标签不如一句短语（`a faceted amber perfume bottle on a marble pedestal`） |
| tag 覆盖不到的画面 | 近似 tag 组合 | 不常见场景、事件瞬间、特殊变形直接一句说清 |
| 多人施受 | `source#pointing`, `target#pointing` | 仍不清楚时一句说明谁指向谁 |
| 持物归属 | 每人独立角色栏、个人持物相邻 | 一句说明物品只属于谁 |
| 前后位置 | `foreground`, `background`, Custom Position | 一句说明前后左右 |
| 遮挡关系 | `partially obscured`, `text behind person` 等短块 | 一句说明哪些部分不能遮挡 |

短句放在它所属层的堆叠位置：氛围句靠近色光块，场景句在场景块，关系句跟在相关角色标签之后。句子不得复述已用 tag 表达的发色、服装、姿势、色盘和光线。

## 五、单人不拆栏，多人才拆栏

### 单人

默认把全部内容放入 base Prompt。不要为单人创建 `Character 1`；连续标签串更符合用户要的直接堆叠。

### 多人

V5 支持 base prompt + 最多 22 个独立角色提示栏。多人交付时每个栏位都使用独立 Markdown 小标题和代码块。Base 只放全局标签：

#### Base Prompt

```text
2girls,

full body,

indoors, stage, red curtains,

side-by-side, symmetrical composition,

limited palette,

spotlights,

high complexity, <quality>,
```

角色栏只放各自的标签：

#### Character 1

```text
girl, <identity>, <appearance>,

<outfit>,

<personal object>, <personal action>, <personal pose>,
```

#### Character 2

```text
girl, <identity>, <appearance>,

<outfit>,

<personal object>, <personal action>, <personal pose>,
```

- 人数 tag 只在 base prompt 出现。
- 角色栏用 `girl`、`boy` 或 `other`，不带数字。
- 角色栏顺序通常从上到下、从左到右；自定义位置不要与顺序冲突。
- 使用角色栏时不再使用 `|` 语法。
- 串色时在对应角色自己的 UC 中排除另一个角色的颜色或服装。

## 六、顺序、密度与去重

- Prompt 是最终蓝图的编译结果，不是展示内部扩写量的地方。
- 固定类别分段属于成品格式，不是可选美化；删除模块内部的意外断行，在每两个非空 Tag 模块之间保留恰好一个空行，并确保每个模块行都以英文逗号结尾。格式化或润色后必须重新扫描，不能让排版步骤吞掉尾逗号。
- 预设 Prompt 先拆成锁定块、可扩写块、任务块和完成度块；新增内容回到所属块，不统一追加末尾。
- 重要身份、角色名、主服装与主动作放前半。
- 角色外观锁开启时，角色名仍放前半；未由用户指定的外观行与服装行必须缺席，不能用默认补全维持“完整格式”。
- 同一对象的属性相邻，不把颜色、材质和装饰散落。
- 保留能从不同角度锁定同一对象的互补 tag；删除纯同义词。
- 标签越多不等于越好。官方提示上下文有限，过度冗长会稀释约束。
- 每增加一个 tag，必须回答它改变什么可见内容。
- 若输出不对，整组替换相关标签，不在末尾追加十个近义词。

## 七、强调与弱化

```text
{tag}              每层约 ×1.05
[tag]              每层约 ÷1.05
1.2::tag ::        数值增强，必须闭合
0.7::tag ::        数值弱化
-1::tag ::         定向移除或反转，V4.5+ 可用
```

使用顺序：

1. 先把关键 tag 前置。
2. 删除竞争或矛盾 tag。
3. 换成模型更熟悉的 tag。
4. 仍被忽略才从温和权重开始。

权重范围只包一个对象或一组紧密属性。例如 `1.2::black beret, tinted sunglasses ::` 可以作为头部识别块；不要把人物到背景全部一起加权。

## 八、复杂度与质量

- `low complexity`、`medium complexity`、`high complexity`、`ultra complexity` 控制信息复杂程度，不等于质量等级。
- 复杂服装、道具和完整背景可用 `high complexity`；平面海报可根据细节密度选择 `medium complexity` 或 `high complexity`。
- 不默认 `ultra complexity`，它可能破坏留白、色块和简洁轮廓。
- 每图必须从 [正面质量 Tag](positive-quality-tags.md) 选择一个非空质量行，并从 [负面质量 Tag](negative-quality-tags.md) 生成独立非空 UC。
- Quality Tags 开关会自动添加 `very aesthetic, masterpiece` 或 `amazing quality`，以及 `no text`；不要重复。

## 九、V5 特殊模式标签

这些是模式开关或成品语境，不是固定质量尾：

### 数据集起始标签

```text
fur dataset,
background dataset,
```

- `fur dataset`：用户明确要 furry/kemono 数据方向时放 base Prompt 最开头。
- `background dataset`：风景、动物肖像、静物和其他无人物图需要偏摄影数据方向时放最开头。
- 数据集标签只选需要的一种，不为了“更全”并列。

### Alpha 透明

```text
transparent background, has alpha, alpha transparency
```

- `transparent background`：背景本身透明，适合立绘、素材、贴纸和剪贴对象。
- `has alpha`：抽象地要求图像使用 alpha 通道，可放在粒子、火、光效等效果块之后。
- `alpha transparency`：场景内物体或效果本身半透明。
- 透明背景时删除完整地点、地面和复杂投影；半透明物仍需边缘、重叠色或折射证据。

### 视觉小说成品

```text
visual novel art, visual novel bg, visual novel cg,
visual novel chibi, visual novel sprite
```

按成品只选一个主标签：背景图强调无人物空间，CG 强调事件，sprite 强调清楚轮廓和透明背景，chibi 强调简化比例。不要将五个标签全部并列。

### 容量不是目标

官方当前文档给出 V5 Full base Prompt 约 1471 个有效 token、文字渲染约 750 token；V5 Curated 分别约 703 和 374。这里是能力上限，不是填满目标。仍以可见性、基数和冲突检查删词；漫画、多人与复杂场景需要容量时，优先保留关系和主体身份。

## 十、准确文字

需要文字时：

1. 在标签串中加入 `text, english text`、`japanese text` 或 `chinese text`。
2. 用 tag 说明版式：`typography, magazine cover, large title, bold typography`。
3. 只有精确遮挡或位置无法标签化时补一个短句。
4. `Text:` 放在 base Prompt 绝对最后，后面不再写任何 tag、句子或质量词。
5. 文字不出现时检查 Quality Tags 自动加入的 `no text`。

```text
magazine cover, poster design,

flat design, geometric background, typography, english text, large title, clean layout,

<quality>,

Text: AFTERIMAGE
```

## 十一、UC 也使用标签

- 每次都从 [负面质量 Tag](negative-quality-tags.md) 输出实际 UC 标签；不能写“使用默认预设”“无需补充”或留空。
- 通用质量底线必有；其余只追加当前图确实可能出现且需要排除的风险。
- UC 使用与 Prompt 分开的 Markdown `text` 围栏代码块，并沿用正向 Prompt 的类别顺序；每类排除 tag 独占一行且以英文逗号结尾，相邻模块之间空一行，无内容的类别省略，不加分类标题。
- 平面设计需要 `negative space`、`halftone` 或 `film grain` 时，注意 V5 Heavy 等预设可能自动排除这些内容。
- 多人图不要用会与目标人数冲突的 `extra characters` 泛化排除。
- `-1::concept ::` 适合移除一个明确概念；UC 适合一组不想要的结果。

## 十二、按症状替换标签块

| 症状 | 优先修改 |
|---|---|
| 角色不突出 | 前置角色/动作，减少背景 tag，增加明确景别与主体分离 tag |
| 服装变随机 | 按品类→颜色→材质→结构→装饰重排，删除互斥衣物 |
| 姿势糊 | 使用更短动作 tag，减少同时发生的动作和接触点 |
| 场景成纹理 | 保留地点 + 3–6 个大物件 + 透视/景别，删微小杂物 |
| 空间不可信 | 先改地平线/透视、遮挡顺序、尺度递减和支撑点，再删竞争镜头词 |
| 物件不成形 | 前置类别与关键部件，补尺度和材料，删除无关装饰与质量词 |
| 配色发脏 | 删除过多色名，改为主色块 + 辅色 + 一个强调色 |
| 光线混乱 | 只保留一个主光型、一个辅助或轮廓光 |
| 特效像贴纸 | 绑定来源和载体，统一方向，分配前中后景，删除无关微粒 |
| 风格混杂 | 只保留一个主媒介、一个线条模型和一个着色模型 |
| 画面太普通 | 替换动作、机位、背景类型或平面模式，不增加质量形容词 |
| 标签被忽略 | 前置、去冲突、确认自动补全，再温和加权 |
| 文字错误 | 缩短文字、加语言 tag、保持 `Text:` 最后、清除 `no text` 冲突 |
| 透明图带完整背景 | 前置 `transparent background`，删除地点/地面/天空，只保留主体接触阴影或透明效果 |
| 多格漫画串格 | 减少格数与每格文字，使用顺序视觉模块逐格绑定动作和台词 |

## 十三、官方依据

- [NovelAI：Tagging](https://docs.novelai.net/en/image/tags/)：已知标签、推荐顺序、特殊标签与复杂度。
- [NovelAI：Models](https://docs.novelai.net/en/image/models/)：V5 Full/Curated 的容量、多角色、漫画、文字、数据集与透明通道能力。
- [NovelAI：Image Generation Basics](https://docs.novelai.net/en/image/basics/)：tag/自然语言、顺序、上下文与强调。
- [NovelAI：Multi-Character Prompting](https://docs.novelai.net/en/image/multiplecharacters/)：base/角色栏、人数、位置与 action tags。
- [NovelAI：Strengthening & Weakening](https://docs.novelai.net/en/image/strengthening-weakening/)：括号、数值权重、闭合和负权重。
- [NovelAI：Quality Tags](https://docs.novelai.net/en/image/qualitytags/)：V5 自动质量标签及 `no text`。
- [NovelAI：Text Rendering](https://docs.novelai.net/en/image/textrendering/)：语言标签、`Text:` 位置和文字限制。
- [NovelAI：Prompt Chunks](https://docs.novelai.net/en/image/promptchunks/)：将发型、服装、角度等标签组保存和组合。
- [NovelAI：Character Creation](https://docs.novelai.net/en/image/tutorial-charactercreation/)：景别、相机角度和身体相关标签。
