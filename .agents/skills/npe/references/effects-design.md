# 特殊效果标签库：光学、天气、运动、能量与后期

特效不是最后撒在画面上的装饰。每个特效必须知道来源、运动方向、所在深度、影响对象、颜色职责和叙事作用。最终 Prompt 只输出标签块，不输出特效说明。

## 一、特效标签池

### NovelAI 官方列出的特殊效果

```text
backlighting, bloom, bokeh, chromatic aberration,
depth of field, diffraction spikes, dithering,
drop shadow, emphasis lines, speed lines, motion lines,
glitch, halftone, lens flare, motion blur, soft focus
```

这些标签在 NovelAI Art Styles 文档中被明确列为特殊效果。部分 UC 预设会排除 `chromatic aberration`、`halftone` 等效果，使用时检查冲突。

### 光束、光斑与高亮

```text
light rays, sunbeam, moonbeam, spotlight,
crack of light, dappled sunlight, dappled moonlight,
window shadow, lens flare, heavy lens flare,
bloom, glare, glint, sparkle, diffraction spikes,
light particles, glowing particles, light trail,
neon glow, rim lighting, silhouette
```

区分：`sparkle` 多为星形短暂闪点；`glint` 常位于金属或锋利固体；`diffraction spikes` 更像真实或夸张的放射光刺；`bokeh` 是焦外光斑，不是任意圆点装饰。

### 透明、折射与光学介质

```text
refraction, caustics, dispersion (optics),
subsurface scattering, iridescent, prism,
rainbow, chromatic aberration, glass reflection,
window reflection, underwater, water caustics,
transparent object, translucent, double exposure
```

折射必须有透明介质，焦散需要水、玻璃或其他聚光/折光表面，色散需要棱镜、水晶或强边缘光。

### 空气介质与粒子

```text
fog, mist, haze, smoke, steam, dust,
dust particles, light particles, floating particles,
ash, embers, sparks, glowing particles,
snowflakes, raindrops, water droplets, bubbles,
flying petals, falling leaves, feathers, confetti
```

原子补充：

```text
foreground particles, backlit dust, drifting smoke,
ground-level fog, distant haze, particle trail,
sparse particles, dense particles
```

粒子需要尺度递减、前后遮挡或焦点变化，不能在全画面均匀铺一层相同大小点阵。

### 天气效果

```text
rain, heavy rain, drizzle, snow, heavy snow,
blizzard, hail, storm, thunderstorm, lightning,
wind, strong wind, fog, mist, sandstorm,
sunshower, rainbow, wet clothes, wet hair,
puddle, splashing water, reflections, breath
```

天气必须留下可见结果：雨对应湿表面与反光，雪对应堆积和冷空气，风对应轻软物方向，雷暴对应云层与瞬时高反差。

### 运动与速度

```text
motion blur, motion lines, speed lines,
emphasis lines, afterimage, action lines,
light trail, long exposure, panning,
flying debris, dust trail, splash,
hair blowing, flowing fabric, trailing fabric
```

`motion blur` 负责成像模糊，`motion lines` / `speed lines` 是图形符号，`afterimage` 表示连续位置残影。通常选一种主速度语言，不三种全开。

### 冲击、破碎与飞散

```text
impact, shockwave, explosion, blast, smoke cloud,
sparks, embers, flying debris, shattered glass,
broken glass, glass shards, cracks, cracked ground,
dust cloud, rubble, fragments, splash,
impact lines, radial lines, screen shake
```

原子补充：

```text
radial debris, outward motion, impact point,
debris trail, foreground shards, distant smoke plume
```

破碎物从冲击点向外，尺度与速度随深度变化。碎片不能全部挡住脸、手或核心动作。

### 火、热与燃烧

```text
fire, flames, embers, sparks, smoke,
burning, smoldering, heat haze, firelight,
backlit smoke, charred surface, glowing cracks,
muzzle flash, flare, explosion
```

火焰需要燃料/对象、亮核、烟与邻近受光之一。蓝焰、魔法火等特殊色需要把色彩职责限制在火焰和受光边缘。

### 水、冰与液体

```text
water, splash, splashing water, water droplets,
rain, wet floor, puddle, ripples, waves,
underwater, bubbles, caustics, refraction,
ice, frost, icicles, snowflakes, crystal shards,
frozen surface, condensation
```

水花方向必须响应动作或冲击；冰效强调硬边、透明、裂纹与冷色反光，不只叠 `blue glow`。

### 电、能量与魔法

```text
electricity, lightning, electric sparks,
energy, energy ball, energy beam, laser,
aura, glowing aura, sparkling aura,
magic, magic circle, runes, glowing runes,
spell, casting spell, magical particles,
floating objects, levitation, portal,
glowing eyes, glowing weapon, light trail
```

原子补充：

