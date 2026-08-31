# 场景设计：背景、人物互动与环境叙事

本模块提供地点、功能物件、时间、天气、表面状态与事件痕迹的标签储备和组合说明。场景是决定画面的关键层之一，承担与主体共同支撑作品世界观的职责。

## 场景扩写接口

场景模块服从 [项目审美预设](aesthetic-direction.md)。用户没有详细指定背景时必须主动造景，使环境参与故事、氛围、构图和光影；但不把“强背景”误解为每次都要宏大遗迹、暴雨、雾和满屏道具。

先按任务选择一个空间策略：

1. **叙事深空间**：插画和电影场景的默认偏向。建立前景介入、中景主体舞台、远景尺度或去向；三层不必都密集，但至少用遮挡、尺度、透视、清晰度、色温或空气透视中的两三种拉开距离。
2. **压缩编辑场景**：人物仍占大幅，背景以少量功能结构、窄背景带、反射或长焦层叠证明地点；适合时装、生活方式和亲密场景。
3. **平面/图形空间**：海报、封面、立绘或用户明确要求时，以负形、色块、几何、投影和字排承担背景设计；不再同时建立完整真实场景。

无论哪种策略，都从人物身份、动作和情绪出发扩写：一个可互动的环境锚点、一个说明地点功能的结构、一个能证明时间或事件的痕迹、一个有来源的光。空气介质、天气和磨损只有在改变人物、表面或光线时才加入。

## 场景标签池

### 基础空间

```text
indoors, outdoors, location, scenery, no humans,
room, bedroom, living room, kitchen, bathroom, hallway,
staircase, balcony, rooftop, courtyard, garden, greenhouse,
street, alley, city, cityscape, plaza, bridge, station,
train station, subway station, airport, harbor,
school, classroom, library, office, laboratory, hospital,
museum, gallery, theater, stage, backstage, cafe, restaurant,
shop, factory, warehouse, workshop, shrine, temple, church,
forest, field, meadow, mountain, beach, ocean, desert, ruins
```

### 建筑与大型锚点

```text
window, large window, doorway, archway, corridor, pillars,
stairs, escalator, railing, glass wall, brick wall, concrete wall,
ceiling beams, pipes, scaffolding, catwalk, platform,
display case, shop window, stage curtains, dressing mirror,
street lamp, traffic light, neon sign, vending machine
```

### 可交互物件

```text
chair, table, desk, bench, sofa, bed, bookshelf, book,
mirror, picture frame, painting, suitcase, box, umbrella,
telephone, computer, monitor, tools, cables, papers,
flowers, vase, cup, bottle, curtain, door, rope, fence
```

### 时间、天气与空气

```text
day, night, dawn, sunrise, sunset, dusk, twilight,
morning, afternoon, evening, blue hour, golden hour,
sunny, cloudy, overcast, rain, heavy rain, snow, fog,
mist, storm, wind, dust, smoke, steam, light particles
```

### 表面与事件痕迹

```text
wet floor, puddle, reflections, water droplets, muddy ground,
fallen leaves, scattered papers, broken glass, debris,
cracked wall, peeling paint, rust, stains, scratches,
empty chair, open door, open window, overturned chair,
abandoned, overgrown, damaged, cluttered, messy room
```

### 空间层次

```text
foreground, midground, background, depth of field,
shallow depth of field, atmospheric perspective, depthness,
one-point perspective, two-point perspective, vanishing point,
wide shot, very wide shot, establishing shot
```

这些词是场景模块调用空间系统的接口，不在这里单独发明前后关系。完整深空间必须同时通过 [空间推理](spatial-reasoning.md) 的地平线、遮挡图、尺度递减、支撑点与空气透视检查。

### 背景模式

```text
simple background, white background, black background,
solid color background, gradient background, abstract background,
geometric background, color block background, patterned background,
minimalist background, detailed background, blurry background
```

简单背景、平面背景和完整地点通常只能有一个主导。需要版式叠层时可用 `flat design, geometric background`，不同时堆十个真实场景物件。

## 一、场景命题标签块

场景必须同时含功能空间、时间/状态、人物动作与一个可见痕迹。直接组成标签块：

```text
closed art museum, after hours, crossing security rope, crumpled ticket, open display case
city rooftop, after rain, closed umbrella, wet glass railing, water droplets
backstage, before performance, putting on gloves, half-open door, red stage light
```

