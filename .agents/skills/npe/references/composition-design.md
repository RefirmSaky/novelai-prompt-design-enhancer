# 构图设计：叙事中心、画面中心与视线路径

本模块负责二维画面中的景别、机位、主体位置、视觉重量、焦点、动势与阅读路径。三维前后、透视、遮挡、支撑和镜头距离统一交给 [空间推理](spatial-reasoning.md)；形状分组和节奏交给 [形状与节奏](form-rhythm-design.md)。先选择一个景别、一个主要角度和一个构图骨架，再补必要标签。

## 项目审美在构图中的执行

构图服从 [项目审美预设](aesthetic-direction.md)，天然偏向故事感、氛围感、大纵深、强平面构成与非呆板观看关系。用户没有指定构图时，不接受无意识的平视居中和证件照式站桩；但 `centered, straight-on, eye level` 本身不是禁词，仪式、平静、图标、角色设定或正面对峙需要时可以有意使用。

先回答五问：

1. 哪个瞬间最能讲故事，前一秒和后一秒分别是什么？
2. 主光先揭示动作、神态、证据还是去向，阴影保留什么？
3. 观众为什么从这个距离和角度看？
4. 主体、环境、光影和负形怎样形成“主事件 → 环境证据 → 余韵”的阅读路径？
5. 构图是偏心、对角、框景、负空间、居中对称还是其他骨架？为什么它最适合当前情绪？

常用的非呆板策略包括：仰俯改变权力与空间关系，偏心给环境叙事留出面积，对角与引导线制造方向，前景框景增强介入和纵深，背影/回望建立悬念。一次只选一个主骨架和最多一个辅助结构，不把所有“动态构图”标签同时加入。

## 构图标签池

### 画幅方向与成品格式

```text
tall image, wide image, widescreen, square image,
portrait orientation, landscape orientation,
vertical composition, horizontal composition,
panorama, letterboxed, pillarboxed,
cover, magazine cover, poster, album cover,
reference sheet, character chart, lineup, collage
```

`tall image`, `wide image`, `widescreen`, `panorama`, `letterboxed` 等有 Danbooru/NovelAI 语境；`portrait orientation` 等原子短语用于补充。画幅方向应与人物动作线、空间原型和文字区域一致。

### 景别（从近到远）

```text
extreme close-up, close-up, portrait, upper body,
lower body, cowboy shot, feet out of frame, foot out of frame,
full body, wide shot, very wide shot, establishing shot
```

景别与要展示的服装/动作一致。大量腿部、鞋和长裙标签需要 `full body`；脸部细节主导时使用 `portrait` 或 `close-up`。

### 相机角度与朝向

```text
facing viewer, from front, from side, profile, three-quarter view,
from behind, looking back, from above, high angle,
from below, low angle, dutch angle, tilted camera,
sideways, upside-down, straight-on, high up,
overhead shot, worm's-eye view, pov, from outside,
fisheye, panorama, isometric, rotated,
foreshortening, perspective
```

通常选一个垂直角度 + 一个水平朝向；`from below, facing viewer` 合理，`from above, from below` 冲突。

### 主体位置与裁切

```text
off-center, asymmetrical composition, left side, right side,
foreground, background, close to viewer, distant, subject emphasis,
centered, centered composition,
cropped, partially cropped, out of frame, feet out of frame,
head out of frame, eyes out of frame, arm out of frame,
knees out of frame, cropped legs, cropped torso, cropped arms,
cropped shoulders, cropped head, face out of frame
```

### 构图骨架

```text
rule of thirds, diagonal composition, frame within a frame,
foreground framing, wide negative space, leading lines,
cinematic composition, dynamic composition, graphic composition,
vanishing point, one-point perspective, two-point perspective,
triangular composition, radial composition, circular composition
```

### 动势与节奏

```text
dynamic angle, dynamic pose, action shot, motion blur,
speed lines, motion lines, diagonal lines, strong perspective,
foreshortening, wind, flowing hair, flowing fabric,
flying debris, floating objects, repeated shapes
```

### 焦点与深度

```text
depth of field, shallow depth of field, deep focus,
selective focus, blurry foreground, blurry background,
foreground framing, atmospheric perspective, depthness,
high contrast, spot color, subject focus,
eye focus, hand focus, hair focus, clothes focus,
object focus, reflection focus, text focus,
vehicle focus, weapon focus, soft focus
```