```text
energy concentrated in hand, circular energy flow,
electric arcs around weapon, portal rim light,
magic particles following gesture, fading energy trail
```

魔法效果必须绑定施法手势、武器、符号或空间入口。不要让光圈、闪电、粒子和火焰各自成为独立主题。

### 暗影、幽灵与异常空间

```text
darkness, shadow, colored shadow, silhouette,
cast shadow, long shadow, distorted shadow,
ghost, transparent body, afterimage,
double exposure, reflection, mirror image,
glitch, distortion, floating objects,
portal, space distortion, surreal
```

幽灵/异常效果优先使用透明度、错位轮廓、失真阴影或局部色差中的一到两种，不依赖一串抽象恐怖词。

### 数字故障与屏幕效果

```text
glitch, glitch art, scanlines, chromatic aberration,
pixelation, dithering, color channel offset,
compression artifacts, digital noise, distortion,
screen glow, hologram, holographic interface,
data stream, projected display, transparent screen
```

### 印刷、漫画与图形效果

```text
halftone, ben-day dots, screentone, dithering,
drop shadow, offset shadow, misregistration,
emphasis lines, speed lines, motion lines,
radial lines, impact lines, speech bubble,
sound effects, collage, paper texture
```

### 镜头后期与合成

```text
depth of field, bokeh, soft focus, bloom,
lens flare, vignetting, film grain,
chromatic aberration, color grading,
high dynamic range, overexposure,
double exposure, silhouette, motion blur
```

后期不能代替空间、光源和动作。`film grain`、`vignetting`、`chromatic aberration` 每次最多选少量，并服从主媒介。

## 二、特效六元组

每个主要特效内部定义：

```text
source: 从哪里产生
carrier: 依附于光、空气、水、物件还是身体
direction: 向哪移动或扩散
depth: 前景 / 中景 / 背景
interaction: 照亮、遮挡、推动或损伤什么
decay: 如何变弱、消散或落地
```

例如“刀刃电弧”：

```text
glowing katana, electricity, electric arcs around blade,
blue-white sparks, light trail, rim-lit hand,
fading sparks, dark background
```

Prompt 不写六元组名称，只输出可见标签。

## 三、特效层级预算

每张图默认：

```text
1 个主特效：决定事件和最大形状
0–1 个辅助特效：解释光、空气或运动
0–2 个微效果：高光、颗粒或小碎片
```

示例：

- 主特效 `portal`，辅助 `fog`，微效果 `light particles`。
- 主特效 `heavy rain`，辅助 `wind`，微效果 `water droplets`。
- 主特效 `motion blur`，辅助 `dust trail`，不再叠 `speed lines, afterimage`。

当特效标签数超过主体动作和空间标签时，特效已经吞掉画面，必须删减。

## 四、深度分配

### 前景

```text
foreground sparks, foreground shards, blurry particles,
foreground smoke, large raindrops, lens flare
```

前景效果大、少、可裁切，用来建立镜头在场感；不能覆盖脸和主手势。

### 中景

```text
effect source, impact point, glowing weapon,
magic circle, splash, character interaction,
sharp particles, strongest contrast
```

主特效来源和人物动作在中景最清楚。

### 背景

```text
distant smoke, haze, light rays, fading particles,
distant lightning, low-contrast embers,
atmospheric perspective
```

背景效果尺寸更小、对比更低、密度更疏或被空气统一。

## 五、方向与动作一致

- 风、雨、头发、披风、烟和粒子共享主风向。
- 冲击碎片从作用点辐射，拖尾朝运动反方向。
- 魔法粒子沿手势、法阵或武器路径，不随机环绕全身。
- 水花遵循接触面和重力，火焰/烟向上但受风偏转。
- 镜头光晕与强光源在同一轴附近；无光源不使用大 lens flare。
- `motion blur` 沿运动方向延展，不把静止背景和主体全部同样模糊。

## 六、颜色职责

特效色只有三种合理职责：

1. **主色延伸**：红色火焰延续红黑海报。
2. **补色强调**：冷青背景中的小面积暖橙火花。
3. **空间分层**：近处暖、远处冷，或相反但有统一空气色。

特效通常是最高局部饱和或亮度点，因此不能在每个角落重复。彩色光要改变受光面，而不是只画发光轮廓：

```text
cyan magic circle, cyan rim light, cyan reflected light on gloves,
dark navy background, limited palette
```

## 七、与构图和形状的关系

| 构图职责 | 适合特效 |
|---|---|
| 引向焦点 | 光束、拖尾、雨线、速度线 |
| 框住焦点 | 烟环、门缝光、弧形能量、前景碎片 |
| 建立放射 | 爆炸、法阵、冲击波、太阳芒 |
| 建立深度 | 雾、粒子尺度、前景雨滴、远景烟 |
| 打破重复 | 单一火花、故障块、破裂玻璃 |
| 连接人物 | 共享光、能量束、飞散路径、同一风向 |

