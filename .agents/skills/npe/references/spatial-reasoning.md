# 空间推理：相机、拓扑、透视、遮挡与深度

本模块负责让画面在三维上成立。构图模块安排二维画面中的视觉重量；空间模块回答相机在哪里、人物站在哪里、谁挡住谁、地面与建筑怎样收束、身体和物件如何接触。空间选择服从 [项目审美预设](aesthetic-direction.md) 与场景模块：叙事插画默认积极建立大纵深，平面或压缩任务则用较少深度线索保持秩序。最终仍输出标签，不输出空间分析报告。

## 一、空间标签池

### 全局空间与深度平面

高可信标签：

```text
location, indoors, outdoors, scenery,
foreground, midground, background, close to viewer, distant,
atmospheric perspective, perspective, vanishing point,
depth of field, shallow depth of field, deep focus,
blurry foreground, blurry background, bokeh
```

原子补充：

```text
depth layering, overlapping elements, overlapping silhouettes,
foreground framing, narrow background band, distant figure,
foreground object, midground subject, distant background
```

### 线性与曲线透视

```text
one-point perspective, two-point perspective, three-point perspective,
vanishing point, strong perspective, foreshortening,
fisheye, panorama, isometric, orthographic view,
wide-angle lens, telephoto lens, perspective distortion,
converging lines, receding lines, horizon
```

`one-point perspective` 等少数短语可能不是 NovelAI 自动补全的高熟悉标签，使用前优先检查建议强度；无法确认时保留 `perspective, vanishing point` 并用场景线条补足。

### 观看位置与通道

```text
pov, from outside, through door, through window,
doorway, archway, corridor, hallway, tunnel, aisle,
staircase, stairs, platform, balcony, railing,
frame within a frame, foreground framing, peephole,
window, glass door, open door, opening door
```

原子补充：

```text
camera inside room, camera outside doorway, low camera position,
high camera position, floor-level camera, shoulder-level camera,
looking through glass, viewed through doorway
```

### 前后、内外与邻接

高可信或常见短标签：

```text
in front of, behind, beside, between, above, below,
under, on, inside, outside, through, against wall,
leaning against wall, sitting on chair, standing on platform,
partially obscured, reflected in mirror, window reflection,
back-to-back, side-by-side, face-to-face
```

只保留对叙事或可读性重要的关系。精确到“谁在谁的左后方”且标签无法稳定表达时，再用 Custom Position 或一句最短关系说明。

### 尺度与距离

```text
large subject, small figure, filling the frame,
close to viewer, distant, wide shot, very wide shot,
establishing shot, miniature, giant, towering,
forced perspective, scale contrast, depth layering
```

尺度必须有参照。巨大角色配门窗、车辆、远人或建筑；微型物件配手指、桌面、硬币或常见家具。

### 遮挡、反射与透明介质

```text
partially obscured, silhouette, reflection, mirror,
reflected in mirror, window reflection, glass, glass wall,
transparent object, translucent, refraction, caustics,
foreground blur, blurry foreground, double exposure,
text behind character, overlapping elements
```

反射、玻璃和文字遮挡容易产生所有权混乱。一个镜面只保留一个主要反射主体；复杂多人反射优先简化或分角色处理。

### 地面、墙面与支撑

```text
floor, ground, wall, ceiling, stairs, platform,
road, path, sidewalk, bridge, rooftop, railing,
standing, sitting, kneeling, leaning, arm support,
uneven footing, standing on one leg, balancing,
wet floor, puddle, floor shadow, cast shadow
```

原子补充：

```text
feet planted on ground, hand resting on railing,
weight supported by wall, seated weight on bench,
one foot on higher step, grounded stance
```

## 二、先建立观察坐标

空间设计的第一步不是堆地点名，而是确定观察坐标：

```text
画幅：竖 / 横 / 方
相机位置：左/中/右，低/平/高，近/中/远
相机朝向：正面 / 侧面 / 背面 / 斜向
镜头感觉：广角进入 / 标准观察 / 长焦压缩 / 鱼眼变形
主焦平面：前景 / 中景 / 背景
```

这些决定完成后才选择景别、角度、透视和景深标签。`from below` 只说明观看方向，不自动解决地平线、地面线和人物支撑。

## 三、地平线与消失点

- 地平线代表相机眼高；相机越低，地平线在主体上的穿越位置越低。
- 一点透视适合正对长廊、道路、房间或舞台轴线，收束点会强烈吸引视线。
- 两点透视适合看建筑或盒状物的角部，避免两个消失方向同样抢眼。
- 三点透视用于强仰视/俯视与高层建筑；人物肢体同时复杂时应减少场景线条。
- 消失点不必等于主焦点。它可以引向主角，也可以落在安静区，让主体以遮挡或色差取得优势。
- 低机位人物、地面、台阶和建筑必须共享同一眼高逻辑；不要让人物仰视而背景仍像平视。

标签块：