平面海报优先 `graphic composition, negative space, centered/asymmetrical composition`；完整场景再使用景深和空气透视。除非有意混合，不同时让平面和摄影景深高强度主导。

### 多主体排列

```text
side-by-side, back-to-back, face-to-face,
heads together, shoulder-to-shoulder, eye contact,
group profile, lineup, column lineup, circle formation,
symmetrical group, triangular group, staggered formation,
overlapping silhouettes, unequal scale, depth layering
```

多主体排列先确定主角、次角和深度平面。`symmetrical group`, `triangular group`, `staggered formation` 等属于原子构图短语；已有高可信关系标签足够时删去。

## 一、先定叙事中心

构图开始前完成：

```text
这张图在讲：<一句话>
观众站在：<参与者/旁观者/被注视者/窥视者/仰望者>
第一眼：<主焦点>
第二眼：<次焦点>
最后：<叙事证据或回到主焦点的装置>
```

“人物的脸”不总是主焦点。若故事是递交戒指，主焦点可以是两只手；脸成为次焦点。画面中心由故事决定，不由模板决定。

### 构图负责安排揭示，而不只负责平衡

- **第一眼**落在当前变化最清楚的动作、表情或物件上，并由最高价值对比、尺寸、锐度或方向线支持。
- **第二眼**读到环境证据：谁来过、什么刚改变、人物将往哪里去。
- **最后**停在未解释完的暗区、出口、远景、倒影或重复形上，形成余韵。
- 光区与构图路径必须同向；若最亮背景把视线带离故事，压暗它或让它成为明确去向。
- 阴影可以遮住答案，但不能遮住理解动作所需的关节、接触点和关键证据。

## 二、焦点层级

只设一个主焦点，最多两个次焦点：

| 可用优势 | 主焦点 | 次焦点 | 安静区 |
|---|---|---|---|
| 尺寸 | 最大或最接近 | 中等 | 小/合并 |
| 明度差 | 最大局部反差 | 单向优势 | 明度接近 |
| 饱和度 | 唯一高点或鲜对灰 | 较低 | 收敛 |
| 锐度/细节 | 最清楚 | 适量 | 简化 |
| 形状差异 | 唯一异形 | 支持 | 重复/统一 |
| 方向线 | 多线汇聚 | 将视线转回 | 不引向画外 |

主焦点至少拥有两项优势。次焦点最多拥有一项强优势，否则会成为第二个主角。

## 三、相机与叙事

### 景别

| 景别 | 信息重点 | 适合 |
|---|---|---|
| 特写/portrait | 表情、首饰、微动作 | 情绪、身份、杂志封面 |
| 上半身 | 脸、手、肩胸服装 | 对话、配饰、持物 |
| cowboy/3/4 | 手势、腰髋、时装轮廓 | 默认编辑大片 |
| 全身 | 姿势、鞋、地面关系 | 角色设计、舞台、动作 |
| 远景 | 人物与世界的关系 | 孤独、规模、环境事件 |

不要同时列多个景别。物件要求会暗中改变景别，例如写靴子会推动模型露出脚；只保留镜头中真正需要的服装信息。

### 机位与观看关系

- `eye level`：平等、直接、稳定。
- `from below`：权威、支撑、鞋/腿前后夸张；容易放大近端肢体。
- `from above`：脆弱、图形化地面、帽肩手势；压缩身高。
- `from side/profile`：强剪影、距离、沉默。
- `from behind`：未知、进入、离开；需要头部回望或前方目标维持人物参与。
- `dutch angle`：失衡与速度，只在叙事有不稳定时使用。

每张只选一个垂直机位、一个水平观看方向和一个景别。相机选择必须回答“为什么观众从这里看更懂这件事”。

## 四、构图结构

选择一个主结构和最多一个辅助结构：

| 结构 | 视觉含义 | 使用条件 |
|---|---|---|
| 居中/对称 | 权威、图标、仪式、对峙 | 中心确实是主题；可用一个小破坏点避免死板 |
| 三分/偏心 | 自然平衡、人与环境对话 | 需要背景叙事或一侧留字 |
| 对角线 | 速度、冲突、前后深度 | 人体、道路、阴影共享方向 |
| 三角 | 稳定、层级、权力 | 单人全身、双人/群像组织 |
| 框中框 | 窥视、秘密、聚焦 | 门窗、镜面、阴影或前景能自然成框 |
| S/曲线 | 优雅、流动、浏览路径 | 长发、衣摆、道路或河道真实支持 |
| 负空间 | 孤独、奢侈、平静、字排 | 主体轮廓强，留白有明度/色彩秩序 |
| 边缘裁切 | 即时、亲密、编辑感 | 大主体或动作穿出画框；避开关节 |
| 重复节奏 + 破例 | 制度、秩序、异变 | 唯一破例点就是叙事中心 |

