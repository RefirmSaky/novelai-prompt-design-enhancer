# 光影设计：有来源的打光、空间与材质表达

本模块提供光源、方向、软硬、明暗、颜色、阴影、轮廓与氛围标签。最终 Prompt 选择一个主光块和最多一个辅助块，不把灯光解释成长句。光影负责“什么在照亮什么”；光束、光晕、粒子、能量与镜头后期的可见形态交给 [特殊效果](effects-design.md)，两者共享同一来源与空间方向。

## 项目最高优先级：光影是观看剧本

灯光不是画面完成后的“高级感滤镜”。在本项目中，故事决定这一秒什么最重要，氛围决定光传播在怎样的空气里，灯光再控制观众**先看见什么、稍后发现什么、仍然看不清什么**。

```text
Story beat：这一秒发生了什么变化？
Motivation：哪个场景光源自然地存在？
Reveal：主光要让哪张脸、哪只手、哪个证据或哪条去向先被看见？
Withhold：哪部分留在暗处，保存悬念、距离或安静？
Atmosphere：空气如何散射，表面如何反射，远景如何衰减？
Afterimage：观众离开主焦点后，最后读到什么环境余韵？
```

“强光影”是**明确、受控、富有叙事职责**，不是硬光、高反差、轮廓光和体积光的同义词。柔软阴天、安静窗光或大面积暗部，只要光源、明暗面积、焦点与情绪关系准确，同样属于强光影。反过来，没有来源和职责的光束再多也只是噪声。

灯光不应只把脸照漂亮。当故事依赖门、手、遗留物、出口或背景结构时，主光或背景光必须把相关证据纳入同一个焦点系统；其余亮点退后。

## 光影标签池

### 总体光型

```text
natural lighting, studio lighting, cinematic lighting,
dramatic lighting, soft lighting, hard lighting,
flat lighting, low-key lighting, high-key lighting,
moody lighting, atmospheric lighting, ambient lighting
```

### 方向

```text
front lighting, side lighting, backlighting, rim lighting,
top lighting, underlighting, overhead lighting,
window lighting, edge lighting, hair light,
light from above, light from below, light from side
```

### 光源

```text
sunlight, daylight, moonlight, starlight, sunset lighting,
golden hour, blue hour, window light, candlelight, firelight,
street light, neon lighting, stage lighting, spotlight,
screen light, fluorescent lighting, light rays
```

### 软硬与阴影

```text
diffused light, soft shadows, soft shading,
hard light, hard shadows, sharp shadows,
cast shadow, long shadows, dramatic shadows,
dappled light, patterned shadows, window shadows,
chiaroscuro, silhouette
```

### 轮廓与空气

```text
rim lighting, backlighting, glowing outline,
volumetric lighting, volumetric light, god rays,
light beams, fog, mist, haze, dust particles,
light particles, atmospheric perspective
```

### 反光与材质

```text
specular highlights, reflections, reflective metal,
glossy clothes, wet surface, wet floor, subsurface scattering,
translucent fabric, glowing, bloom, lens flare
```

### 颜色

```text
warm lighting, cool lighting, colored lighting,
red lighting, blue lighting, purple lighting,
warm highlights, cool shadows, neon lighting
```

### 光影块写法

```text
主光气质 + 方向/来源 + 阴影 + 可选轮廓/空气

hard lighting, side lighting, sharp shadows, rim lighting
soft window light, diffused light, soft shadows
backlighting, silhouette, volumetric lighting, fog
```

不要把 `soft lighting, hard lighting, flat lighting, dramatic lighting` 全部堆在一起。材质标签比“beautiful lighting”更能说明光照结果。

## 一、灯光命题标签块

先选主光源、方向、高度、主焦点、阴影与唯一辅助光，并明确“揭示/遮蔽”，再压成一组标签：

```text
warm doorway light, hard backlighting, light from left, face lighting, hand focus, long doorframe shadow, cool ambient fill, dark interior
```

若无法说出光源在场景中的位置，先回到场景设计补来源。

## 二、六个光参数