`luxury cafe`、`futuristic city`、`dream garden` 只有题材，没有事件；至少增加一个动作和一个可见证据。

## 二、空间先有功能

用五问建立可信场所：

1. 谁使用这里？
2. 他们在这里完成什么工作或仪式？
3. 人如何进入、穿过、停留和离开？
4. 哪些结构是固定的，哪些物件可移动？
5. 长期使用留下哪些磨损、修补、堆放或临时改造？

空间功能决定建筑与道具。例如后台需要化妆镜、通道、衣架、临时标记和通往舞台的门；只放“镜子、花、沙发”无法证明是后台。

## 三、环境叙事：“这里发生过什么？”

环境叙事让观众从线索主动推断，而不是把剧情写在墙上。使用三段因果：

```text
正常状态 → 扰动事件 → 当前留下的证据
```

示例：“整齐陈列 → 有人匆忙取走一件物品 → 空展架、歪斜标签、未闭合玻璃门。”只保留 1 个主证据和 1–2 个支持证据。

主证据必须进入光影与构图：它可以被主光直接揭示、被投影切出、由人物视线指向，或先隐藏后通过反射让观众发现。只有“存在于设定里”但在画面中不可读的证据不算叙事。

### 证据质量

| 级别 | 例子 | 处理 |
|---|---|---|
| 直接证据 | 打翻的杯、断开的封条、未寄出的信 | 靠近主事件或被引导线指向 |
| 行为痕迹 | 磨损扶手、反复修补、脚印、水迹 | 建立时间与生活感 |
| 制度痕迹 | 编号、警戒线、排班表、门禁 | 说明空间规则与权力关系 |
| 气氛现象 | 凝结水、尘埃、雾、雨后反光 | 支持时间天气，不独立承担剧情 |

不要让唯一重要线索藏在远处小角落。重要性决定尺寸、对比和位置。

### 氛围不是效果词，而是场景的物理状态

按一条链展开，不从词库随机取天气：

```text
时间/季节/天气
→ 温度、湿度、风向与可见距离
→ 人物呼吸、姿势、头发与服装响应
→ 地面、玻璃、金属、植物和道具的表面响应
→ 主光的散射、反射、阴影与远景衰减
```

一张图至少让氛围在“人物、表面、光、远近”中的两项留下证据。清澈、干冷、闷热、无风的空气也可以有强氛围；雾、雨和粒子不是必需品。背景越远，通常越少细节、局部对比与饱和度；具体衰减服从天气和光照，而不是机械涂蓝。

## 四、场景元素分层

场景元素按职责选择，不按“越多越丰富”：

| 层 | 职责 | 数量建议 |
|---|---|---|
| 空间结构 | 地面、墙、顶、入口、平台、道路，定义可行动空间 | 2–5 个大形 |
| 功能物件 | 说明这里用来做什么 | 1–3 |
| 叙事物件 | 说明刚发生或将发生什么 | 1 主 + 0–2 支持 |
| 人物私人物 | 把角色身份写进环境 | 0–2 |
| 气氛物件 | 时间、天气、空气与材质 | 1–3 |
| 尺度参照 | 门、椅、栏杆、车辆、远人等 | 至少 1 |
| 可见光源 | 窗、灯、招牌、火、屏幕等 | 1 主，最多 1 次 |

一个物件最好同时承担两项职责，例如“贴着维修编号的裂纹玻璃门”兼有结构、制度痕迹与事件证据。

## 五、前景—中景—背景

### 前景

- 裁切物、栏杆、帘幕、门框、植物、玻璃反射可制造镜头在场感。
- 负责框景或引导，不一定拥有最多细节。
- 避免前景高对比物挡住脸、手和叙事道具。

### 中景

- 人物与核心互动所在，拥有最高可读性和局部对比。
- 地面接触、家具高度和道具归属必须清楚。

### 背景

- 提供地点、时代、天气和尺度。
- 形状更简，边缘、对比和饱和度通常更低。
- 远处仍需一个可识别大结构，不能退化成均匀纹理。

至少使用两种深度证据：重叠、尺度递减、透视收束、清晰度递减、饱和度递减、冷暖分层或空气透视。

## 六、人物—场景互动

场景必须提供动作支点。为每名人物填：

