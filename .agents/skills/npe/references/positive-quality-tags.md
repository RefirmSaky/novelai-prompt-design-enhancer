# 正面质量 Tag：每次必选并嵌入 Prompt

本模块是 NPE 的**强制收尾模块**。lite、npe、npeX 每次生成成品前都必须完整读取，并从本库组合一个非空的正面质量行，直接写入最终 Prompt 的最后一个 tag 类别；不得单独解释，不得用“高质量”中文说明代替。

正面质量只确认已经完成的画面设计，不负责发明故事、场景、姿势、光影或媒介。先完成蓝图和 [V5 标签编译](prompt-craft.md)，再选择质量标签；不能用 `ultra detailed`、十个同义质量词或极端复杂度掩盖设计缺口。

## 一、每次固定完成四项选择

```text
1 个总体质量 tag
+ 1 个审美完成度 tag
+ 1 个复杂度 tag
+ 1–3 个当前焦点的专项质量 tag
= 4–6 个正面质量 tag
```

四项都必须完成，但同一标签已经在 Prompt 其他类别出现时只保留一次。最终质量行永远非空，并位于表现媒介之后、可选 `Text:` 之前。

### 1. 总体质量：选一个

```text
best quality, amazing quality, great quality
```

### 2. 审美完成度：选一个

```text
masterpiece, top aesthetic, very aesthetic
```

### 3. 复杂度：按画面选一个

```text
low complexity, medium complexity, high complexity, ultra complexity
```

- `medium complexity`：清爽肖像、立绘、留白海报、单一产品。
- `high complexity`：NPE 默认的完整人物、丰富服装或叙事场景。
- `ultra complexity`：只有多层场景、复杂机械、群像或极致模式确实需要时使用；不能成为 npeX 固定尾巴。
- `low complexity`：极简图形、符号化插画或大面积纯净形状；它不是低质量。

### 4. 专项质量：选 1–3 个

只强化当前画面的主焦点、最脆弱结构或主媒介。不要在十二类各拿一个词。

## 二、专项质量词库

### 人物、脸与轮廓

```text
detailed face, expressive eyes, beautiful detailed eyes,
detailed hair, hair strands, detailed skin,
clean silhouette, readable silhouette
```

特写优先脸、眼和发；全身图优先轮廓，不追加看不见的皮肤微细节。

### 解剖、手与动作

```text
correct anatomy, anatomically correct, detailed hands,
five fingers, clear pose, natural pose, readable action,
coherent motion, precise gesture
```

姿势冲突必须先改正向动作，质量词不能修复两个互斥姿势。手是主焦点时才使用 `detailed hands, five fingers`。

### 服装、饰品与材料

```text
detailed clothes, fabric texture, detailed fabric,
precise embroidery, detailed accessories, ornate jewelry,
material separation, reflective metal, readable transparency
```

只强化英雄服装或主材料；不能让所有衣片、首饰和纹理同时成为最高密度。

### 武器、机械、产品与透明物

```text
precise details, consistent geometry, precise parts,
clean intersections, material separation, controlled reflections,
consistent reflections, clean glass edges, sharp focal details,
polished product rendering
```

优先结构一致、交界、材料分离和反射方向，不用 `intricate` 替代部件设计。

### 场景、空间与背景

```text
detailed background, detailed architecture, environmental details,
atmospheric perspective, coherent perspective, depthness,
controlled highlights, clear focal hierarchy
```

完整场景选择 1–2 个；纯色背景、透明背景和留白海报不得加入 `detailed background`。

### 平面设计、海报与文字

```text
precise composition, visual hierarchy, clean layout,
crisp typography, readable text, clean silhouette,
color separation, balanced negative space
```

需要粗糙印刷、复印、丝网或错版时，不用 `clean lines` 抹掉媒介特征；改选层级、构图或文字可读性。

### 特效与运动

```text
clear effect source, directional motion, coherent motion,
depth-separated effects, controlled particles,
clean light trails, clear impact point, consistent reflections
```

特效先在效果模块建立来源、载体、方向与衰减；这里最多强化两个结果。

### 表现媒介与成品气质

```text
clean lineart, precise lineart, varied line weight,
clean coloring, crisp shadow shapes, smooth gradients,
polished illustration, polished anime illustration,
refined portrait, controlled texture
```

选择与主媒介相容的一项。故意粗糙、颗粒、柔焦或手绘时不得用相反的“clean/crisp”词覆盖它。

## 三、组合示例

示例只说明选择逻辑，不是固定尾巴：

```text
动态全身：best quality, top aesthetic, high complexity, clean silhouette, correct anatomy, fabric texture
电影场景：amazing quality, masterpiece, high complexity, detailed background, atmospheric perspective, controlled highlights
平面海报：best quality, top aesthetic, medium complexity, precise composition, visual hierarchy, clean layout
产品主视觉：great quality, very aesthetic, medium complexity, consistent geometry, material separation, controlled reflections
```

## 四、自动 Quality Tags 去重

NovelAI V5 自动开关可能加入 `very aesthetic, amazing quality, no text` 或 `very aesthetic, masterpiece, no text`。本技能仍必须输出一个非空正面质量行：

- 用户未说明开关状态时，优先选择不会与常见自动组合完全重复的 `best quality` 或 `great quality`、`top aesthetic`、一个复杂度和专项质量。
- 用户明确启用自动标签时，删除与自动项完全相同的词，但保留复杂度与专项质量，并从未被自动加入的总体/审美词中各选一个。
- 用户需要准确文字时，不把 `no text` 写入正面质量行，并提醒自动 Quality Tags 可能与文字冲突。

## 五、输出规则

```text
<表现媒介、纹理、渲染>,

<4–6 个正面质量 tag>,

Text: <仅在需要准确文字时出现>
```

质量行必须作为独立 Tag 模块直接嵌入 `Prompt` 的 Markdown 代码块，不能输出为 `Quality:`、说明段或第二份提示词。它与前一模块、可选 `Text:` 之间各空一行；行内用逗号分隔，且最后一个质量 tag 后也保留英文逗号，保持 [固定类别分段](prompt-craft.md#二标准堆栈)。

## 六、最后检查

- 是否确实输出了一个非空正面质量行？
- 是否恰好选择一个总体质量、一个审美完成度和一个复杂度？
- 专项质量是否只强化当前主焦点或最脆弱结构？
- 是否删除自动标签、前文与本行内部的重复？
- 是否避免 `ultra detailed`、互斥媒介和不必要的 `ultra complexity`？
- 质量行是否位于 Prompt 末端、可选 `Text:` 之前？
- 质量行是否独立成段，没有与表现媒介或其他模块合并？
- 质量行最后是否保留英文逗号？

## 七、官方依据

- [NovelAI：Quality Tags](https://docs.novelai.net/en/image/qualitytags/)：V5 自动质量组合会追加在 Prompt 末尾，并占用上下文。
- [NovelAI：Tagging](https://docs.novelai.net/en/image/tags/)：官方质量、审美与复杂度标签及其用途。
- [NovelAI：Text Rendering](https://docs.novelai.net/en/image/textrendering/)：准确文字需要 `Text:` 位于绝对末尾，自动 `no text` 可能影响短文字。
