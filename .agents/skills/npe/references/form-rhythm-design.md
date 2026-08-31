# 形状与节奏：二维视觉组织的审美骨架

本模块处理点、线、形、边缘、负形、重复、节奏、视觉分组和主次。空间推理负责三维可信；本模块负责画面缩成邮票后是否仍然漂亮、清楚、有节奏。

## 一、形状与节奏标签池

### 形状家族

```text
geometric shapes, abstract shapes, graphic shapes,
circles, squares, triangles, rectangles, polygons,
curved shapes, angular shapes, organic shapes,
bold shapes, simple shapes, irregular shapes,
concentric circles, radial shapes, diagonal shapes,
silhouette, clear silhouette, asymmetrical silhouette
```

### 线与方向

```text
horizontal lines, vertical lines, diagonal lines,
curved lines, sweeping curves, s-curve, zigzag,
parallel lines, converging lines, radial lines,
leading lines, motion lines, speed lines,
emphasis lines, contour lines, grid lines
```

### 重复与图案

```text
repeated shapes, repeating pattern, geometric pattern,
patterned background, grid background, striped background,
checkered background, dotted background, polka dot background,
sunburst background, triangle background,
step and repeat, rhythm, repetition, alternating pattern
```

`rhythm`、`repetition` 等可能属于原子化设计短语；输出时优先保留真正可见的 `repeated shapes`, `striped background`, `step and repeat`。

### 对称、平衡与张力

```text
symmetry, symmetrical composition, rotational symmetry,
asymmetrical composition, balanced composition,
dynamic composition, diagonal composition,
triangular composition, radial composition,
circular composition, visual tension, scale contrast,
negative space, off-center, centered composition
```

### 分组与层级

```text
visual hierarchy, subject focus, object focus,
face focus, eye focus, hand focus, weapon focus,
text focus, large subject, small details,
grouped elements, overlapping elements,
common shape language, isolated accent, spot color
```

### 边缘与表面密度

```text
clean lines, crisp lines, sharp edges, soft edges,
hard-edged shadows, soft focus, silhouette,
flat color, color blocking, large color fields,
detailed subject, simple background, detailed background,
clean negative space, dense details, sparse details
```

## 二、先定主形，不先定细节

每张画面先只保留 3–5 个大形：

```text
dominant shape: 最大、最先读到
subdominant shape: 支撑或对抗主形
accent shape: 最小但最特殊
ground shape: 承托主体的空域/背景
optional connector: 把主次形连成路径
```

主形不是一定居中。它通过面积、对比、孤立、形状差异和视线汇聚取得优势。局部细节必须寄生在大形上，不能破坏主轮廓。

## 三、大—中—小与 70/20/10

形状、细节和颜色都需要不平均分配。可用这个起点：

```text
70% 大形与安静区
20% 次级结构与支持节奏
10% 强调、首饰、文字或高饱和点
```

比例不是固定公式。关键是建立明显差异：三个形状若面积近似、对比近似、细节近似，会被看成三个竞争主角。

标签翻译：

```text
large subject, simple background, bold color block,
small geometric accents, isolated spot color,
clean negative space
```

## 四、Gestalt 分组规则

### 邻近 proximity

靠近的元素会被看作一组。把同一人物的饰品、同一信息层的文字、同一事件的道具放近；不同层级之间扩大间距。

### 相似 similarity

相似的颜色、形状、尺寸或线型会跨越距离形成家族。用统一几何饰品连接服装、背景和版式；用唯一异形建立焦点。

### 连续 continuity

眼睛倾向沿连续轮廓与方向前进。让手臂、武器、衣摆、阴影或标题基线形成一条连续路径，避免在脸和关节处突然切断。

### 闭合 closure

不完整轮廓也可被脑补。大胆裁切或让标题被人物遮挡时，保留足够独特的剩余形状；过度遮挡会从“闭合”变成不可读。

### 共同区域 common region

边框、色块、阴影面或卡片把内部元素归为一组。共同区域的力量可能压过邻近和相似，因此不要无意用背景色块把不相关元素绑在一起。

### 图—地 figure/ground

主角轮廓与背景必须可分。可用明度、色温、边缘、纹理密度或局部轮廓光；不要全部依赖描边。

## 五、相似与反差预算

在这些轴上选择 1–2 个主要反差，其余保持亲和：

```text
straight / curved
geometric / organic
hard / soft
large / small
dark / light
muted / saturated
dense / sparse
still / moving
flat / deep
precise / distressed
```

样本审美常用：

```text
angular geometric background + flowing hair
large flat color field + intricate metal accessories
stable torso + trailing fabric
large serif title + small technical information
```

若每条轴都强烈对立，画面会散。主反差之外，用重复颜色、共同曲率或统一边缘把元素重新归组。

## 六、线的情绪与职责

| 线型 | 视觉速度 | 常见职责 | 标签 |
|---|---|---|---|
| 水平 | 慢、稳定 | 地平线、安静、停顿 | `horizontal lines, wide composition` |
| 垂直 | 稳、庄严 | 权威、建筑、标题柱 | `vertical lines, tall composition` |
| 对角 | 快、紧张 | 动作、冲突、深度 | `diagonal lines, dynamic composition` |
| S 曲线 | 流动、优雅 | 长发、衣摆、道路 | `s-curve, sweeping curves` |
| C 曲线 | 包围、引导 | 拥抱、保护、框景 | `curved framing, circular composition` |
| 放射 | 爆发、汇聚 | 焦点、冲击、图标 | `radial composition, sunburst background` |
| 锯齿 | 不稳、刺激 | 故障、危险、能量 | `zigzag, lightning, angular shapes` |

