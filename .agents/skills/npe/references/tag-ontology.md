# 标签本体：把词库组织成视觉关系系统

本模块规定所有标签的归属、优先级、互斥与组合方式。标签库不是按英文字母排列的词典，而是按“谁、处于什么状态、在哪里、怎样被看见”组织的视觉本体。最终输出不显示分类名或置信标记。

## 一、十八个标签槽位

每个标签只放进一个主要槽位；跨模块出现时，以主槽位决定排序与删改责任。

| 槽位 | 回答的问题 | 主模块 |
|---|---|---|
| 00 成品形态 | 海报、封面、场景、肖像、漫画还是设定图？ | 平面/顺序视觉/表现媒介 |
| 01 主体计数 | 有谁、多少、是否无人？ | 人物/主体物件 |
| 02 身份 | 角色、物种、职业、年龄段、非人物主体类别、识别锚 | 人物/主体物件 |
| 03 状态 | 情绪、表情、视线、朝向 | 人物 |
| 04 外观 | 发、眼、肤色、体征、头部配饰 | 人物 |
| 05 服装 | 品类、层搭、结构、材质、装饰、状态 | 服装 |
| 06 物件 | 道具类别、部件、材料、状态、归属 | 主体物件 |
| 07 动作 | 人与物、人与人、人与环境发生什么 | 姿势与手势 |
| 08 姿势 | 支撑、重心、躯干、四肢、手势、动态响应 | 姿势与手势 |
| 09 相机 | 景别、朝向、俯仰、旋转、镜头感 | 构图 |
| 10 空间 | 前后、遮挡、透视、尺度、接触、深度平面 | 空间推理 |
| 11 场景 | 地点、建筑、功能物、天气、事件痕迹 | 场景 |
| 12 二维组织 | 焦点、形状、节奏、留白、平衡、视线路径 | 构图/形状节奏 |
| 13 色彩 | 主色、辅色、强调色、明度、饱和度 | 色彩 |
| 14 光影 | 光源、方向、软硬、阴影、空气、反射 | 光影 |
| 15 特殊效果 | 效果源、载体、方向、深度、交互与衰减 | 特殊效果 |
| 16 表现 | 媒介、线条、着色、纹理、印刷、渲染 | 表现媒介 |
| 17 完成度 | 复杂度、焦点质量、边缘、材料与成品质量 | 正面质量 Tag |

`Text:` 不是槽位，而是 Prompt 的绝对终点。UC 是独立排除层，不与正向标签混排。

### 跨域标签的唯一主责

标签可以被多个模块讲解，但最终只出现一次，并由主槽位决定位置与删改：

| 标签/家族 | 主槽位 | 判定 |
|---|---|---|
| `rain`, `snow`, `fog`, `wind`, `storm` | 11 场景 | 天气条件；雨滴、水花、飞雪、风向响应进入效果/动作 |
| `depth of field`, `shallow depth of field`, `deep focus` | 09 相机 | 焦点/成像空间；不因官方把它列为特殊效果而重复 |
| `perspective`, `vanishing point`, `atmospheric perspective` | 10 空间 | 建立深度关系 |
| `backlighting`, `rim lighting`, `sidelighting`, `cast shadow` | 14 光影 | 光源、受光与阴影职责 |
| `bloom`, `lens flare`, `chromatic aberration`, `motion blur` | 15 特效 | 镜头或后期效果 |
| `light rays`, `sparks`, `water droplets`, `flying debris` | 15 特效 | 可见载体、运动与衰减 |
| `motion lines`, `speed lines`, `emphasis lines` | 15 特效 | 动作的图形化可视结果；方向仍服从 08 姿势 |
| `halftone`, `dithering`, `film grain`, `misregistration` | 16 表现 | 媒介/印刷/表面语言；只有暂态动画化使用时才视为特效 |
| `drop shadow` | 12 二维组织或 15 特效 | 字/图形层级归二维；漂浮物或超现实事件归特效 |
| `refraction`, `caustics` | 15 特效 | 透明介质和光源由 06 物件、14 光影提供依赖 |
| `flowing hair`, `flowing fabric`, `trailing fabric` | 08 姿势 | 身体/服装的动态响应，不在天气或特效段重复 |
| `smoke`, `steam`, `haze` | 11 场景或 15 特效 | 常驻空气归场景；由火、引擎、食物或冲击产生时归特效 |

“主责”不限制模块引用，而是防止同一词被多次输出。条件化标签按当前画面的视觉职责选择一个槽位。

## 二、标签记录的七个属性

内部处理每个候选标签时，至少知道：

