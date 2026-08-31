# 人物设计：身份、外观、识别锚与表演意图

本模块提供人物身份、外观、表情、视线和识别锚标签。服装细节转交 [服装设计](fashion-design.md)，身体受力、四肢与手势转交 [姿势与手势](pose-gesture-design.md)，画面位置转交 [空间推理](spatial-reasoning.md) 与 [构图设计](composition-design.md)。最终输出应从标签池中选择相容项，不把后文设计知识改写成长句。

## 人物标签池

### 人数与主体

```text
1girl, 1boy, 1other, 2girls, 2boys, multiple girls, multiple boys,
girl, boy, other, solo, duo, group, crowd, no humans
```

单人可按用户习惯使用 `girl, solo` 或 `1girl, solo`；多人数量只在 base prompt 写一次。

### 情绪、表情与嘴部

```text
expressionless, stoic, serious, stern, confident, determined,
calm, relaxed, sad, melancholic, tired, nervous, worried,
surprised, shocked, angry, annoyed, embarrassed, shy,
smile, slight smile, grin, smirk, open mouth, closed mouth,
parted lips, clenched teeth, pout, blush, tears
```

选 1 个主情绪 + 0–2 个可见表情 tag。`stoic, expressionless, cold gaze` 是互补层；五个近义情绪一起使用会变得含混。

### 视线与头部方向

```text
looking at viewer, looking away, looking back, looking down,
looking up, looking to the side, sideways glance, eye contact,
facing viewer, profile, three-quarter view, head tilt,
head down, chin up, eyes closed, half-closed eyes
```

`looking down` 描述视线，`from below` 描述相机；两者可组合成向下俯视观众的权力关系。

### 头发、眼睛与识别特征

```text
short hair, medium hair, long hair, very long hair, bob cut,
ponytail, high ponytail, low ponytail, twintails, braid, side braid,
straight hair, wavy hair, curly hair, messy hair, swept bangs,
blunt bangs, side bangs, hair over one eye, ahoge,
black hair, white hair, grey hair, blonde hair, brown hair,
red hair, pink hair, blue hair, green hair, purple hair,
black eyes, blue eyes, cyan eyes, green eyes, red eyes,
purple eyes, heterochromia, glowing eyes,
freckles, mole, scar, facial mark, dark skin, pale skin
```

### 头饰与面部配饰

```text
beret, black beret, military hat, peaked cap, hair ornament,
hairpin, hairclip, ribbon, tiara, crown, horns, animal ears,
glasses, sunglasses, tinted eyewear, monocle, eyepatch,
earrings, hoop earrings, dangle earrings, geometric earrings,
choker, necklace, beaded necklace, brooch, facial jewelry
```

### 姿势、手势与动态路由

人物模块只保留角色的行为倾向；真正的基础支撑、重心、胸骨盆关系、四肢职责、持物和动态标签统一从 [姿势与手势](pose-gesture-design.md) 选择。动态效果和粒子转交 [特殊效果](effects-design.md)。

## 一、人物命题

先写一行，不从发色开始：

```text
<社会身份/职能> + <主导欲望> + <不愿暴露的矛盾> + <此刻采取的动作>
```

例如：“负责保护展品的夜班管理员，渴望离开，却在警报响起时先护住一幅无名画。”身份、欲望和矛盾必须能落到身体、物件或衣着上。

### 角色设计卡

| 层级 | 决定 | 数量上限 |
|---|---|---|
| 一级识别 | 总体轮廓、比例、发型大形、标志物 | 2–3 |
| 二级识别 | 五官倾向、神态与视线、服装结构、固定配色 | 3–5 |
| 三级细节 | 纹样、小饰品、磨损 | 0–2 个可见项，可有可无 |

在缩略图中只靠一级识别就应能分辨角色。三级细节不能承担人物身份。神态是一级资产：观众先读脸再读衣服，表情与视线的推敲永远优先于服饰细节。

## 二、形状语言与比例

形状不是性格标签表，而是全身重复的节奏：

- 圆与连续曲线倾向柔和、亲近、包容；适合脸颊、发团、袖口和道具共同呼应。
- 方与稳定水平/垂直倾向可靠、克制、沉重；可进入肩线、外套下摆和鞋型。
- 三角与尖锐斜线倾向警觉、速度、危险；只在关键轮廓重复，避免全身刺状噪声。
- 混合形状制造人物矛盾，例如“方形主体 + 少量柔软圆形内层”表达外冷内软。

每个角色选一个主形状家族和一个反差家族。将它们分布于头发、肩线、躯干、手脚和个人物件，不要只出现在一个徽章上。

### 比例策略

先决定大中小关系，再决定数值：

| 目的 | 比例处理 |
|---|---|
| 权威 | 稳定大躯干/长外套，头部相对小，支撑面宽 |
| 敏捷 | 长肢体、窄躯干、方向清楚的手脚末端 |
| 亲和 | 相对大头、短而圆的形体转换、重心较低 |
| 神秘 | 纵向拉长、面部部分遮挡、连续大形胜过碎细节 |
| 脆弱 | 小支撑、内收体块、身体被服装或环境吞没 |

