# 平面设计：让信息、文字与图像成为一个画面

平面设计模块首先提供可直接堆叠的版式、背景、图形、文字与印刷质感标签；后文知识用于选择和删减，不应被改写成 Prompt 长句。平面设计是在有限平面里安排观看顺序，不是给插画事后贴标题。

当任务涉及海报、封面、杂志版式、唱片视觉、品牌主视觉、包装、宣传图、标题设计、信息标签、图像与文字结合，或用户明确要求“平面感”“设计感”“版式感”时，读取本模块。二维大形、Gestalt 分组、负形与节奏由 [形状与节奏](form-rhythm-design.md) 先求解；含英文标题、正文、数字信息或中英混排时同时读取 [英文排版](english-typesetting.md)。只有图像本身需要深度时才调用 [空间推理](spatial-reasoning.md)，版式层仍保持二维层级；多格页面、阅读顺序与格间连续性改走 [顺序视觉与漫画](sequential-comic-design.md)。

## 平面设计标签池

### 成品类型

```text
graphic design, poster design, editorial design, layout design,
magazine cover, book cover, album cover, cover art,
advertisement, promotional art, key visual, package design,
typographic poster, character poster, fashion magazine
```

### 平面基础

```text
flat design, flat color, color blocking, bold graphic shapes,
geometric design, geometric shapes, abstract shapes,
minimalist, minimalism, maximalism, negative space,
clean layout, grid layout, modular layout, asymmetrical layout,
symmetrical layout, centered layout, visual hierarchy
```

### 背景

```text
solid color background, vibrant background, color block background,
geometric background, abstract background, patterned background,
gradient background, minimalist background, simple background,
red background, black background, white background,
repeated shapes, circles, squares, diagonal lines, frame
```

### 字体与文字

```text
typography, bold typography, large typography, oversized text,
display typography, serif, display serif, sans-serif,
condensed type, extended type, italic type, uppercase text,
small text, fine print, title, subtitle, text, english text,
japanese text, chinese text, vertical text, text behind person,
text overlay, typographic composition, readable text
```

### 图像与文字关系

```text
dramatic crop, cropped composition, overlapping elements,
text behind person, text in foreground, image and text,
layered composition, cutout, silhouette, frame within a frame,
large title, edge-to-edge, border, margin, wide margins
```

### 现代与编辑气质

```text
editorial, modern design, swiss style, international style,
bauhaus, constructivism, geometric design, asymmetrical layout,
clean typography, limited palette, black and red,
high contrast, bold composition, fashion editorial
```

### 技术与档案气质

```text
technical drawing, diagram, infographic, data visualization,
grid, fine lines, labels, annotations, numbers, coordinates,
monospace, interface, heads-up display, blueprint,
schematic, information design, modular layout
```

### 拼贴、印刷与实验质感

```text
collage, photomontage, cut and paste, torn paper,
paper texture, print texture, screen print, risograph,
halftone, screentone, photocopy, grain, rough texture,
distressed texture, ink bleed, misregistration,
limited colors, duotone, overprint
```

### 平面标签块写法

```text
成品类型 + 平面骨架 + 背景 + 字体 + 图文关系 + 色彩/纹理

flat design, color block background, geometric background,
abstract shapes, graphic design, poster design, magazine cover,
bold typography, english text, layout design, vibrant background
```

这组标签应像用户示例一样直接进入 Prompt。只有要求标题精确绕过脸部、手或武器时，才补一条短关系句。

## 一、先决定这张平面作品要完成什么

在考虑字体、网格和装饰前，先用一句话确定：

```text
让 <哪类观众> 在 <观看距离/媒介/时长> 内先感到 <第一反应>，
再读到 <核心信息>，最后记住 <一个视觉动作或符号>。
```

同一个内容在不同媒介里会成为不同画面：