```text
owner: 属于哪个人物、物件或全局画面
slot: 位于哪个标签槽位
visibility: 当前景别是否看得见
confidence: 已知标签 / 常见标签 / 原子短语
priority: 硬约束 / 识别锚 / 支持 / 可删
compatibility: 与哪些标签互补或互斥
evidence: 它改变画面中的哪个可见位置或关系
```

这些属性只用于内部选择，不能输出成 JSON、表格或设计报告，除非用户要求分析。

## 三、标签可信度

### D：有文档依据的已知标签

NovelAI 官方文档、自动补全或 Danbooru 标签组明确收录的标签。优先使用：

```text
1girl, solo, portrait, upper body, cowboy shot, full body,
wide shot, from above, from behind, from below, from side,
dutch angle, perspective, vanishing point, atmospheric perspective,
depth of field, foreshortening, foreground, background,
standing, sitting, kneeling, contrapposto, crossed arms,
hand in pocket, looking at viewer, backlighting, sidelighting,
limited palette, flat color, high contrast, magazine cover
```

### C：常见 Danbooru 风格复合标签

语义原子化、可见、与现有标签构词一致，但具体模型熟悉度需以 NovelAI 自动补全确认：

```text
three-quarter view, asymmetrical composition, diagonal composition,
foreground framing, overlapping silhouettes, visual hierarchy,
color block background, editorial layout, flowing coat
```

### A：原子可见短语

没有稳定标签时才使用，长度通常 2–6 个词：

```text
low horizon, narrow background band, weight on one leg,
right-side negative space, single chiffon back panel,
warm doorway light, text behind character
```

输出不显示 D/C/A。一个概念已有 D 级标签时，不用 A 级长短语替代。A 级短语仍不能变成解释句。

## 四、块内次序

同一对象按这个顺序排列：

```text
对象/品类 → 固有属性 → 结构/部件 → 材质/表面 → 装饰 → 状态 → 动作/关系
```

示例：

```text
capelet, dark red cape, sheer cape, patterned cape, ornate brooch, flowing fabric
katana, black scabbard, silver bird ornaments, red tassels, sheathed sword, holding katana
```

颜色紧贴它修饰的对象。`red, black, cape, gloves` 不如 `dark red cape, black gloves` 清楚。

## 五、基数：每类选多少

| 类别 | 默认基数 | 何时增加 |
|---|---:|---|
| 主体计数 | 1 | 不增加 |
| 角色名/身份 | 0–2 | 版权角色、明确职业或物种 |
| 主情绪 | 1 | 第二项只能补可见表现 |
| 视线 | 1 | 多人各自一项 |
| 发/眼/识别锚 | 3–8 | 原创角色或精确换装 |
| 单件核心服装 | 2–6 | 品类、颜色、结构、材质、装饰、状态互补 |
| 主动作 | 1 | 可加一个准备/结果状态 |
| 姿势 | 3–7 | 基础姿态、支撑、躯干、肢体、手势、动态响应 |
| 景别 | 1 | 不增加 |
| 水平朝向 | 1 | 不增加 |
| 垂直角度 | 0–1 | 叙事需要时 |
| 主构图 | 1 | 最多一个辅助结构 |
| 深度线索 | 2–4 | 完整场景或强透视 |
| 地点 | 1 | 混合空间须有主从 |
| 主光 | 1 | 最多一个辅助/轮廓光 |
| 主特效 | 0–1 | 可加 0–1 个辅助效果、0–2 个微效果 |
| 色盘 | 1 套 | 2–3 大色域 + 1 小强调 |
| 表现媒介 | 1 主 + 0–2 辅 | 混合媒介确实可见时 |
| 正面质量 | 4–6 | 从正面质量库按任务风险挑选，并直接嵌入最终 Prompt |

## 六、互斥族

这些标签属于“先选择，再输出”，默认不能并列高强度主导：

```text
portrait / upper body / cowboy shot / full body / wide shot
from above / eye level / from below
from front / from side / from behind
centered composition / rule of thirds / strongly off-center
symmetrical composition / asymmetrical composition
simple background / detailed location
flat design / deep photographic space
shallow depth of field / deep focus
soft lighting / hard lighting
high-key lighting / low-key lighting
monochrome / multicolored palette
flat color / painterly volumetric rendering
clean print / distressed photocopy texture
static pose / explosive action pose
```

有意混合时必须说明主次，例如“平面人物 + 轻微空间阴影”，不能让两种模式等权争夺。

## 七、依赖链

一个标签若需要可见结果，必须带至少一个响应标签：

