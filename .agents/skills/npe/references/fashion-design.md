# 服装设计：轮廓、结构、材料与人物叙事

本模块提供服装标签储备和选择说明，把身份与概念拆成品类、颜色、材质、结构、层搭、装饰和动态标签。服装是角色的第二张脸，承担视觉轮廓与阶级/职业叙事的核心职责。

## 服装扩写接口

服装模块服从 [项目审美预设](aesthetic-direction.md) 与当前成品任务。对原创人物或未指定身份的普通主体，用户没有详细指定服装时可以主动设计，但“主动”不等于每次强塞高级时装、束身衣、斗篷和三层叠穿。

**指定角色是强制例外**：用户给出确定角色、但没有指定服装时，角色外观锁开启，本模块不得生成任何服装、配饰、颜色、材质、剪裁、层搭、衣物状态或 `costume design` 等候选，最终 Prompt 省略服装模块。用户明确指定服装或换装后，只围绕该锚点工作；局部外观修改不等于授权设计服装。

按四项扩写：

1. **身份与功能**：服装先回答角色在这里是谁、正在做什么、需要怎样活动。
2. **主轮廓**：选择一个能改变大形的结构，例如肩线、腰线、长度、内外松紧或不对称；普通日常服也要有清楚剪裁和比例。
3. **一个主反差**：在硬/软、贴身/宽大、哑光/反光、规则/流动中选一组；不把所有材料矛盾同时使用。
4. **身体与环境响应**：衣物受重力、姿势、座椅、风、雨和动作影响。只有存在气流或快速动作时，才加入飘动披肩、裙摆或丝带。

高级时装编辑感是一种可选任务预设，适合海报、封面、商业主视觉和用户明确要求的高级造型；生活场景、制服、功能装和历史服饰应优先保持语境可信。

## 服装标签池

### 上装与领型

```text
shirt, black shirt, white shirt, collared shirt, button-up shirt,
blouse, ruffled blouse, dress shirt, turtleneck, sweater,
crop top, camisole, tank top, bodysuit, leotard,
high collar, standing collar, mandarin collar, sailor collar,
open collar, necktie, ribbon tie, cravat, jabot
```

### 外层与肩部

```text
jacket, cropped jacket, suit jacket, military jacket, coat,
long coat, trench coat, overcoat, bolero, vest, waistcoat,
cape, capelet, hooded cape, shoulder cape, shawl,
sheer cape, patterned cape, fur trim, epaulettes,
detached sleeves, shoulder armor, pauldrons
```

### 连衣与下装

```text
dress, long dress, short dress, evening gown, ball gown,
cocktail dress, shirt dress, sweater dress, gothic dress,
skirt, long skirt, short skirt, pleated skirt, layered skirt,
high-waist skirt, pencil skirt, asymmetrical skirt, slit skirt,
pants, trousers, high-waist pants, shorts, bloomers
```

### 收束与结构

```text
corset, underbust corset, waist cincher, belt, wide belt,
high waist, fitted clothes, tailored clothes, structured shoulders,
cinched waist, pleats, gathers, drapery, cutout, slit,
asymmetrical clothes, layered clothes, overlapping clothes
```

### 手臂、腿与鞋

```text
gloves, black gloves, white gloves, long gloves, elbow gloves,
fingerless gloves, arm covers, detached sleeves, cuffs,
thighhighs, stockings, pantyhose, leggings, garter straps,
boots, knee boots, thigh boots, ankle boots, high heels,
platform shoes, loafers, sandals
```

### 材质

```text
silk, satin, velvet, lace, leather, patent leather, chiffon,
organza, tulle, sheer fabric, translucent fabric, mesh,
knit, wool, denim, brocade, damask, metallic fabric,
latex, vinyl, fur, feathers
```

### 表面与装饰

```text
patterned clothes, floral pattern, damask pattern, plaid,
striped clothes, embroidery, gold embroidery, silver embroidery,
lace trim, frills, ruffles, piping, decorative buttons,
metal accents, gold trim, silver trim, chains, straps,
tassels, red tassels, black tassels, beads, gemstones,
bird ornaments, dangling ornaments, ornate brooch
```