| 媒介 | 第一职责 | 观看方式 | 常见风险 |
|---|---|---|---|
| 街头海报 | 远处抓住，近处补充 | 移动、短暂、环境复杂 | 信息太小、焦点太多 |
| 书籍/专辑封面 | 建立气质与识别 | 手持、可反复观看 | 只有漂亮图，没有标题关系 |
| 杂志跨页 | 带领进入内容 | 顺序阅读、翻页 | 每页各自成立却没有节奏 |
| 品牌主视觉 | 产生可延展的识别 | 多尺寸、多触点 | 只有一次性构图，无法变化 |
| 社交媒体图 | 一秒识别与停留 | 小屏、快速滚动 | 微小文字与细节失效 |
| 包装 | 识别、层级与物体结合 | 旋转、触摸、货架对比 | 忽略折面、边缘与材质 |
| 信息图形 | 帮助比较和理解 | 扫读、查询 | 用装饰代替编码逻辑 |

先选一个首要职责。平面作品可以丰富，但不能同时把标题、人物、标志、日期和装饰都当作第一主角。

## 二、视觉层级：安排第一眼、第二眼、第三眼

视觉层级不是“标题大、正文小”这么简单。眼睛会被以下力量牵引：

- **尺度**：大形先于小形，但异常小且被大面积留白包围的元素也能成为焦点。
- **明度与色彩对比**：亮暗差、纯度差、冷暖差都能建立前后关系。
- **位置**：边缘、中心、视线入口、图像动作线的终点具有不同张力。
- **隔离**：一项内容远离群组时，会显得重要或孤独。
- **密度**：细节密集区会吸引眼睛，安静区让视线休息。
- **方向**：斜线、视线、手势、文字基线和重复形状会推动阅读。
- **形态差异**：圆与尖、手写与机械、细与粗、平滑与颗粒都能制造角色差异。
- **语义重量**：脸、眼睛、数字、可读文字和熟悉符号天生会抢注意力。

通常只建立三级：

```text
第一眼：一个不可错过的形象或标题
第二眼：动作、关系、日期或副标题
第三眼：署名、编号、标签、纹理与奖励细节
```

如果眯眼后所有东西强度一样，就没有层级。若第三层比第一层更吵，先降低它的对比、尺寸、密度或饱和度，不要继续放大第一层。

## 三、知觉分组：观众会自动把什么看成一组

利用 Gestalt 知觉原则组织信息：

- **接近**：距离近的元素会被视为同组。标题与日期不应因为随手靠近而产生错误归属。
- **相似**：颜色、形状、大小或字重相似会形成类别。用一种差异表示一种意义，不要随意变化。
- **共同区域**：底色、框线或容器能强力建立群组，通常比微小间距更明显。
- **连续**：眼睛倾向沿线条、边缘和对齐关系移动；可用它串联标题、人物动作和信息。
- **闭合**：缺口形状仍可能被脑补完整，适合标志、遮挡与负空间，但关键信息不能依赖过度猜测。
- **图底**：主体与背景需要可分。可以故意暧昧一瞬，但最终要让观众知道什么是“形”、什么是“场”。
- **共同方向**：朝同一方向运动或倾斜的元素会形成群体，可制造速度和秩序。

先让分组符合信息关系，再考虑装饰。错误的分组比“不够漂亮”更伤害理解。

## 四、网格不是牢笼，是让变化有依据

网格负责建立共同的看不见的线，让不同尺寸和类型的元素彼此有关系。

### 网格的部件

- **页边**：决定内容与边缘的呼吸，也决定作品显得庄重、紧迫还是廉价拥挤。
- **栏**：分配文本和图像宽度；栏数越多，变化越丰富，但也越容易碎。
- **栏间距**：不是空废，而是阻止相邻内容误读成同组。
- **模块**：横向与纵向共同切分，适合目录、系列海报、信息密集版式。
- **基线**：让跨栏文字拥有共同节奏，尤其重要于编辑设计。
- **关键线**：即使没有完整网格，也至少建立两三条重复对齐线。

### 选择网格

| 画面气质 | 合适起点 |
|---|---|
| 庄重、文学、奢华 | 宽页边、少栏、稳定轴线、较长停顿 |
| 现代、理性、机构 | 多栏模块、清楚基线、非对称平衡 |
| 新闻、档案、技术 | 密集栏、编号、细规则线、明确层级 |
| 青春、音乐、实验 | 先建立简洁骨架，再允许一处越界或碰撞 |
| 极简海报 | 大面积空域加少数强关键线 |
| 高密度海报 | 小模块重复，靠尺度突变或色域划出主次 |

### 什么时候打破网格