| 触发标签 | 至少一个响应 |
|---|---|
| `wind` | `flowing hair`, `fluttering cape`, `flying debris` |
| `rain` | `wet clothes`, `puddle`, `water droplets`, `reflections` |
| `from below` | 低地平线、近端肢体放大、可见鞋底或仰视建筑线之一 |
| `from above` | 高地平线、可见地面图形、帽肩手势之一 |
| `holding weapon` | 手型、武器方向、肩髋受力或视线响应 |
| `heavy object` | 双手支撑、躯干反倾、宽支撑面或压缩姿势 |
| `backlighting` | `rim lighting`, `silhouette`, `light rays` 之一 |
| `transparent fabric` | 后方颜色/轮廓可见、边缘反光或重叠色 |
| `text` | 语言标签、标题层级或 `Text:` 内容 |
| `negative space` | 强主体轮廓、安静色域或文字职责 |

没有响应的触发标签优先删除，而不是继续加抽象形容词。

## 八、所有权与关系图

多人、持物和复杂场景先在内部形成关系图：

```text
character A --holds--> object X
character B --looks at--> character A
object X --overlaps--> character A torso
character A --stands on--> midground platform
foreground railing --partially obscures--> lower legs
title --behind--> character silhouettes
```

把每个节点的属性放在它附近；base Prompt 只放全局空间与构图。能用角色栏、Custom Position、`source#` / `target#` / `mutual#` 或短标签解决时，不写关系句。

## 九、可见性传播

景别决定后续标签是否有资格进入 Prompt：

| 景别 | 高价值可见区 | 通常删除 |
|---|---|---|
| close-up / portrait | 眼、嘴、皮肤、耳饰、领口 | 鞋、地面、小型全身道具 |
| upper body | 脸、手、肩胸层搭、短持物 | 裙摆全貌、袜鞋、足部动作 |
| cowboy shot | 脸、手、腰髋、主要服装轮廓 | 鞋底细节、远景微小证据 |
| full body | 姿势、鞋、地面接触、长服装 | 过密毛孔、微型眼妆描述 |
| wide shot | 人物—环境关系、尺度、路线 | 细小首饰、指尖姿态、复杂瞳孔 |

用户硬约束与景别冲突时，优先改景别；若景别不可改，保留身份标签但不堆不可见质量词。

## 十、标签规范化

- 统一小写；角色/作品名使用模型或官方补全认可的规范形式。
- 逗号后留空格；删除空标签、双逗号、空类别行和类别内部的意外断行；保留 [V5 标签写法](prompt-craft.md) 规定的类别间强制换行。
- 同义标签选一个最熟悉者；互补标签保留不同属性职责。
- 拼写错误、伪分辨率和重复质量词不能当作审美资产。
- `official art`、媒介与时代标签只有用户需要该成品语境时才加入，不冒充画师风格。
- 本通用本体库不收画师姓名、画师 tag 或署名式风格权重；只有用户显式启用画师设计时，才由独立的 [画师 Tag](artist-tags.md) 条件模块提供 1–4 个。

## 十一、按任务加载

| 用户请求 | 必读模块 |
|---|---|
| 优化现有 Prompt | 本体、提示词写法、相关内容模块、正面质量、负面质量 |
| 自由设计人物图 | 审美、人物、服装、姿势、构图、色彩、光影 |
| 完整场景 | 空间、场景、构图、色彩、光影、表现媒介 |
| 产品/载具/机械/静物 | 主体物件、空间、构图、色彩、光影、表现媒介 |
| 动作或奇幻特效 | 姿势、空间、构图、光影、特殊效果、色彩 |
| 海报/封面 | 审美、形状节奏、构图、平面、英文排版、色彩 |
| 漫画/分格 | 顺序视觉、构图、人物/物件、英文排版、表现媒介 |
| 多人互动 | 人物、姿势、空间、构图、多人 V5 规则 |
| 模糊主题 | 全部核心设计模块，先收敛再输出 |

## 十二、资料依据

- [NovelAI：Tagging](https://docs.novelai.net/en/image/tags/)：已知标签、复杂度、审美标签与模型提示。
- [NovelAI：Character Creation](https://docs.novelai.net/en/image/tutorial-charactercreation/)：主体、景别、相机角度与服装标签。
- [Danbooru：Tag Groups](https://danbooru.donmai.us/wiki_pages/tag_groups)：按图像构图、身体、服装、物件、地点等组织标签。
- [Danbooru：Image Composition](https://danbooru.donmai.us/wiki_pages/tag_group%3Aimage_composition)：视角、透视、焦点、景别、格式和技法标签。