这些是视觉倾向，不是人物价值判断。不要用体型替代性格；性格仍需动作和选择证明。

## 三、剪影与识别锚

将人物想象成全黑剪影，检查：

1. 发型大形与头部是否分开？
2. 手、下巴、腰、双腿和道具之间是否有负形？
3. 标志性配饰是否拥有独立轮廓，而非贴在身体内部？
4. 人物转成背面或侧面时，是否仍有 2–3 个识别点？
5. 多角色并排时，身高、宽窄、节奏和姿态是否明显不同？

身份锚优先选择结构特征：非对称发型、大体量帽/角、独特肩线、尾部轮廓、专属工具。不要把“许多小发夹”当作一级锚。

## 四、脸、头发与表情

### 脸部设计

- 先定脸型、眉眼轴、眼距、鼻口位置与下颌节奏，再定睫毛和高光。
- 只夸张一个主要比例关系，例如大眼与小下颌、长眼裂与宽颧骨；多个极端比例会失去层级。
- 左右不完全对称可增加生命感，但标志性特征必须稳定。
- 脸部可读性高于发丝细节；复杂刘海不得完全吃掉眼神，除非遮挡是叙事点。

### 表情是身体的一部分

表情按四层写：

```text
情绪意图 → 眉眼变化 → 嘴部状态 → 头部/身体响应
```

“警觉”可以是眉内收、眼睑张力、嘴唇闭合、下巴微收、胸腔后撤；只写 `serious` 往往缺少表演。身体语言先成立，脸部补精度。

## 五、人物意图怎样进入姿势

本模块只给姿势输入：身份、主导欲望、情绪、动作动词和不可牺牲的识别锚。随后使用 [姿势与手势](pose-gesture-design.md) 完成“基础支撑 → 重心 → 动作线 → 躯干 → 四肢 → 手势/接触 → 次级动态”。不要在人物模块与姿势模块各生成一套竞争动作。

## 六、人物与物件/人物的互动

### 人物—物件

物件必须改变姿势：

- 重物改变支撑和肩髋角度。
- 易碎物引发保护性手势和视线。
- 长柄物件形成第二动作线，不能切断脸或关节。
- 穿戴物影响身体可动范围；硬领、紧束、长摆都应反映在动作选择中。

### 人物—人物

先写关系动词，再写接触：

| 关系 | 距离/角度 | 可见行为 |
|---|---|---|
| 信任 | 距离近、方向开放 | 共享重心、递交物件、视线允许离开对方 |
| 对峙 | 轴线相反、空间被压缩 | 抢占中心、手势拦截、视线锁定 |
| 保护 | 一前一后、轮廓嵌套 | 前者扩大支撑，后者被部分遮挡 |
| 疏离 | 大负空间、视线错开 | 身体朝不同方向，动作不闭环 |
| 协作 | 不同动作指向同一目标 | 工具和视线汇聚，职责不重复 |

每名角色有不同姿势轮廓和职责。不要让多人“都看镜头、都伸手、都站同一平面”。

## 七、原创与版权角色

### 原创角色

按以下顺序建立：

1. 身份和行为命题。
2. 一级轮廓与比例。
3. 2–3 个身份锚。
4. 固定发型/五官/体征。
5. 服装和色彩如何延续人物气质。
6. 中性、核心、极端三种表情/姿势测试。

### 指定角色与版权角色的四大绝对铁律

当用户在输入中直接指定了具体角色标签（如版权角色名 `character_name (series)` 或特定角色识别标签时）：

1. **绝对不要自己加角色的外貌描述词**：
   - **严禁**擅自追加发色、瞳色、发型、耳朵或固有体征标签（如不要在指定角色后补 `white hair, blue eyes, twintails`）！
   - 模型对成熟的角色标签已有深度的固有记忆与原生绑定，擅自追加外貌词极易引发特征污染、权重失衡或画蛇添足的畸变。外貌完全交由角色标签本身表达。
2. **未指定服装时，绝对不要设计角色造型**：
   - 开启角色外观锁，不新增体型、脸部、头发、固有特征、服装、配饰、颜色、材质、剪裁、层搭、衣物状态，也不添加 `character design`、`costume design` 等元词。
   - 用户没有提供可保留的外观或服装词时，Prompt 省略外观模块和服装模块；不能把“没说”理解成自由设计。
   - 用户只点名一个局部改动时，仅保留或完成该改动，不联动补全其他角色设计层。
3. **绝对不要去臆测角色是谁**：
   - 用户给什么角色标签就严格使用什么，**严禁**基于自己的推测去“脑补”这可能是哪个画作或历史人物，更**严禁擅自替换角色名或强行改写角色身份**。