越界应有可见原因：制造速度、表现失控、突出唯一主角、让图像跨页、回应人物动作或建立空间错觉。打破一条规则时，至少保留另一条稳定关系，例如共同基线、统一边距、重复色彩或一致字族。没有秩序可破的“破格”只会像误差。

网格也可以从内容中长出来：标题字宽、人物轮廓、乐谱线、建筑结构、包装折线都可以成为对齐依据。

## 五、留白是一种主动形状

留白不等于白色，也不等于剩余空间。它可以是黑、色块、未印刷纸张、模糊图像或纯净天空；关键是它是否承担职责。

留白可以：

- 隔开不同信息层级。
- 让小标题具有尊严和张力。
- 形成方向，把眼睛推向人物、物件或文字。
- 暗示距离、沉默、稀缺、奢华、孤独或停顿。
- 给裁切、装订、屏幕边缘和环境干扰留下安全余地。

不要把所有空白填满，也不要把“极简”理解为把内容缩小放中央。好的极简依靠比例、边距、字距、光学平衡和材料感，任何一处松散都会被放大。

## 六、字体不是标签，是声音、结构和图像

### 先给文字分角色

一张作品常见三类文字：

1. **展示文字**：标题、名称、数字或一句主张；可以极具性格。
2. **阅读文字**：副标题、简介、正文；应让语言顺畅进入，而不是让字体不断被意识到。
3. **微型信息**：日期、地点、编号、署名、页码；小而不弱，靠字重、对比和位置保持可读。

每类只承担自己的声音。不要让正文像海报标题，也不要让所有微型信息变成无意义的技术装饰。

### 字体选择

- 先判断气质轴：人文或机械、古典或当代、温柔或强硬、正式或亲密、稳定或不安。
- 少量字族通常更有力量。一个拥有多字重与宽度的家族，往往比五种互不相干的字体更丰富。
- 配对需要“有差异但有亲缘”：例如骨架、字面大小、笔画对比或历史语境中至少有一项呼应。
- 不要把衬线、无衬线、手写、等宽各放一种只为显得设计丰富。
- 展示字体可以牺牲部分阅读速度换取性格；正文与功能信息不能。

### 排字的关键旋钮

- **字号**决定声音大小，但字面大小不同的字体在同字号下视觉尺寸不同。
- **字重**改变颜色密度和语气；很细的字在小尺寸、低对比或复杂背景上容易消失。
- **字宽**影响速度与空间：窄体适合高耸、紧迫、信息压缩；宽体更稳定、更有横向占有感。
- **行距**决定段落的空气与连续性。长行和复杂字形通常需要更松行距。
- **字距**应看整体灰度；全大写标题常需重新调整，正文不应为了“高级”被任意拉开。
- **字偶距**处理具体字对的洞与碰撞，尤其是超大标题。
- **行长**影响阅读耐力；连续正文避免过长，必要时缩窄栏宽而不是盲目增大字号。
- **对齐**产生性格：左齐自然稳定，居中仪式感强但不适合长段，右齐有张力但入口较弱，两端对齐需要控制词间空洞。
- **段落轮廓**也属于画面；避免一行孤字、难看的短末行和无意形成的河流。

建立层级时优先使用 2–3 种变化轴，例如“字号 + 字重”或“位置 + 色彩”；不要给每一级同时更换字体、字号、颜色、大小写、斜体和框线。

## 七、中文、日文与中西混排

中文与日文不是把拉丁字母替换成方块字。它们有自己的字面、标点、行首行尾和直排传统。

英文自身的行长、行距、字偶距、断词、两端对齐、大小写、数字与标点要求详见 [英文排版](english-typesetting.md)；中英混排必须同时尊重两套文字的视觉结构。

- 汉字通常以近似方形字框组织，密度天然高于拉丁字母；中文标题需要通过字号、字重、空间与位置建立层级，不要默认用夸张字距制造“高级感”。
- 中文正文先保证标点挤压、行首行尾禁则和段落灰度，再谈视觉造型。
- 中西混排时观察两种文字的视觉中心、字面大小、基线与重量，不只让软件字号相同。
- 数字、拉丁字母与汉字之间的间距要有节奏；日期和英文短语可成为不同密度的视觉单元。
- 直排不是把横排旋转九十度。标点位置、长音符号、数字、拉丁字母、栏序和阅读方向都需要重新设计。
- 竖排可以产生仪式、文学与空间延伸感；横排更接近当代信息阅读。选择应来自内容，而不是异国装饰。
- 画内准确文字仍受 NovelAI 生成能力限制。保持短、明确，给文字留出简单背景和足够尺度。