| 参数 | 决定 | 对应标签内容 |
|---|---|---|
| 来源 | 光为什么存在 | 窗、天光、灯箱、台灯、招牌、火、屏幕 |
| 方向/高度 | 面部与体积朝向 | camera left/right、front/side/back、high/low |
| 软硬 | 阴影边缘与质感 | large soft source、hard focused light、diffused window light |
| 强度/比例 | 戏剧程度与暗部信息 | high-key、low-key、deep fill、minimal fill |
| 色温/颜色 | 时间、情绪、色彩统一 | warm key、cool ambient fill、neutral daylight |
| 作用范围 | 焦点与空间层级 | 只照脸手、扫过背景、形成轮廓、保留暗区 |

一次写清这些参数比叠 `beautiful lighting, cinematic lighting, dramatic lighting` 更可靠。

## 三、光的职责

### Key 主光

- 建立主要明暗和形体方向。
- 大软光产生宽过渡、适合优雅和亲密；小硬光产生清楚投影、适合张力、图形和材质边缘。
- 戏剧画面控制主光溢出，只照主事件；自然画面可让它同时触及环境。

### Fill 填充

- 填补主光形成的阴影，决定暗部密度和整体戏剧度。
- 通常更大、更软、更弱，不产生第二套相反硬阴影。
- 填充可理解为环境光；越少越戏剧，越多越轻盈平整。

### Rim/Hair 轮廓光

- 只负责从背景分离关键边缘和解释背后光源。
- 不应沿全身形成等宽发光描边，也不与主光争夺脸部层级。
- 深发深背景、黑衣暗场时局部使用最有效。

### Background 背景光

- 建立空间深度、纹理、色块或人物背后的局部分离。
- 方向应支持场景可见光源和主光逻辑。
- 背景最亮处若不是故事目标，必须低于人物焦点。

### Practical 实用灯

画面中看得见的灯、招牌、烛火、屏幕或门缝。它既是道具也是光源：周围表面必须收到一致颜色、方向和衰减，否则只是悬浮特效。

## 四、硬光与软光

| 光质 | 可见结果 | 适合 | 风险 |
|---|---|---|---|
| 大软光 | 阴影边缘宽、皮肤平滑、形体连续 | 美妆、日常、安静、高调 | 画面平；需背景明度/色温分层 |
| 小硬光 | 投影锐利、纹理与折面清楚 | 海报、悬疑、午后太阳、舞台 | 脸部阴影过碎；需精确角度 |
| 方向性柔光 | 有形体但过渡柔和 | 时装、电影人物、窗边 | 容易写成泛光；需说明方向 |
| 混合光 | 实用灯与环境色并存 | 夜景、城市、室内叙事 | 色温过多；只留一个主导温度 |

光源相对主体越大越软；越小越硬。`soft lighting` 不等于无阴影，`hard lighting` 不等于所有区域都黑白极端。

## 五、脸部塑形

根据人物意图选择，而非把所有术语都写上：

| 结构 | 画面效果 | 用途 |
|---|---|---|
| 正面/蝶形倾向 | 对称、妆容清楚、图标化 | 美妆与封面；注意避免平板 |
| 45°/loop 倾向 | 自然立体、鼻影较短 | 通用时装与人物叙事 |
| Rembrandt 倾向 | 暗侧脸颊保留小亮区、戏剧 | 成熟、内省、古典 |
| split 侧分 | 一半明一半暗、冲突强 | 对峙、双重身份、危险 |
| broad lighting | 面向镜头的一侧更亮 | 脸更开放、直接 |
| short lighting | 远离镜头一侧为主受光 | 脸更窄、更雕塑、更戏剧 |
| 逆光/剪影 | 轮廓强，面部信息少 | 神秘、离开、规模；需要叙事允许 |

NovelAI 不一定稳定识别所有摄影术语。重要时写可见结果：“camera-facing cheek remains in shadow while a narrow soft key shapes the far cheek”。

## 六、明暗比例与视觉层级

不必给精确灯光比，但要决定阴影开放程度：

- **High-key**：填充接近主光，阴影浅，背景明亮；适合清新编辑。
- **Balanced**：主光清楚，填充保留五官和服装结构；最通用。
- **Low-key**：填充很少，大暗面，小亮区；适合戏剧和悬疑。
- **Silhouette**：背景明显亮于人物；只在姿势剪影能讲故事时使用。

主焦点拥有全画面最有意义的明暗边界。最亮点、最高饱和点和最高细节密度尽量属于同一焦点系统。

## 七、时间与自然光