4. **把创造力全部投向角色设计之外的关键层**：
   - 面对已指定角色的请求，模型的创造力不应耗费在复述其既有外貌上，而应投入 [项目审美预设](aesthetic-direction.md) 的关键层：叙事瞬间、情绪神态、身体叙事、构图、空间场景、背景、色彩、光影与平面构成。

### 严格遵循唯一主体原则（Strict Solo Rule）

- **除非用户明确要求多人**（如显式包含 `2girls`, `group`, `duo`, `with another person` 等明确指示）：
- **画面必须严格维持唯一主体（`solo, 1girl` 或 `solo, 1boy`）**！
- 坚决杜绝为了所谓“画面丰富”而自行增设次要配角、背景人影或路人。任何未被明确请求的多余人物都会导致主体焦点分散、属性严重串色（cross-contamination）以及多头多身等恶性翻车。

## 八、让人物真正不同

多人或批量角色设计时，从每行建立差异：

| 维度 | 角色 A | 角色 B | 角色 C |
|---|---|---|---|
| 总轮廓 | 纵长 | 宽稳 | 小而圆 |
| 主形状 | 三角 | 方 | 圆 |
| 重心 | 前倾 | 居中 | 后撤 |
| 动作速度 | 瞬发 | 缓慢 | 跳跃式 |
| 服装结构 | 硬裁剪 | 实用层搭 | 软垂坠 |
| 颜色职责 | 冷主色 | 中性承托 | 暖强调 |

至少三个维度不同，但全组仍共享世界观材料、纹章或工艺规则。

## 九、从灵魂到成品人物

1. 提取用户给出的身份、外貌、种族体征和标志物硬约束。
2. 写人物命题：身份、欲望、矛盾与此刻动作。
3. 选择主形状家族和一个反差家族，确定大中小比例。
4. 设计一级轮廓，并用黑色剪影比较至少三个变体。
5. 选择 2–3 个结构性识别锚，再补五官、头发和体征。
6. 用“动词 + 情绪 + 受力”设计姿势，检查动作线、承重和负形。
7. 让表情、头部角度和身体共同表达同一心理状态。
8. 绑定一个私人物件或环境接触点，使身份进入动作。
9. 多角色时比较比例、形状、重心、动作速度和颜色职责，至少三项不同。
10. 单人翻译到连续 Prompt；多人按 base + Character prompts 分配，最后做剪影、身份、受力和相机测试。

## 十、翻译成 NovelAI V5

骨架用短词组：

```text
standing, contrapposto, weight on one leg, mid-turn, twisting torso, one hand adjusting collar
```

受力与延迟优先拆成动作和动态标签：

```text
contrapposto, twisting torso, looking back, mid-turn, s-curve pose, flowing coat, coat tails, flowing hair, wind, dynamic pose
```

单人图将这些标签放入连续 Prompt；多人图把个人姿势和持物放入对应 Character prompt。复杂姿势被忽略时先删除次级动作，不增加更多解剖描述。

## 十一、最后看一眼人物

- 黑色剪影中能否辨认人物与核心动作？
- 去掉脸部表情后，身体是否仍表达情绪？
- 承重、支撑、负载和动作方向是否一致？
- 一级识别锚是否少而强，三级细节是否服从？
- 角色是否只凭发色区分？若是，必须重做比例、轮廓或动作。
- 角色换装后是否仍可识别，且新衣服符合身份和活动？
- 相机是否能清楚看到主手势与表情？

## 十二、专业依据

- [Disney Animation：Visual Development](https://www.disneyanimation.com/process/visual-development/)：角色外貌、衣着和居住世界共同强化故事主题。
- [Disney Animation：Modeling](https://www.disneyanimation.com/process/modeling/)：以形体、重量、存在感、全角度检查和配饰支持角色个性与故事。
- [Disney Animation：Animation](https://www.disneyanimation.com/process/animation/)：清楚 staging、重量、动作、follow-through 与 secondary action。
- [Disney Animation：Hand-Drawn Animation](https://www.disneyanimation.com/process/hand-drawn-animation/)：强姿势、表情、质量与重心塑造人物思维和情感。
- [Animation Mentor：Introduction to Character Design](https://www.animationmentor.com/workshops/introduction-to-character-design/)：参考、形状、比例、不对称、正负形、迭代和简化。
- [Animation Mentor：Building Appealing Character Poses](https://www.animationmentor.com/blog/tutorial-building-appealing-character-poses-for-animation/)：含义、剪影、动作线、contrapposto、重量、平衡和最终机位。
- [Animation Mentor：Exaggeration and Appeal](https://www.animationmentor.com/blog/exaggeration-the-12-basic-principles-of-animation/)：以夸张动作线强化关键叙事姿势，同时保持角色 on-model。
- [Proko：How to Draw Gesture](https://static.proko.com/static/course-lesson/how-to-draw-gesture)：用 C/S/I 与少量线条抓动作、能量和身体语言。
- [Proko：How to Draw Balanced Poses](https://www.proko.com/course-lesson/how-to-draw-balanced-poses/)：承重、支撑、肩髋反向平衡。