特效必须服从一个主形。爆炸、法阵、光束和烟云同时使用会产生四个互相竞争的形状中心。

## 八、特效原型

### 雨夜都市

```text
night, heavy rain, strong wind, wet clothes,
wet pavement, puddle, reflections, water droplets,
backlighting, rim lighting, distant haze,
foreground raindrops, limited palette
```

### 拔刀冲击

```text
drawing sword, glowing blade, sparks,
motion lines, flying debris, radial impact lines,
light trail, rim-lit hands, dark background
```

### 安静魔法

```text
casting spell, open hand, magic circle,
floating objects, sparse magical particles,
soft glow, reflected light on face,
dark room, limited palette
```

### 门缝电影光

```text
half-open door, crack of light, light rays,
backlit dust, long doorframe shadow,
silhouette, cool ambient fill, dark interior
```

### 故障海报

```text
graphic design, glitch, color channel offset,
scanlines, halftone, misregistration,
distorted typography, limited colors,
clean silhouette, controlled texture
```

### 水下光学

```text
underwater, bubbles, floating hair,
water caustics, refraction, light rays,
blue-green palette, atmospheric perspective,
soft focus, sparkling particles
```

## 九、冲突与 UC

- `soft focus`、`motion blur`、`depth of field` 同时过强会抹掉主体结构。
- `bloom`、`overexposure`、`lens flare`、`light rays` 全开会丢失色彩和边缘。
- `film grain`、`halftone`、`scanlines` 属不同纹理语境，最多选一个主纹理家族。
- `speed lines` 适合图形/漫画速度，电影场景优先 `motion blur` 或真实飞散物。
- `chromatic aberration` 是故障/镜头效果，不默认代表高级感。
- 特效需要的标签若被 V5 UC 预设排除，应调整 UC，而不是无止境加权。
- 火、烟、碎片、雨雾不能无来源地覆盖整张图。

## 十、标签库维护规则

新增效果不是把新词追加到末尾。每个候选效果先建立内部记录：

```text
canonical tag: 首选写法
family: 光学 / 介质 / 天气 / 运动 / 冲击 / 元素 / 能量 / 异常 / 故障 / 印刷 / 后期
confidence: D 已知 / C 常见 / A 原子短语
source and carrier: 来源与载体
direction and depth: 主方向与前中后景
interaction and decay: 影响对象与衰减方式
color role: 主色延伸 / 唯一强调 / 空间分离
dependencies: 必须伴随的可见响应
conflicts: 不应同时高强度使用的效果
```

维护时遵循：

1. 先查 NovelAI 自动补全、官方文档和 Danbooru 当前标签，再决定 D/C/A。
2. 同义词归并为一个 canonical tag；只有视觉职责不同才并存，如 `sparkle`、`glint` 与 `diffraction spikes`。
3. 新词必须填补来源、载体、方向、深度、交互或衰减中的真实空位；只表示“更酷”不收录。
4. 每个新家族至少补一个依赖例和一个冲突例，不只存孤立词。
5. 过时、拼写不稳或模型不响应的词降级为原子短语或删除，不靠无限加权维护。
6. 本特效库继续禁止画师、工作室或署名式风格标签；显式画师请求由独立条件模块处理，不能混进特效家族。

## 十一、最后检查

- 主特效来源是否可见或可推断？
- 特效是否响应人物动作、环境事件或光源？
- 前中后景尺度、清晰度和密度是否变化？
- 运动方向是否一致，拖尾是否朝反方向？
- 特效色是否只有一个明确职责？
- 是否保住脸、手、握点、文字和叙事证据？
- 删除任一特效后若故事不变，它是否只是噪声？

## 十二、资料依据

- [NovelAI：Art Styles—Special Effects](https://docs.novelai.net/en/image/tutorial-artstyles/)：官方特殊效果标签与 UC 冲突提醒。
- [NovelAI：Undesired Content](https://docs.novelai.net/en/image/undesiredcontent/)：不同 UC 预设可能排除的颗粒、色差和印刷效果。
- [Danbooru：Image Composition](https://danbooru.donmai.us/wiki_pages/tag_group%3Aimage_composition)：成像技法、光效、运动、纹理与构图效果标签。
- [Danbooru：Lighting](https://danbooru.donmai.us/wiki_pages/tag_group%3Alighting)：方向光、光束、焦散、折射、光源与阴影标签。
- [Danbooru：Sparkle](https://danbooru.donmai.us/wiki_pages/sparkle)：sparkle、glint、diffraction spikes 与 light particles 的区别。
- [Pixar RenderMan：Incredible Cinematography](https://renderman.pixar.com/stories/incredible-cinematography)：用光的图案、颜色和方向建立焦点、情绪和叙事。