| 相遇方式 | 问题 | 示例 |
|---|---|---|
| 足部 | 站/走在什么表面，是否湿滑、倾斜或柔软？ | 鞋跟陷入旧地毯 |
| 手部 | 正触碰、扶、推、拿、遮或绕开什么？ | 指尖压住电梯门 |
| 视线 | 看人、看物、看出口还是看反射？ | 盯着玻璃里的第二身影 |
| 身体 | 靠、躲、跨、穿过、被挤压还是被风推？ | 肩膀擦过狭窄帘幕 |
| 服装 | 与风、雨、座椅、门、栏杆怎样接触？ | 湿下摆贴住台阶 |
| 私人物 | 哪件东西证明角色来过或属于这里？ | 工牌留在打开的柜门上 |

至少选择两种不同的相遇方式。只有“人物站在房间中央”说明人物和场景尚未真正结合。

## 七、空间原型

| 原型 | 叙事效果 | 关键结构 | 典型互动 |
|---|---|---|---|
| 门槛/入口 | 选择、秘密、离开 | 门框、内外温差、门缝光 | 推门、停步、回望 |
| 长廊/街道 | 旅程、追逐、孤独 | 单点透视、重复节奏、远端目标 | 迈步、奔跑、擦肩 |
| 舞台/平台 | 展示、权威、仪式 | 高差、中心轴、观众方向 | 登台、俯视、接受注视 |
| 私密角落 | 亲近、犹豫、疲惫 | 近景遮挡、低顶、包围形 | 倚靠、蜷坐、低声交谈 |
| 开阔场域 | 渺小、自由、疏离 | 低/高地平线、大片负空间 | 远望、独行、被天气包围 |
| 工作空间 | 身份、技能、制度 | 工具、流程动线、磨损 | 操作、整理、修复、交接 |
| 交通空间 | 过渡、偶遇、时间压力 | 站台、车门、指示系统 | 上下、等待、错过 |
| 平面摄影棚 | 图标、编辑、抽象 | 色块、台座、少量道具 | 摆姿、与字排/形体互动 |

选择一个主原型。混合空间时说明层级，例如“后台工作空间通向舞台门槛”，而不是列出两个互不相干地点。

## 八、形状、密度与世界观

- 一个大空间块、2–3 个中型功能块、少量小型叙事细节。
- 重复元素至少三次才形成节奏，但尺寸或间距需要变化。
- 最高细节频率集中于主焦点附近；安静区把小物合并成大形。
- 场景形状语言应与世界规则相符：维修型世界可能有模块、接缝、编号和替换件；仪式型世界可能有轴线、等级高差和重复标志。
- 真实世界不是“每处都旧”。磨损出现在接触、受力、日晒、漏水和维护路径上。
- 图案、文化符号和文字要有使用者与语境，不能只是异域装饰。

## 九、天气、时间与材料

天气要改变场景，不只写在天空：

| 状态 | 空间变化 | 人物/服装变化 |
|---|---|---|
| 雨后 | 水沟、反光、滴水边缘、湿干分界 | 湿下摆、收伞、避开水洼 |
| 强风 | 轻物方向一致、门帘受力、尘线 | 重心抗风、自由层延迟 |
| 清晨 | 低角光、长影、冷环境/局部暖灯 | 刚开始活动、呼气或未整理痕迹 |
| 深夜 | 实用灯主导、远处亮点稀少 | 更依赖轮廓分离与局部动作 |
| 高温 | 热雾、强亮面、开窗/遮阳 | 松开领口、汗、避光姿势 |
| 寒冷 | 雪压、凝霜、封闭开口 | 收缩姿势、厚层、呼吸白雾 |

材料要在角色接触处可见：玻璃有反射/指印，金属有硬边高光，木材有磨损方向，织物吸光，湿地面反射光源。

## 十、三种审美模式中的场景翻译

### 平面编辑

- 将真实空间压缩为 2–4 个大色块、一个结构道具和一个叙事符号。
- 用几何边缘、字排和人物遮挡代替完整透视。
- 仍保留可解释关系，例如“电梯门缝”可变成垂直亮色块。

### 城市大片

- 保留地点材质、使用痕迹和少量可识别城市结构。
- 用长焦压缩、浅景深或前景遮挡组织，而非把背景全部糊掉。
- 生活动作优先于摆拍道具堆叠。

### 电影场景

- 先建立完整行动空间、进出口、事件证据和光源。
- 烟、尘、火花等必须由具体事件产生，并不能遮掉关键物件。
- 让环境结构与人物动作共同形成视线路径。