结构是叙事选择，不把 `centered composition, rule of thirds, diagonal composition` 全部并列。

## 五、视觉重量 visual weight 与平衡

增加视觉重量的因素：大尺寸、高饱和、强明暗反差、密集细节、孤立元素、清楚人脸、靠近边缘以及强方向线。

平衡不等于左右镜像：

- 一个大暗人物可由一块更小但更亮/饱和的色块平衡。
- 一侧人物可由另一侧负空间和标题平衡。
- 画框边缘的物件权重更敏感，避免无意“粘边”。
- 多人画面按视觉重量分配主从，不让人数自动等于重要性。

## 六、明度分组

先把画面压成亮、中、暗三组：

- 同组内部连接成大形，减少无意义小跳变。
- 面积故意不平均，可从 60/30/10 或 70/30 起步。
- 最大局部明暗冲突放在主焦点。
- 忙乱区收拢明度差，安静区减少边缘与纹理。
- 灰度下焦点失败时先重分明度，不先换色相。

三种常用组织：

```text
暗人物 / 亮背景 / 少量中间层
亮人物 / 暗空间 / 小面积灯源
中调大环境 / 暗轮廓 / 亮脸手焦点
```

## 七、视线路径 eye trace

可用道路、建筑边缘、栏杆、手臂、衣摆、视线、阴影和字排引导：

1. 主要引导线进入主焦点或形成回环。
2. 角色看向画外时留出 active space，并在方向上放置次焦点或叙事出口。
3. 对角线加强速度；曲线减缓浏览；收束线建立目的地。
4. 线条穿过关节、颈部或脸会制造切割，调整位置。
5. 视线路径最好在三次停留内完成；五个以上同强点会变成浏览噪声。

## 八、深度、透视与镜头感

完整推理见 [空间推理](spatial-reasoning.md)。本模块只决定深度怎样服务二维焦点：

- 使用重叠而非边缘刚好相碰。
- 尺度、透视、清晰度、饱和度和冷暖至少两项随距离变化。
- 焦距控制视角；为了保持人物占幅，广角常让相机靠近而加强近大远小，长焦常让相机后退而产生压缩感。轮廓稳定的编辑画面可用长焦感，进入空间的动作画面可用广角感。
- 低机位的地面线与仰视人物必须共享同一消失关系。
- 前景可大而简，中景承担事件，背景小而低对比。

用短标签写占幅和层次，不用互相冲突的镜头 tag：

```text
three-quarter frame, large subject, foreground shoulder, overlapping elements, narrow background band, depth layering
```

## 九、裁切与相切 tangent

### 好裁切

- 从大形中部果断切出画框，强化近距离和编辑感。
- 保住脸、眼神、主手势、叙事道具和服装关键结构。
- 让头发、衣摆或肢体有方向地越出画框。

### 坏裁切/相切

- 正切在膝、肘、踝、指尖、帽檐等关节或细点。
- 手指、发梢、鞋尖恰好碰边。
- 头顶与门框、标题与脸、道具与身体边缘刚好相贴。
- 肢体、剑、手杖和脊柱与画框完全平行而没有叙事理由。

相切 tangent 指两个边缘在视觉上“刚好碰到”而没有清楚重叠或间隔。它会把不同深度压成同一平面，并在脸、关节、字母和画框边缘制造误读。优先通过移动、明确重叠或扩大间隙解决。

## 十、人物、背景与字排

杂志字排作为构图形状：

- 先留一块安静区域作为文字场，不把字塞进剩余角落。
- 大标题可在人后被部分遮挡，建立前后关系；不能遮脸、手和核心动作。
- 标题、人物和色块共享网格、基线或边缘对齐。
- 字体对比最多两类：如高反差 serif 主标题 + condensed sans-serif 信息层。
- 条码、页码和小标签属于三级信息，不抢主焦点。
- 准确文字遵循 [NovelAI V5 提示词写作](prompt-craft.md) 的 `Text:` 规则。