## 八、让图像与文字发生关系

先选择谁主导：

| 关系 | 画面特征 | 适用 |
|---|---|---|
| 图像主导 | 一幅强图占据主要面积，文字克制地定位和说明 | 角色海报、封面、摄影主视觉 |
| 文字主导 | 标题本身成为最大形状，图像支持语义或提供触感 | 活动海报、标题实验、宣言 |
| 双主角 | 图与字在尺度或位置上形成对峙 | 文化海报、杂志封面 |
| 融合 | 文字穿过、绕过、藏入或被图像激活 | 概念海报、艺术主视觉 |
| 系列化 | 固定版式骨架，图像、颜色或标题按规则变化 | 品牌活动、栏目、系列封面 |

### 可用的关系动作

- **裁切**：把图像当作平面形状，而不是必须完整展示的照片。裁切应强化表情、动作或物体特征。
- **并置**：让两种图像或图文因尺度、语义或时代差异产生第三层意思。
- **遮挡**：制造前后和亲密感；不能无意遮住脸、手势或唯一识别字。
- **环绕**：让文字顺着轮廓、轨迹或空间边缘行动，但长正文仍需稳定阅读区。
- **穿插**：部分字在前、部分字在后，建立空间；层次必须清楚，不能像错误覆盖。
- **替代**：让物件、负空间或人物动作承担某个字形的一部分，适合短标题和标志性构图。
- **重复**：标题、数字或符号形成节奏、空间或噪声；至少保留一个清楚可读的主版本。
- **对齐**：让标题边缘与人物眼线、肩线、建筑边缘或光束建立隐形关系。

若文字只是“浮在图上”，检查它是否共享了图像的边缘、尺度、方向、深度、颜色或语义。至少需要一种真实关系。

## 九、颜色在平面设计中的职责

平面色彩先服务识别和层级，再服务情绪。详细配色仍读 [色彩设计](color-design.md)，这里关注版式中的颜色行为。

- 建立背景色、信息色、强调色和图像色的职责，不按元素随机分配。
- 大面积色决定整体气压；小面积高纯色适合定位关键信息。
- 同一强调色反复出现会把离散内容连成一组。
- 文字叠在图像上时看最差区域的明暗，不只看平均效果；必要时移动、加实色底、局部压暗或改变裁切。
- 不只依靠色相区分类别，也使用形状、位置、标签或纹理。
- 强对比不等于每处都黑白相撞。保留中间层能让真正的高对比更有效。
- 印刷专色、荧光、金属墨和纸张本色属于物质语言；无法真实输出时，不要假装屏幕 RGB 就等于印刷效果。

面向需要阅读的信息时，可将 WCAG 作为最低警觉：普通文字与背景通常至少达到 4.5:1，大字号文字至少 3:1。艺术海报可以局部使用低对比作为气氛，但日期、地点、价格和行动信息仍应清楚。

## 十、形状、线条、图标与纹理

### 形状语言

- 圆形偏向聚合、柔和、循环和目标。
- 方形偏向稳定、制度、容器和模块。
- 三角与斜线偏向方向、冲突、速度和不稳。
- 有机形偏向身体、自然、亲密和不可预测。

这些不是固定象征。真正含义来自比例、颜色、边缘、重复方式和内容语境。

### 线条

线可以分隔，也可以连接、测量、强调方向或暗示技术感。一套作品通常只需要一套主要线条性格：发丝细规则、粗黑条、手绘颤线或几何轨迹。混合太多会破坏统一。

### 图标与符号

- 保持共同的视角、圆角、描边、填充逻辑和视觉重量。
- 图标不是缩小插画；在小尺寸下应先保留最能识别的差异。
- 文化符号先确认语境，避免只因“看起来东方/复古/科技”而误用。
- 一个能反复变化的核心符号，比十个互不相关的装饰图标更适合建立系列识别。

### 纹理