### 穿着状态与动态

```text
open jacket, unbuttoned shirt, off shoulder, bare shoulders,
clothes pull, clothes lift, wind lift, wet clothes,
torn clothes, damaged clothes, disheveled clothes,
flowing dress, flowing skirt, flowing fabric, fluttering cape,
billowing clothes, trailing fabric
```

### 服装块写法

```text
品类 + 颜色 + 结构 + 材质 + 纹样/装饰 + 动态

black shirt, collared shirt, dark red capelet, sheer cape,
patterned cape, ornate brooch, black corset, gold embroidery,
long black skirt, layered skirt, dark red arm covers, black gloves,
wind, flowing fabric
```

同一身体层级避免多个互斥品类；需要层搭时用 `layered clothes` 并让内外层次可理解。

## 一、服装命题

先回答四个问题：

```text
谁穿？为了什么活动？身体需要怎样移动？服装用哪一个矛盾表达角色？
```

服装命题范式：

```text
<功能原型> 被 <高级时装处理> 改造，以 <轮廓矛盾> 表达 <角色处境>。
```

例如：“维护工装被重构成礼服，用硬质肩背与被雨拉重的半透明下摆表达职责和逃离欲。”

## 二、设计顺序

```text
用途/身体 → 总轮廓 → 支撑结构 → 分割线与开口 → 材料 → 层搭 → 色彩 → 配饰 → 动作响应
```

先画黑色轮廓，不从纽扣、蕾丝或首饰开始。服装与人物本体共享一个主视觉中心。

## 三、总轮廓与比例

### 轮廓家族

| 轮廓 | 视觉作用 | 适合方向 |
|---|---|---|
| 纵长 I | 克制、锋利、权威、速度 | 长外套、直筒裙、垂直开衩 |
| A 形 | 稳定、仪式、地面感 | 披风、伞裙、宽摆下装 |
| 倒三角 | 防护、力量、舞台感 | 强肩、披肩、窄下装 |
| X 形 | 身体中心明确、戏剧、经典 | 收腰、上下体量平衡 |
| O/茧形 | 包裹、未来、疏离 | 茧形外套、圆体积针织 |
| 非对称对角 | 运动、反叛、编辑感 | 单肩、斜襟、不等长下摆 |

选择一个主轮廓，再用一个局部反轮廓制造节奏。例如大体量茧形外套内露出窄而锐利的贴身层；不要让肩、腰、袖、裙、鞋都同时夸张。

### 比例控制

- 先决定视觉腰线、肩宽、上/下身体量比、露肤与覆盖面积。
- 只设置一个主要体量区和一个安静区。
- 近景只设计镜头看得到的结构；全身图必须让鞋、下摆和地面接触共同成立。
- 裁切若发生在膝、肘、脚踝附近，调整构图或服装轮廓，避免切在关节最细处。

## 四、结构与身体

服装的形不是凭空存在：

| 结构手段 | 产生的形 | 提示词需要说明 |
|---|---|---|
| 省道/分割线 | 贴合曲面、改变视觉方向 | 收束位置、线条走向 |
| 褶裥/抽褶 | 可控体量与重复节奏 | 褶起点、展开方向 |
| 束腰/骨条 | 硬挺躯干、明确中心 | 硬结构与软层关系 |
| 垫肩/衬层 | 扩大肩或裙体量 | 支撑区域、外轮廓 |
| 斜裁 | 贴身但流动、斜向垂坠 | 布料沿身体形成连续斜褶 |
| 平面几何裁片 | 方正、文化性或未来感 | 包裹、系带、折叠关系 |
| 解构外露 | 未完成、反秩序、工艺可见 | 外露缝份/内层只选一种主手段 |

历史服装的巨大轮廓往往由内在支撑结构形成。若设计夸张裙摆、硬肩或悬空体量，要说明支撑、层叠或材料刚度；不能同时要求“无支撑轻薄雪纺”和“保持建筑般尖锐体积”。

## 五、材料决定形与光

材料不是表面贴图，它决定重量、褶皱尺度、运动延迟和高光：