| 时段/天气 | 主光 | 环境填充 | 阴影/色彩特征 |
|---|---|---|---|
| 清晨 | 低角、较柔或薄雾散射 | 冷天光 | 长影、低对比远景、局部暖边 |
| 正午 | 高位硬太阳 | 强天空填充 | 短硬影、眼窝风险、地面高亮 |
| 阴天 | 巨大天空软光 | 几乎全向 | 阴影浅、颜色真实、需局部对比 |
| 黄金时段 | 低角暖硬/半硬 | 冷天空 | 暖受光、冷阴影、长影 |
| 蓝调时刻 | 冷天光 | 暖实用灯 | 冷大面 + 暖小点，适合城市 |
| 夜景 | 招牌/灯具/窗为主 | 低强度环境 | 保留暗区，光源数量受控 |
| 雨后 | 光源被湿面反射 | 天空/城市混合 | 反射是光源延伸，不是随机彩条 |

自然光必须改变人物姿势、场景材料或服装状态中的至少一项，才能成为叙事而非时间标签。

## 八、服装与材料的打光

| 材料 | 打光策略 |
|---|---|
| 哑光布/羊毛 | 侧向大软光显示体积；避免全黑吃掉结构 |
| 丝缎 | 控制窄亮带沿褶皱走向；不能全片均匀发亮 |
| 漆皮 | 小而清楚的光源反射；高光边缘锐利 |
| 普通皮革 | 较宽柔高光 + 关节折痕 |
| 金属 | 反射环境明暗与颜色；靠边缘高光识别 |
| 珍珠 | 小软高光、柔和明暗过渡、邻近色反射 |
| 薄纱 | 逆/侧光强化边缘与叠层，透出背后颜色 |
| 湿布/湿地 | 高光增多、颜色变深、反射方向跟光源一致 |

先让材料有不同反射宽度，再加纹理细节。所有材质都使用同一种高光会让服装像塑料。

## 九、光与颜色协同

详细配色见 [色彩设计](color-design.md)。光影模块遵循：

1. 固有色先存在，光源再让受光面统一偏色。
2. 暖主光下阴影不必纯蓝；冷填充只需足以分离。
3. 彩色光越强，越不能同时要求固有色完全准确、饱和且中性。
4. 轮廓光借用背后光源颜色，不发明第三套色温。
5. 黑色服装通过反射与轮廓显示结构，不把固有色提成灰白。

```text
deep emerald clothes, warm amber key light, gold edge highlights, cool blue ambient fill, shadow detail, color contrast
```

## 十、投影、gobo 与空气

- 窗框、百叶、树叶、栏杆或字形投影必须来自遮挡物。
- 投影可以框住焦点、切分空间或表现时间；不要随机切过眼睛和主手势。
- 雾、烟、尘只有在逆光/侧逆光中可见，并应服从空间深度。
- 体积光不是默认“高级”；若不解释光源和空气介质，就删掉。
- 反光板、墙面和地面可作为自然填充来源，使灯光更可信。

## 十一、三类审美模式的灯光方案

### 平面编辑

```text
large controlled studio key, clean cast shadow, minimal soft fill, crisp silhouette, one graphic background light shape
```

重点是大形、投影和服装材质层级。可用硬光制造色块，但避免多方向影子。

### 城市大片

```text
motivated window light or open shade, soft directional key, natural ambient fill, restrained practical lights, subtle background separation
```

保留真实环境亮度差和生活痕迹，不把背景变成无来源霓虹。

### 电影场景

```text
motivated hard side/back key, low fill, controlled rim light, visible practical source, shaped background light, atmospheric depth
```

主光、背景光和空气共同引导事件；烟尘不遮住场景证据。

## 十二、让光慢慢出现

1. 写场景时段、可见光源和人物位置。
2. 选择一个主光，确定方向、高度、软硬与颜色。
3. 决定填充强弱与来源；默认软且弱。
4. 只在需要分离时加局部轮廓/发光。
5. 选择一个背景受光区域或投影形状。
6. 检查脸、眼神、手和服装结构是否可读。
7. 检查每种材质的高光宽度与透明性。
8. 与整体色盘统一温度和明度键。
9. 删掉没有来源或不承担职责的光效。
10. 翻译为 tag 锚点 + 一句完整光影关系。

## 十三、内部灯光图