纹理应说明媒介、年代或情绪：丝网套色、纸纤维、网点、复印颗粒、折痕、油墨堆积、像素或压印。不要把所有“复古纹理”同时使用。纹理密度也应有层级，不能盖住文字结构和人物焦点。

## 十一、节奏、重复与系列感

平面作品的节奏来自相似元素按某种规律出现：

- 等距重复产生秩序和机构感。
- 间距逐渐变化产生加速、扩张或呼吸。
- 大小交替产生拍点。
- 同一元素发生有限变体可建立系列身份。
- 重复到接近纹理后，单个元素的语义会减弱，整体密度成为主角。

系列设计需要“恒定项 + 变化项”：固定网格、标志位置、字体角色或边距，再让主图、标题尺度、主题色或一个图形动作变化。所有东西都固定会僵硬，所有东西都变化则失去识别。

## 十二、十三种可复用的视觉动作

从经典与当代海报研究中，可以提炼出这些创作动作。每张只选 1–2 个作为核心：

1. **聚焦眼睛**：用隔离、对比、视线或框架把注意力压向一点。
2. **让眼睛暂时过载**：密集、重复或冲突制造能量，再留一个识别锚。
3. **把文字当图像**：字的轮廓、密度、节奏和尺度先被看见，随后才被阅读。
4. **重叠**：通过透明、遮挡或套色让两个意义同时存在。
5. **剪切与重组**：把图像拆成新关系，强调跳跃、记忆或媒介痕迹。
6. **激活表面**：使用网点、压印、反光、颗粒或纸张，让物质感成为信息。
7. **极度简化**：只留一个形、一个词或一种关系，让比例承担全部压力。
8. **讲一个小故事**：安排之前、现在与之后的证据，而不只陈列主题。
9. **放大一个特征**：把手、眼、字、物件或纹理放到超常尺度。
10. **制造双重意义**：让一个形同时读成两件事，或让图文互相改写。
11. **改变尺度关系**：用不合常理的大小制造幽默、权力或超现实。
12. **激活斜线**：用倾斜的基线、裁切和动作产生速度与不稳定。
13. **建立可变化的规则**：让颜色、孔洞、符号、裁切或标题位置在系列中重复并变奏。

动作是创作的动词，不是效果清单。选定后让网格、图像、字体、色彩和材料共同回应它。

## 十三、审美方向图谱

### 国际主义现代版式

**气质**：清晰、理性、克制、公共性。  
**语言**：非对称网格、无衬线字体、客观摄影、少色、高对齐精度。  
**关键**：秩序中必须有一处真正的尺度或位置张力。  
**避免**：把“瑞士感”简化成小黑字、红色方块和空白模板。

### 包豪斯与构成主义

**气质**：实验、工业、运动、社会传播。  
**语言**：几何形、斜线、有限原色、摄影拼贴、字形本身参与构图。  
**关键**：形式应体现功能、技术或时代乐观/冲突。  
**避免**：无意义地堆圆、三角、红黑和假旧纸。

### 编辑现代主义

**气质**：知识、文化、节奏、沉静权威。  
**语言**：稳定正文系统、强标题比例、跨页呼吸、图注与页码的精细层级。  
**关键**：连续页面需要变化节奏：开场、展开、密集、停顿。  
**避免**：每一页都像独立海报，失去阅读连续性。

### 日式平面气质

**气质**：精确秩序与大胆形象并存，可克制也可艳烈。  
**语言**：平面色、强轮廓、书写性、材料触感、传统形式与现代几何的重新连接、对空与间距的敏感。  
**关键**：文化来源应进入结构和节奏，而不是只贴符号。  
**避免**：把红日、波浪、印章、纸纹当作自动生成的“日本感”。

### 奢华与文化时装

**气质**：稀缺、触感、控制、姿态。  
**语言**：大留白、精细字距、强图像裁切、低饱和底色与一处金属或高纯强调。  
**关键**：真正的高级感来自比例、材质和删减。  
**避免**：细衬线字、金色和黑底的机械套装。

### 技术档案与信息美学

**气质**：精确、观察、分类、未来考古。  
**语言**：编号、坐标、规则线、等宽小字、图例、局部放大、模块网格。  
**关键**：至少一部分信息要真实对应图像或世界设定。  
**避免**：铺满不可读伪数据，让标签变成噪声。