| 材料 | 形态/褶皱 | 动作响应 | 光线表现 |
|---|---|---|---|
| 雪纺/薄纱 | 细密软褶、体积轻 | 延迟大、易被风提起 | 半透明、边缘亮、继承环境色 |
| 欧根纱 | 轻但有挺度、保持大弧 | 弹回明显 | 透明层叠、较脆高光 |
| 丝缎 | 流动长褶、贴体 | 滞后柔顺 | 窄而连续的亮带，明暗跳变 |
| 塔夫绸 | 脆、大折面、保持体积 | 运动时形成角折 | 明确折面高光 |
| 羊毛/呢料 | 厚、稳定、褶少 | 惯性大、摆动幅度小 | 哑光、吸光、轮廓清楚 |
| 针织 | 随身体伸缩、圆褶 | 贴合关节、回弹 | 柔和纹理与低锐度高光 |
| 皮革/漆皮 | 结构硬、折痕集中 | 大块移动，关节处压缩 | 皮革宽柔高光；漆皮锐亮反射 |
| 牛仔/棉布 | 中等刚度、磨损可见 | 可信日常惯性 | 中低高光、缝线与磨损承载叙事 |
| 金属/珠宝 | 小面积硬结构 | 与身体连接点明确 | 镜面环境色、小而强高光 |

每套服装选一个主材料承担大面积，一个反差材料制造视觉中心，一个小面积硬质配饰。材料过多会让模型平均分配注意力。

## 六、线、层次与视觉中心

- 结构线顺着或反抗身体动作线。顺向强化流动，反向制造张力。
- 层搭必须有“内—中—外”次序和可见边界；每层承担不同长度、刚度或颜色职责。
- 开口、领口、袖口、腰线和下摆共同把视线引向脸、手势或关键物件。
- 细节密度集中在一个区域：脸周/肩胸、腰手、或下摆鞋履三选一。
- 不对称必须有结构原因：单侧扣合、被动作拉开、功能口袋、披挂或损坏；不要随机把所有部件左右做不同。

## 七、配饰系统

配饰是点睛，不是收藏。从一个语言家族选择 1 个主件，至多再带 1–2 个支持件；每件只写品类或品类加一个属性，不展开细节：

| 家族 | 主件 | 支持件 |
|---|---|---|
| 几何金属 | 颈圈/胸针 | 窄耳饰、硬扣、戒指 |
| 珍珠晶体 | 发冠/长项链 | 耳坠、袖扣、细链 |
| 工业功能 | 工具带/护具 | 编号牌、卡扣、线缆 |
| 织物结饰 | 大围巾/披肩 | 系带、布花、流苏 |
| 仪式符号 | 冠/肩章/胸饰 | 徽章、纹章、权杖细节 |

配饰要么强化身份，要么控制视线，要么解释功能。不能回答其中任一项就删掉。整套配饰通常不超过 3–4 个标签；再多时画面会变成珠宝目录，而不是人物。

## 八、服装与人物动作

将衣物拆成三种运动层：

1. **贴身层**：基本跟随躯干，不独立乱飘。
2. **结构层**：外套、硬裙、肩部随主动作整体旋转，关节处压缩。
3. **自由层**：长带、薄纱、发饰晚于身体停下，形成 follow-through。

用相邻标签区分贴身层、结构层与延迟摆动的自由层：

```text
fitted inner layer, twisting torso, stiff cropped jacket, open jacket, broad silhouette, chiffon back panel, trailing fabric, curled fabric, lower-right motion
```

避免 `flowing clothes` 让所有布料无差别漂浮。厚呢、皮革和金属不应像薄纱一样响应风。

## 九、服装与整张图的颜色

完整方法见 [色彩设计](color-design.md)。服装部分在这里关心：

- 最大衣片承担主导或辅助色，不让碎配饰承担整体色盘。
- 肤色、发色与领口/肩部附近服装必须有局部明度或冷暖分离。
- 强调色随角色的叙事中心走：手势重要时落在手套边/戒指；视线重要时落在眼睛、耳饰或领口。
- 金属高光借用环境光色，不另发明第四种主色。
- 图案规模与镜头匹配：远景用大色块，近景才允许细纹样。

## 十、从现实服装到原创设计

不要直接拼两件名牌或民族服装。使用“原型—功能—结构—转译”：