## 十一、场景灵感交叉表

| 功能 | 状态 | 扰动 | 痕迹 | 人物如何参与 |
|---|---|---|---|---|
| 展示 | 闭馆 | 一件物品消失 | 空支架/歪标签 | 越过警戒线 |
| 运输 | 延误 | 路线被封 | 改签屏/堆行李 | 推门/拖箱 |
| 修复 | 停电 | 系统失效 | 手动工具/应急灯 | 蹲下接线 |
| 表演 | 开场前 | 服装破损 | 线头/别针/半开门 | 扣手套/听舞台声 |
| 休息 | 雨刚停 | 陌生人留下物件 | 湿椅/未喝完饮料 | 收伞/犹豫触碰 |

从每列选一项并压成相邻标签。若场景无法改变人物动作，换掉“人物如何参与”而不是继续加背景名词。

## 十二、写入 NovelAI V5

tag 钉场所与关键物件：

```text
location, closed art museum, display cases, security rope, open glass case, crumpled ticket, polished stone floor
```

用前景、中景、背景、接触点和证据标签写整体关系：

```text
brass railing, lower-left foreground, foreground framing,
midground, crossing security rope, holding open glass case,
repeating ceiling lights, perspective, service doorway, distant background,
empty display stand, crumpled ticket, polished stone floor
```

复杂场景优先保留：空间原型、主要证据、人物接触点、尺度参照和可见光源。删掉不参与故事的小物。

## 十三、最后看一眼场景

- 标签块能否回答“哪里、何时、正在发生什么”？
- 是否有主事件证据，而且观众能看见？
- 人物的手、脚、视线和服装是否至少两处接触环境？
- 入口、地面、尺度和透视是否支持人物位置？
- 前中后景是否至少有两种深度证据？
- 所有光效、天气和磨损是否有因果来源？
- 氛围是否同时改变人物/服装、表面、光或远景中的至少两项？
- 主事件证据是否被光线、人物视线或构图路径真正揭示？
- 缩小后是否只剩 3–5 个清楚大形，而不是均匀噪声？
- 删除任一物件是否不影响地点、事件或尺度？若是，删掉它。

## 十四、专业依据

- [GDC：What Happened Here? Environmental Storytelling](https://www.gdcvault.com/play/1012696/What-Happened-Here-Environmental)：用道具、事件、纹理、灯光和构图让观众推断空间历史。
- [GDC：Environment Design as Visual Storytelling](https://www.gdcvault.com/play/1027254/Environment-Design-as-Visual-Storytelling)：以 affinity/contrast、行为痕迹、联想和隐喻建立环境人格与叙事。
- [GDC：Environmental Narrative—Telling Stories in Spaces](https://www.gdcvault.com/play/1025876/Environmental-Narrative-Telling-Stories-in)：空间通过机制与设计选择无声传递故事并引导行动。
- [Disney Animation：Visual Development](https://www.disneyanimation.com/process/visual-development/)：世界、角色、色彩、设计和构图共同服务主题。
- [The Met：Illumination](https://resources.metmuseum.org/resources/metpublications/pdf/Looking_to_Connect_with_European_Paintings_Visual_Approaches_for_Teaching_in_the_Galleries.pdf)：光与影通过体积、天气、时间和远景衰减共同建立空间与氛围。
- [Getty：Landscapes, Classical to Modern](https://www.getty.edu/education/for_teachers/curricula/landscapes/background2.html)：遮挡、相对尺度和空气透视共同建立纵深；远处通常降低色彩强度和明暗对比。
- [Disney Animation：Modeling](https://www.disneyanimation.com/process/modeling/)：地形、建筑、植被、车辆与道具组合成可信并具有范围感的场景。
- [ArtStation：Environment Design with Roberto Gatto](https://magazine.artstation.com/2021/03/environment-design-with-roberto-gatto/)：专业环境概念设计的功能、布局和视觉开发经验。
- [ArtStation：Foreground, Midground, Background](https://artofsoulburn.artstation.com/blog/N8Nd/new-video-tutorial-foreground-midground-background)：使用三层空间、尺度与光线组织焦点。
- [ArtStation：Prop Design Winners Interview](https://magazine.artstation.com/2018/04/beneath-waves-challenge-prop-design-winners-interview/)：为道具设具体用途，用单一前提深入探索，使物件讲述更大世界。