### 拼贴、刊物与复印文化

**气质**：即时、反权威、亲手制作、社会现场。  
**语言**：剪贴边缘、复印层次、手写与机器字冲突、错位套印、有限廉价色。  
**关键**：粗糙必须带有态度、来源或制作逻辑。  
**避免**：整张均匀加纸纹和噪点，做成无差别“复古滤镜”。

### 后现代与反设计

**气质**：挑衅、矛盾、游戏、文化混杂。  
**语言**：故意不稳定的网格、多种历史引用、颜色碰撞、夸张装饰或俗艳符号。  
**关键**：先知道打破的是哪条惯例，以及打破它表达什么。  
**避免**：把不可读、随机和堆叠误当成实验。

### 当代最大主义

**气质**：高能、庆典、喧闹、网络化。  
**语言**：超大字、密集图像、亮色、重复、幽默和突变尺度。  
**关键**：用一个形状家族、一条阅读路径或一个稳定色域维持整体。  
**避免**：每个元素都用不同效果，导致没有任何东西真正响亮。

### 安静极简

**气质**：沉思、精确、诗性、距离。  
**语言**：少量元素、细微比例差、大面积空域、材料本色、低声量字体。  
**关键**：元素越少，位置、边缘、字距和色差越需要准确。  
**避免**：仅仅“少放东西”，却没有空间张力与概念。

## 十四、不同成品怎样构思

### 海报

先在缩小到邮票大小时确认一个主形仍可识别。标题与图像至少发生一种关系；日期和地点形成稳定的次级信息岛。街头使用时考虑远近两种阅读距离。

### 封面

封面不是故事说明书，而是入口。用一个意象或裁切承诺内容气质；标题、作者/艺人名和图像必须有明确主次。缩略图下仍应保留名称识别。

### 杂志与编辑跨页

先设计阅读节奏：标题进入、导语、正文、图像、图注、页码。跨页中心装订不是空白线，重要脸部、文字和细节不要落入装订损失区。让相邻跨页在密度上有呼吸变化。

### 品牌主视觉

不要只做一张好看的海报。找到一个可以在不同图片、颜色、比例和尺寸中重复变奏的动作，例如固定裁切、可伸缩标题、重复符号、边缘框或双色套印。

### 社交媒体视觉

先看小尺寸：大形、人物脸、短标题和品牌锚是否仍清楚。边缘保留平台裁切安全区，减少细小装饰与长文字。系列帖依靠固定位置或色彩节奏建立连续性。

### 包装

把它当成立体物：正面负责第一识别，侧面和背面展开信息，折线、封口和开窗可以成为图形。考虑货架并置时的系列节奏，以及材料、油墨与触摸带来的真实颜色变化。

## 十五、与人物插画结合

- 先决定人物是“故事主体”还是“版式素材”。前者保护脸、眼神、手势和动作；后者可以更大胆裁切、重复、遮挡或色块化。
- 字体性格应回应人物，不必复述人物。例如冷静角色可配紧张斜线制造故事，而不是一切都冷静。
- 大标题可以放在人物后方制造深度，也可覆盖服装大色面；不要遮住唯一识别特征。
- 文字位置应考虑头发、衣摆、武器、视线和光束的方向，让它们共同推动阅读。
- 复杂人物图配更克制的图形系统；极简人物轮廓可以承受更大胆字体和色块。
- 图像的局部颜色可被提取为强调色，但文字必须与它所在的实际背景保持分离。

## 十六、写入 NovelAI V5

先用标签确定作品类型、网格、图文层叠、留白和焦点，再在绝对末尾写实际短文字：

```text
graphic design poster, editorial layout, bold typography,
asymmetrical grid, clean negative space, geometric color blocks,
dramatic image crop, visual hierarchy, limited color palette,
large condensed title, left-side typography, text behind character,
overlapping elements, unobstructed face, unobstructed hand,
small text block, upper-right text, typography-safe area
```

按实际风格替换，不要把以上词组当万能前缀。需要实验气质时可写 `photomontage, offset print texture, misregistration, torn paper edges`；需要安静编辑感时可写 `wide margins, restrained typography, precise alignment, generous negative space`。

### 准确画内文字