一张图通常只有一条主方向和一条反向回收线。所有元素同向会僵硬，所有元素各向会混乱。

## 七、节奏

节奏来自“重复 + 间隔 + 变化”：

- 至少重复三次才形成节奏。
- 尺度、间距或方向至少有一项变化，避免壁纸化。
- 用一个破例元素结束或打断重复；破例点自然成为焦点。
- 人物轮廓、窗格、标题行、链条、褶皱和地砖可以共享节拍。
- 高频小细节集中在焦点周围，向外逐渐降低。

标签块：

```text
repeated vertical panels, decreasing size, perspective,
one broken panel, isolated accent, leading lines
```

## 八、负形

负形不是剩下的空白，而是与主体同样被设计的形状：

- 手臂与躯干之间留出可读三角。
- 双腿、长发、武器和衣摆之间避免封死。
- 人物看向或移动方向留 active space。
- 海报文字区在构图早期预留，不在最后找缝。
- 大空域需要明度、色相、纹理或边框秩序，空不等于无设计。

标签：

```text
negative space, clean negative space, active space,
clear silhouette, separated limbs, typography-safe area,
wide margins, off-center subject
```

## 九、边缘层级

边缘也有主次：

```text
hardest edge / highest contrast: 主焦点
clear structural edges: 主体轮廓和关键服装
soft or lost edges: 远景、空气、次级布料
texture edges: 只在局部材料焦点
```

平涂海报以清楚大边缘为主；柔和肖像允许脸颊、头发和背景局部失边；电影场景用空气和光把远景边缘软化。不要全图同样锐利或同样模糊。

## 十、二维构图求解顺序

1. 选择画幅方向与成品形态。
2. 用 3–5 个黑白大形确定主、次、强调和空域。
3. 选择一个主结构：中心、三分、对角、三角、放射、曲线或框中框。
4. 选择一条主视线路径和一个回收点。
5. 用邻近、相似、共同区域组织元素家族。
6. 选择 1–2 个主反差轴，其余轴保持亲和。
7. 分配大中小、细节密度和边缘层级。
8. 最后才加入局部图案、首饰、颗粒和小字。

## 十一、标签原型

### 图形封面

```text
large subject, clear silhouette, asymmetrical composition,
diagonal shapes, large color fields, negative space,
oversized title, small text blocks, visual hierarchy,
limited palette, isolated spot color
```

### 安静肖像

```text
portrait, off-center subject, curved silhouette,
wide margins, simple background, soft edges,
face focus, muted colors, one small accent
```

### 动态场景

```text
diagonal composition, leading lines, foreground framing,
large-medium-small shapes, repeated structures,
pattern interruption, subject focus, depth layering
```

### 对称仪式

```text
centered composition, symmetry, vertical lines,
repeated pillars, radial shapes, isolated central figure,
high contrast, restrained details
```

## 十二、失败诊断

| 症状 | 修正 |
|---|---|
| 缩小后变成噪点 | 合并明度和小形，只留 3–5 个大组 |
| 所有元素都抢眼 | 只保留一个最大、最亮或最特殊的主焦点 |
| 人物与背景粘连 | 改局部明度、边缘或负形，不先加粗描边 |
| 图形装饰像随机贴纸 | 用相似色/形和共同对齐建立家族 |
| 画面僵硬 | 引入一条对角或曲线，并保留反向回收 |
| 画面失控 | 减少方向数、反差轴和重复种类 |
| 留白像没画完 | 给空域明确形状、颜色和文字职责 |
| 重复像壁纸 | 改变尺寸/间距，并设置唯一破例点 |

## 十三、资料依据

- [MIT OpenCourseWare：Gestalt Principles of Grouping](https://ocw.mit.edu/courses/6-831-user-interface-design-and-implementation-spring-2011/resources/lecture-18-graphic-design/)：邻近、相似、连续、闭合、面积与对称等视觉分组规律。
- [MIT OpenCourseWare：Form Perception](https://ocw.mit.edu/courses/9-04-sensory-systems-fall-2013/resources/lec-8-form-perception/)：形体知觉、Gestalt 组织和主观轮廓。
- [NN/g：Common Region](https://www.nngroup.com/articles/common-region/)：共同边界会把内部元素组织成一组，并可能压过其他分组线索。
- [NN/g：Similarity](https://www.nngroup.com/articles/gestalt-similarity/)：颜色、形状、尺寸等相似属性建立跨距离的视觉关系。
- [Cooper Hewitt：How Posters Work](https://www.cooperhewitt.org/publications/how-posters-work/)：聚焦、简化、对角线、重叠、图字双关等主动视觉动作。
- [Pixar RenderMan：Stylization at Pixar](https://renderman.pixar.com/stories/stylization-at-pixar)：从抽象形状、线条、轮廓、材质和布景建立叙事化风格。