```text
真实原型：雨衣
核心功能：防水、封闭开口、导流
结构特征：覆片、压胶线、抽绳、帽体
时装转译：覆片扩大成非对称披肩，压胶线变成视觉分割，透明防水层覆盖哑光内搭
```

涉及具体文化或历史服装时先查可靠馆藏：名称、穿着方式、裁剪结构和社会语境分别核对。不要把不同文化的神圣/身份符号当作无意义装饰。

## 十一、从灵感到一套衣服

1. 写服装命题和活动需求。
2. 锁定人物不可变身份锚。
3. 选择一个主轮廓和一个局部反差。
4. 决定支撑结构、腰线和主要开口。
5. 选择主材料、反差材料、配饰材料。
6. 只保留 3–5 个镜头可见结构细节。
7. 分配主/辅/强调色，并检查脸周分离。
8. 让三种材料层按动作产生不同响应。
9. 检查坐、站、转身或使用道具时是否能活动。
10. 翻译成常见 tag + 一句穿着/动态关系。

## 十二、NovelAI V5 写法

服装标签先写整体，再写结构和材料：

```text
girl, <identity anchors>, asymmetrical high-fashion outfit, cropped structured jacket, high-waisted wide-leg trousers, one chiffon back panel, matte wool and glossy leather, geometric silver earrings
```

非对称、受力与层叠也拆成相邻标签：

```text
asymmetrical clothes, single-breasted jacket, partially open jacket, ivory inner layer, structured shoulders, chiffon back panel, flowing fabric, trailing fabric
```

不存在或语义不确定的服装 tag 改为短而可见的原子词组，例如 `single chiffon back panel`；不要扩成句子，也不要用品牌、设计师或画师姓名代替结构描述。

## 十三、最后看一眼服装

- 黑色剪影能否读出主轮廓？
- 夸张体积是否有支撑结构或材料依据？
- 材料的褶皱、惯性与高光是否相符？
- 服装是否允许当前动作与场景活动？
- 是否只有一个主要体量、一个细节中心和一套配饰语言？
- 镜头裁切内是否真的看得到写入的设计？
- 换掉角色后这套衣服是否仍成立？若完全成立，需要补角色专属功能或痕迹。

## 十四、专业依据

- [Museum at FIT：Fabric in Fashion](https://www.fitnyc.edu/museum/exhibitions/fabric-in-fashion.php)：织物结构决定服装轮廓与审美，同一纤维可形成截然不同的重量、透明度和褶皱。
- [V&A：Draping—The Complete Course](https://www.vam.ac.uk/shop/books/fashion-and-textiles/draping-the-complete-course-122316.html)：省道、褶、抽褶、支撑层、斜裁与三维垂坠。
- [V&A：Balenciaga—Shaping Fashion](https://www.vam.ac.uk/articles/about-balenciaga-shaping-fashion)：面料、结构、裁剪、体量与隐藏内构共同改变人体轮廓。
- [V&A：Corsets, Crinolines and Bustles](https://www.vam.ac.uk/articles/corsets-crinolines-and-bustles-fashionable-victorian-underwear)：内在支撑结构如何产生外部廓形与体量迁移。
- [The Met：Poiret—King of Fashion](https://www.metmuseum.org/exhibitions/listings/2007/poiret)：垂坠、几何裁片和矩形平面结构如何重塑服装轮廓。
- [Parsons：Fashion Design BFA](https://www.newschool.edu/parsons/bfa-fashion-design/)：以 form、silhouette、material、process 和设计问题求解建立服装。
- [Parsons：Fashion Design Pathways](https://www.newschool.edu/parsons/bfa-fashion-design-pathways/)：身体、功能、环境、材料创新与叙事属于同一设计系统。
- [Disney Animation：Look Development](https://www.disneyanimation.com/process/look-development/)：从参考与既定形体出发，分解颜色、纹理、材料与反射并迭代。
- [V&A：Hanbok—Core Design Elements](https://www.vam.ac.uk/articles/hanbok-traditional-korean-dress)：平面裁剪、包裹与系结构提示不同服装传统不可套用同一西式立裁逻辑。