```text
from below, low angle, low horizon, one-point perspective,
converging floor lines, vanishing point, towering architecture
```

其中 `low horizon` 与 `converging floor lines` 属原子短语；若模型不响应，保留已知标签并强化可见地面/建筑结构。

## 四、遮挡图 occlusion graph：先后关系不能成环

内部写一个简单的前后图：

```text
foreground frame > character hand > torso > title > background wall
```

`A > B` 表示 A 在 B 前方。检查：

1. 关系不能成环；A 挡 B、B 又挡 A 会制造空间混乱。
2. 主焦点只允许被可控地遮挡，不遮眼神、主手势和叙事接触点。
3. 两物边缘不要刚好相切；明确重叠或留出明显间隙。
4. 前景遮挡大而简，背景遮挡小而低对比。
5. 文字可在人后形成深度，但不能让字母切断脸、手、武器握点或身体关键负形。

`occlusion` 是内部空间关系，不必把这个术语直接塞进 Prompt；输出应写具体可见结果，如 `foreground framing`, `partially obscured`, `overlapping elements`。

可用标签：

```text
foreground framing, partially obscured, overlapping elements,
text behind character, unobstructed face, unobstructed hands
```

## 五、深度线索束

二维图需要多条一致线索产生空间。完整场景至少选择三种，平面海报最多轻用一到两种：

| 深度线索 | 近处 | 远处 | 可用标签/短语 |
|---|---|---|---|
| 遮挡 | 挡住后方 | 被挡 | `foreground, partially obscured` |
| 相对尺度 | 大 | 小 | `large foreground object, distant figure` |
| 线性透视 | 线距宽 | 向消失点收束 | `perspective, vanishing point` |
| 地平线关系 | 远物靠近地平线 | 接近眼高 | `horizon, distant` |
| 清晰度 | 清楚 | 简化/模糊 | `depth of field, blurry background` |
| 对比 | 高 | 低 | `atmospheric perspective, low-contrast background` |
| 饱和度 | 相对鲜 | 相对灰 | `muted distant background` |
| 色温 | 可暖可中性 | 常偏冷/空气色 | `cool distant background` |
| 纹理梯度 | 大而疏 | 小而密 | `repeating floor tiles, perspective` |

不要让一条线索反着工作，例如远景比主角更锐、更饱和、更高对比且更复杂，除非远景就是主焦点。

## 六、镜头与距离的真实关系

- 焦距直接控制视角和放大率；透视关系主要由相机位置决定。
- 为保持同样人物大小，广角通常要求相机靠近，于是近大远小更强；长焦通常要求相机后退，于是前后尺寸更接近，看起来被压缩。
- `wide-angle lens` 适合进入感、近端夸张、强地面线和环境参与；人物姿势与建筑骨架要简化。
- `telephoto lens` 适合轮廓稳定、背景压缩、层层人物或时装编辑；需要重叠和明度差避免空间变平。
- `fisheye` 是强变形主张，不和精确建筑比例、安静肖像或多条复杂肢体同时高强度使用。
- 景深与焦距、光圈感觉、相机距离和主体—背景距离共同相关。用 `shallow depth of field` 时仍保留一个可读背景大形，不让地点完全消失。

标签原型：

```text
wide-angle lens, close to viewer, strong perspective,
foreshortening, large foreground hand, receding corridor

telephoto lens, cowboy shot, compressed perspective,
overlapping silhouettes, layered background, shallow depth of field
```

`compressed perspective` 属原子短语；优先由 `telephoto lens`、人物层叠和远距离背景共同表达。

## 七、人物落地：支撑图 support graph 与接触图 contact graph

每个主要人物至少有一个支撑点和一个环境接触点：

```text
support: feet → floor / hips → chair / hand → railing
contact: hand → door / shoulder → wall / coat → wind / gaze → object
```

检查：

- 脚底是否与地面平面、阴影和透视一致？
- 坐姿的骨盆是否真正落在座面，而不是悬浮？
- 倚靠是否让肩、髋或手把重量传给墙/栏杆？
- 手持物是否改变手腕、肘、肩和重心？
- 长裙、披风和包带是否受到地面、座椅、风和重力影响？

Prompt 只写可见结果：

```text
sitting on bench, one hand on bench, crossed legs,
grounded feet, cast shadow, handbag resting against hip
```

## 八、空间原型与相机策略

| 原型 | 空间骨架 | 优先相机 | 深度标签 |
|---|---|---|---|
| 长廊/道路 | 单一收束、重复间距 | 正向或轻偏轴 | `one-point perspective, vanishing point` |
| 门槛/窗框 | 前后两个空间、边界 | `from outside`, 框中框 | `foreground framing, through door` |
| 舞台/平台 | 高差、中心轴、观众方向 | 低机位或正面 | `from below, centered composition` |
| 狭小角落 | 包围面、近景遮挡 | 近距、广角克制 | `tight framing, foreground blur` |
| 开阔场域 | 地平线、大空域、尺度参照 | 远景或低/高地平线 | `wide shot, distant figure, horizon` |
| 楼梯/高差 | 斜向上升、多层平台 | 侧斜或俯仰 | `diagonal composition, depth layering` |
| 镜面/橱窗 | 真实层 + 反射层 | 轻偏轴避免正面对称 | `reflection, window reflection` |
| 平面摄影棚 | 极浅空间、台座、色块 | 长焦/正面 | `flat design, solid background, floor shadow` |