## 十一、多角色构图

先确定关系图，不先把每人平均排开：

| 关系 | 构图策略 |
|---|---|
| 对峙 | 相反方向线、中间张力空间、视线闭环 |
| 保护 | 前后嵌套、主保护者形成大轮廓、被保护者局部可见 |
| 协作 | 不同方向动作汇聚同一物件/目标 |
| 疏离 | 大间隔、错开的深度平面和视线 |
| 群体层级 | 三角或阶梯结构，主角占两项焦点优势 |

角色大小、前后、遮挡和 Custom Position 共同决定层级。不要让所有人同高、同大、同焦、同姿势。

## 十二、在脑中试三张小稿

在写提示词前心智生成 3 个黑白缩略方案：

1. 同一叙事，不同机位。
2. 同一机位，不同主焦点位置。
3. 同一焦点，不同明暗大组。

选择能以最少元素讲清事件的版本，再进入颜色和灯光。专业布局会经过多次快速迭代，不把首个构图当成答案。

## 十三、退远一点再看

1. **邮票测试**：缩小后是否仍读出主角、动作和主色块？
2. **灰度测试**：去色后主焦点是否成立？
3. **眯眼测试**：模糊后是否只剩 3–5 个大形？
4. **剪影测试**：姿势和道具是否可辨？
5. **边缘测试**：四边是否有尴尬裁切、相切或逃逸引导线？
6. **路径测试**：第一眼、第二眼和最后停留点是否清楚？

## 十四、写入 NovelAI V5

tag 钉景别与机位：

```text
cowboy shot, from below, dutch angle, facing viewer, dynamic pose
```

补充焦点、占幅与视线路径标签：

```text
upper-left composition, face focus, raised hand, diagonal composition, flowing coat, leading lines, floor shadow, right-side negative space, typography-safe area
```

一张只选一个景别、一个水平角、一个垂直角和一个主结构。复杂构图先删关系，再考虑加权。

## 十五、专业依据

- [Disney Animation：Layout & Final Layout](https://www.disneyanimation.com/process/layout/)：以角色、场景、道具和相机逐镜头 staging；镜头、角度、构图和 POV 必须让叙事清楚。
- [Disney Animation：Story](https://www.disneyanimation.com/process/story/)：从缩略图到精化，统一考虑叙事、情绪、staging 和 framing。
- [Adobe：Photography Composition Basics](https://www.adobe.com/creativecloud/photography/technique/composition.html)：三分、平衡、负空间、视觉重量、引导线、深度与 POV 是决策工具而非算法。
- [Adobe：Leading Lines](https://www.adobe.com/creativecloud/photography/technique/leading-lines.html)：自然或人造线条应有意引导视线至主体并组织故事。
- [Adobe：Emphasis in Photography](https://www.adobe.com/creativecloud/photography/discover/emphasis-in-photography.html)：用角度、尺度、颜色、形状、框景、负空间和对比建立强调。
- [Lino Drieghe：Value Grouping](https://linodriegheart.artstation.com/blog/zX62/create-impactful-compositions-with-value-grouping)：将明度合并为少量大组，并在焦点制造局部冲突。
- [ArtStation：The Power of Composition](https://www.artstation.com/blogs/nvalchev/7oYNO/the-power-of-composition-how-to-guide-a-players-eye-through-your-environment)：以焦点、引导线、框景、尺寸、饱和度和细节密度组织阅读。
- [Canon：Composition and Active Space](https://files.canon-europe.com/files/soft29710/manual/MV500_En.pdf)：为人物面对或移动的方向留下空间，并避免干扰背景。
- [NovelAI：Character Creation](https://docs.novelai.net/en/image/tutorial-charactercreation/)：官方景别与相机角度标签，以及服装/身体标签对画幅的反向影响。
- [Danbooru：Image Composition](https://danbooru.donmai.us/wiki_pages/tag_group%3Aimage_composition)：视角、透视、构图、格式、焦点、身体裁切与技法标签体系。
- [OpenStax：Vision](https://openstax.org/books/psychology-2e/pages/5-3-vision)：遮挡、相对尺度、地平线和线性透视等二维深度线索。
- [Sony：Focal Length, Angle of View & Perspective](https://www.sony.com/en-sa/electronics/focal-length-angle-of-view-perspective)：视角由焦距决定，而所谓长焦压缩与维持画幅时的相机距离变化相关。