- 文字越短、越大、背景越简单，成功率越高。
- 描述字体的视觉性格与位置，不编造具体字体文件名。
- 标题、副标题和小型信息最好分清主次；不要要求模型同时正确生成大段正文。
- 在 base prompt 加入 `text` 和相应语言 tag。
- 真正文字放在 `Prompt` 绝对末尾的 `Text:` 后，之后不再添加任何 tag。
- 检查 Quality Tags 自动带入的 `no text` 是否与目标冲突。

```text
text, english text, graphic poster, massive black title, vertical title, left margin, small red date block, lower-right text
Text: AFTERIMAGE
```

### 平面设计专用质量强化方向

根据画面选择 5–9 个，不要全部堆入：

```text
precise visual hierarchy, clean large shapes, intentional alignment,
controlled detail density, crisp contour edges, balanced negative space,
clear typography-safe areas, harmonious color separation,
refined print-like finish
```

若追求复印、丝网或错位套印质感，不要用 `clean` 消灭它；改为 `controlled rough texture, deliberate ink spread, intentional misregistration, readable primary typography`。

## 十七、最后退远一点看

- 缩成缩略图后，第一眼是否还在？
- 隐去文字后，图形与空间是否仍有骨架？隐去图像后，文字本身是否仍有层级？
- 每个对齐关系是有意的，还是差一点碰巧对上？
- 留白是否形成形状和方向，而不是边角剩余？
- 字体角色是否足够少，层级是否通过克制差异建立？
- 图与字是否至少共享一种真实关系？
- 颜色是否帮助分组和阅读，关键信息是否有足够明暗对比？
- 实验部分是否仍留有一个稳定锚点？
- 中文、日文或中西混排是否尊重各自的字面与标点？
- 若是印刷品，重要内容是否避开裁切和装订风险，图像与色彩是否适合实际输出？
- 平面质量强化是否针对当前作品的边缘、层级、文字安全区和材料气质？

若作品只是“正确”，加入一个真正属于内容的视觉动作；若作品已经很响，删掉一个声部。

## 十八、研究资料

### 海报、历史与视觉文化