## 九、平面空间与深空间开关

### 平面主导

```text
flat design, flat color, solid color background,
geometric background, graphic composition, negative space,
minimal shadow, overlapping shapes
```

空间主要靠遮挡、尺度与色块建立，不加入强景深、复杂消失线和空气透视。

### 深空间主导

```text
location, foreground, midground, background,
perspective, vanishing point, atmospheric perspective,
depth of field, detailed environment
```

版式只作为轻量信息层，不再堆多种几何背景。

### 混合空间

混合只能有一个主导：

```text
editorial scene, shallow architectural background,
large subject, geometric shadow shapes, restrained typography
```

用真实建筑影子充当色块，或用一个透视道具提供空间，不让“完整城市 + 抽象背景 + 大字排”三者同权。

## 十、多人空间

先确定每人的二维位置与深度平面：

```text
A: left foreground, large, facing right
B: center midground, medium, looking at A
C: right background, small, turned away
```

再决定关系：`face-to-face`, `back-to-back`, `side-by-side`, `holding hands`, `eye contact`。Base Prompt 写整体空间；角色栏只写各自身份、服装、个人动作和持物。人数、位置、遮挡与大小必须互相支持。

若两人都写 `close to viewer, full body, centered`，空间不会自动分配。使用 Custom Position，并删除互相竞争的全局位置词。

## 十一、空间失败诊断

| 症状 | 先改什么 |
|---|---|
| 人物漂浮 | 增加支撑面、足部接触和投影；删冲突地面角度 |
| 前后不分 | 增加明确重叠 + 相对尺度 + 对比衰减三者 |
| 仰视人物、平视背景 | 重建低地平线和地面/建筑收束 |
| 广角肢体崩坏 | 减少交叉肢体与复杂持物，降低近端夸张 |
| 长焦画面太平 | 加前景遮挡、层叠轮廓、明度分组或局部焦点 |
| 镜面多出人物 | 只留一个反射主体，缩短反射标签，必要时移除镜面 |
| 场景像贴纸 | 增加人物—地面、手—道具、衣物—环境的接触链 |
| 物件尺度失真 | 添加常见尺度参照，并使透视和人物接触一致 |
| 标题切脸/切手 | 将标题后置、扩大空域或移动主体，不靠更多质量词 |
| 空间太拥挤 | 删除一个深度平面或合并物件成大形 |

## 十二、输出前空间检查

- 是否能画出相机、地平线和主焦平面？
- 前后图是否无环且遮挡主次明确？
- 人物是否有可信支撑与环境接触？
- 至少两到三种深度线索是否同向工作？
- 景别是否看得见被强调的手、鞋、道具和事件证据？
- 平面/深空间是否有唯一主导？
- 光源、投影、反射和透明介质是否共享同一空间逻辑？

## 十三、专业依据

- [NovelAI：Image Generation Basics](https://docs.novelai.net/en/image/basics/)：`perspective`、`vanishing point`、`pov`、`fisheye`、景别和机位标签。
- [NovelAI：Character Creation](https://docs.novelai.net/en/image/tutorial-charactercreation/)：景别、画幅内容和相机角度的相互影响。
- [Danbooru：Image Composition](https://danbooru.donmai.us/wiki_pages/tag_group%3Aimage_composition)：视角、透视、景别、焦点与构图技法标签。
- [OpenStax：Vision](https://openstax.org/books/psychology-2e/pages/5-3-vision)：线性透视、遮挡、相对尺度与靠近地平线等单眼深度线索。
- [National Gallery：Perspective](https://www.nationalgallery.org.uk/paintings/glossary/perspective)：二维表面上的三维幻觉、前后尺度与线性透视。
- [National Gallery：Vanishing Point](https://www.nationalgallery.org.uk/paintings/glossary/vanishing-point)：平行退线在虚拟空间中汇聚的最远点。
- [Sony：Focal Length, Angle of View & Perspective](https://www.sony.com/en-sa/electronics/focal-length-angle-of-view-perspective)：焦距、视角、相机距离和所谓长焦压缩的真实关系。
- [Sony：Depth of Field](https://www.sony.com/electronics/support/compact-cameras-dsc-w-series/dsc-w530/articles/00031291)：相机距离、光圈、焦距与景深共同作用。
- [Disney Animation：Layout](https://www.disneyanimation.com/process/layout/)：用角色、场景、道具和相机进行 staging、blocking 与逐镜头叙事。