```text
Key：<来源 / 方向 / 高度 / 软硬 / 色温 / 作用对象>
Fill：<来源 / 强弱 / 色温 / 暗部保留>
Rim/Hair：<是否需要 / 来自何处 / 只照哪些边>
Background：<哪一块被照亮 / 与主光关系>
Practical：<画面内可见灯源>
Shadow：<投影方向 / 边缘 / 是否参与构图>
Material priorities：<皮肤 / 主服装 / 金属或透明层>
```

## 十四、把光写入 NovelAI V5

短词组建立光型：

```text
low-key lighting, hard side lighting from camera left, warm key light, cool ambient fill, subtle rim lighting, long cast shadow
```

用相邻标签建立光源、方向、受光物与阴影的因果：

```text
half-open door, warm doorway light, hard light, light from left,
side-lit face, illuminated hand, key, long diagonal shadow, doorframe shadow,
cool ambient fill, dark wool, visible fabric texture, narrow rim light, rim-lit hair
```

不要写三个同义“电影光”词。若模型忽略方向，保留一个方向 tag，并删除竞争光源。

## 十五、最后看一眼光影

- 能否指出主光源在空间中的位置？
- 主光、填充、轮廓和背景是否各自只有一个职责？
- 填充是否避免第二套硬阴影？
- 脸、手、关键物件和服装结构是否在所选明度键中可读？
- 光色是否改变固有色而非覆盖固有色？
- 每种材料是否有相符的高光宽度、透明或吸光表现？
- 雾、光束、投影和反射是否有来源？
- 光学特效是否与主光位置同轴，是否避免生成第二个无来源光源？
- 最亮点是否仍属于主焦点系统？
- 主光是否照出了当前故事节拍的动作、证据或去向，而不只是美化脸？
- 暗区是否有意保留信息，而不是因为设计未完成？
- 氛围介质是否同时改变了光、远景、表面或人物中的至少两项？

## 十六、专业依据

- [ARRI Lighting Handbook](https://www.arri.com/en/learn-help/lighting/lighting-handbook)：专业主光、填充、轮廓/头发光和背景光的职责、软硬与溢出控制。
- [ARRI Lighting Handbook PDF](https://www.arri.com/resource/blob/83996/409091c612f371b0c68b41d9dcb636db/arri-lighting-handbook-english-data.pdf)：填充宜大而柔、避免第二硬影，背景光用于纹理、颜色和主体分离。
- [Disney Animation：Lighting](https://disneyanimation.com/process/lighting/)：灯光以色彩、对比、情绪和视觉状态支持故事，并从视觉开发色键引导观众。
- [American Cinematographer：Analyzing a Script](https://theasc.com/articles/shot-craft-analyzing-a-script)：摄影从故事核心、人物目标与情绪节拍出发，再让机位、镜头和灯光提示这些变化。
- [American Cinematographer：Three Moods Prevail](https://theasc.com/articles/three-moods-prevail-in-dead-presidents)：光应以有动机、自然且克制的方式表达故事和人物情绪，不让技术本身抢戏。
- [The Met：Illumination](https://resources.metmuseum.org/resources/metpublications/pdf/Looking_to_Connect_with_European_Paintings_Visual_Approaches_for_Teaching_in_the_Galleries.pdf)：光和影塑造体积、空间、氛围与叙事意义；异常光、强反差或柔和漫射会产生不同观看与情绪效果。
- [Nikon：Using Shadows and Light](https://www.nikonusa.com/learn-and-explore/c/tips-and-techniques/using-shadows-and-light-in-your-photographs)：窗光、阴影、质感、维度和情绪的实拍经验。
- [Nikon：Take Better Portraits](https://www.nikonusa.com/learn-and-explore/c/tips-and-techniques/take-better-portraits)：反射柔光、背景分离、直闪硬影与主体角度。
- [Nikon Photography Glossary](https://www.nikonusa.com/learn-and-explore/photography-glossary)：short lighting、split lighting 等人像光型定义。
- [Adobe：Mastering 3D Lighting](https://experienceleague.adobe.com/en/docs/creative-cloud-enterprise-learn/cce-learning-hub/3doverview/3dtutorials/mastering3dlighting)：key、fill、rim 的三点光职责与冷暖对比。
- [Pixar《Toy Story 2》Colorscripts](https://www.pixar.com/toy-story-2)：光与色的动态应反映情节和情绪，而非独立装饰。