- [MoMA：Typography and the Poster](https://www.moma.org/calendar/exhibitions/443)：字体从信息载体发展为具有表现力的视觉媒介。
- [MoMA：Bauhaus Graphic Design](https://www.moma.org/explore/inside_out/2009/11/06/bauhaus-the-graphic-design-department-goes-back-to-school/)：网格、有限形状、材料节制与历史语言的当代转译。
- [MoMA：Rediscovering The New Typography](https://www.moma.org/explore/inside_out/2010/02/12/rediscovering-the-new-typography/)：非对称现代版式与新字体观念。
- [MoMA：Constructivist Poster Design](https://www.moma.org/interactives/exhibitions/1997/sternbergbrothers/)：拼贴、暗示运动、尺度与透视变形、字色表现。
- [MoMA：Recent Japanese Posters](https://www.moma.org/documents/moma_catalogue_1739_300062960.pdf)：平面色、大胆色彩、书写性、材料触感与精确秩序。
- [Japan House London：Japanese Graphic Design](https://www.japanhouselondon.uk/read-and-watch/japanese-graphic-design/)：日本平面设计从传统印刷到现代实验、空与传播观念的发展。
- [Letterform Archive：Bauhaus Typography at 100](https://exhibitions.letterformarchive.org/bauhaus/exhibit/introduction)：几何、实验字形、图像和功能主义的印刷遗产。
- [Cooper Hewitt：How Posters Work](https://www.cooperhewitt.org/wp-content/uploads/2015/02/Final-How-Posters-Work-Release-4-30-15.pdf)：聚焦、重叠、简化、叙事、尺度、斜线、表面与视觉规则等海报动作。
- [AIGA Eye on Design：Typography Can Create the Grid](https://eyeondesign.aiga.org/the-micro-and-the-macro-of-balmer-hahlens-award-winning-texture-heavy-prints/)：网格可以从文字比例、材料和系列展示条件中生成。
- [AIGA Eye on Design：Contemporary Grid-Based Typography](https://eyeondesign.aiga.org/for-typography-thats-both-timeless-timely-look-to-graphic-design-wunderkinds-at-amsterdams-mainstudio/)：在规则中游戏，以及历史结构与当代字体之间的张力。

### 层级、网格、字体与可读性

- [Nielsen Norman Group：Visual Design Principles](https://www.nngroup.com/articles/principles-visual-design/)：尺度、层级、平衡、对比与 Gestalt 分组。
- [Carbon Design System：2x Grid](https://carbondesignsystem.com/elements/2x-grid/overview/)：关键线、栏、盒、字体和插画共享几何基础。
- [GOV.UK Design System：Layout](https://design-system.service.gov.uk/styles/layout/)：栏宽、行长、响应式版式与内容优先。
- [GOV.UK Design System：Spacing](https://design-system.service.gov.uk/styles/spacing/)：有限间距尺度如何建立一致节奏。
- [GOV.UK Design System：Type Scale](https://design-system.service.gov.uk/styles/type-scale/)：字号与行距共同形成可扫描的垂直节奏。
- [Apple Human Interface Guidelines：Typography](https://developer.apple.com/design/human-interface-guidelines/typography)：字号、字重、颜色与字体数量对层级和可读性的影响。
- [Adobe：Typography Guide](https://www.adobe.com/creativecloud/design/discover/typography.html)：字偶距、字距、行距、层级、对齐、留白和基线网格。
- [Adobe：Typesetting](https://www.adobe.com/creativecloud/design/discover/typesetting.html)：字体、层级、间距、内边距与字距的排字基础。
- [Adobe InDesign：Baseline Grid](https://helpx.adobe.com/indesign/using/aligning-text.html)：跨栏与跨页文字的共同基线和视觉节奏。
- [Adobe InDesign：Optical Margin Alignment](https://helpx.adobe.com/in/indesign/using/formatting-paragraphs.html)：悬挂标点与段落边缘的光学修正。

### 中文、日文与无障碍

- [W3C：中文排版需求](https://www.w3.org/International/clreq/)：方形字框、横直排、标点、行首行尾禁则与中西混排。
- [W3C：日文排版需求](https://www.w3.org/TR/jlreq/)：横排、直排、基本版面、标点与日文组版规则。
- [Adobe InDesign：CJK Composition](https://helpx.adobe.com/in/indesign/using/composing-cjk-characters.html)：中文、日文、西文与标点的间距和换行控制。
- [W3C：WCAG Contrast Minimum](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html)：普通文字 4.5:1、大字号文字 3:1 的最低对比参考。
- [Apple Human Interface Guidelines：Color](https://developer.apple.com/design/Human-Interface-Guidelines/color)：颜色的语义一致性、文化语境、色彩空间和非单一色彩编码。

### 品牌、系列与实际输出

- [Pentagram：MoMA Identity](https://www.pentagram.com/work/moma)：单一主图、戏剧裁切、字体与图像一致处理如何形成可延展识别。
- [Pentagram：Editorial Identity](https://www.pentagram.com/work/the-new-republic)：刊物名称、标题、正文、封面艺术指导与跨媒介阅读体验。
- [Cooper Hewitt：How Posters Work—Visual Systems](https://www.cooperhewitt.org/wp-content/uploads/2015/02/Final-How-Posters-Work-Release-2-4-15.pdf)：视觉规则如何同时容纳统一与变化。
- [Adobe InDesign：Print Bleed and Slug](https://helpx.adobe.com/indesign/desktop/print/page-set-up-and-printer-marks/print-bleed-and-slug-areas.html)：裁切、出血、印刷标记与输出边界。
- [Adobe InDesign：Color Management for Print](https://helpx.adobe.com/indesign/desktop/print/color-output-and-separations/use-color-management-when-printing.html)：文档与输出设备的 ICC 色彩管理。
- [International Color Consortium](https://www.color.org/)：跨设备、开放且与厂商无关的色彩管理标准。
- [Adobe：Graphics Formats and Resolution](https://helpx.adobe.com/uk/indesign/using/graphics-formats.html)：矢量、位图、有效分辨率和印刷图像使用。
- [Adobe Acrobat：Print-Ready PDF](https://helpx.adobe.com/acrobat/desktop/print-documents/set-up-and-print-pdfs/print-ready.html)：分辨率、字体、色彩与 PDF/X-4 印前检查。
