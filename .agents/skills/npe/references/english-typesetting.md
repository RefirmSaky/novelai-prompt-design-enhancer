# 英文排版：拉丁字母的声音、间距与阅读节奏

英文排版模块提供英文文字与字体气质标签，并保存真正排版时的判断知识。图像 Prompt 默认用标签描述字体、层级和位置；只有无法标签化的精确遮挡才写短句。

当作品包含英文标题、英文正文、海报信息、杂志版式、品牌名称、歌词、引文、数字信息或中英混排时读取本文件。平面设计的整体关系仍读 [平面设计](graphic-design.md)；漫画对白的格子、气泡、说话者与阅读顺序由 [顺序视觉与漫画](sequential-comic-design.md) 处理。

## 英文排版标签池

### 基础文字

```text
text, english text, typography, title, subtitle,
large title, small text, fine print, readable text,
uppercase text, lowercase text, vertical text,
text overlay, text behind person, typographic composition
```

### 字体气质

```text
serif, display serif, sans-serif, geometric sans-serif,
humanist sans-serif, condensed type, extended type,
bold type, light type, italic type, slab serif,
monospace, blackletter, script, handwritten text,
editorial typography, modern typography, classic typography
```

### 层级与空间

```text
bold typography, large typography, oversized text,
small secondary text, visual hierarchy, clean layout,
grid layout, aligned text, centered text, left-aligned text,
wide margins, negative space, balanced spacing,
tight spacing, wide letter spacing, line spacing
```

### 图形化动作

```text
cropped text, repeated text, overlapping text,
text behind person, text in foreground, diagonal text,
curved text, distorted text, stretched text,
typographic pattern, text as image, letterforms,
large initial, drop cap, numbers, date, caption
```

### 写法

```text
magazine cover, editorial design, bold typography, english text,
large condensed uppercase title, small secondary text,
clean layout, visual hierarchy, negative space

Text: AFTERIMAGE
```

真实字距、断词与标点知识用于选择标签和检查成品，不把 `x-height`、`kerning` 等术语无目的塞进图像 Prompt。

## 一、先保住文字的意思

- 用户指定的拼写、标点、大小写、数字和换行是内容边界；除非用户允许编辑，不要为了视觉效果擅自改写。
- 先确认使用美式还是英式传统，并遵循同一套 house style。两者都可成立，混用才显得无意识。
- 不认识的专名、品牌写法、缩写和作品标题先核对，不用“看起来更像英文”的方式猜。
- 文字越重要，越需要同时检查“读起来是否正确”和“看起来是否成立”。
- 准确长文不适合交给图像模型生成；图像生成只承担短标题或少量信息，正文应由后期真实排版完成。

## 二、先看字形骨架，再谈字体类别

选择英文造型时观察：

- **x-height**：小写主体高度较大时，小字号更显大、更清楚，也更紧凑；较小时更优雅、空气更多，但阅读尺寸需要放大。
- **cap height**：决定全大写标题的实际视觉高度，以及它与图像边缘的关系。
- **width**：窄体能制造纵向力量和信息压缩；宽体更稳定、更具横向占有感。
- **stroke contrast**：粗细反差大时更戏剧、精致，对尺寸和输出要求也更敏感；低反差更坚实直接。
- **counter**：字母内部空间决定小尺寸是否堵塞，也影响整行灰度。
- **aperture**：开口大小影响 `c`、`e`、`s` 等字母的辨认，尤其在小字、反白或低对比时。
- **terminal 与 serif**：末端形状会改变语气、方向和词形纹理，不只是“有无衬线”。
- **stress 与 curve**：弧线重心可以显得书写、人文，也可以显得机械、几何。

不要只根据字体分类词选择。两种无衬线字体可能气质完全相反；同一字族的宽度、字重和光学尺寸也能建立完整层级。

## 三、让每种文字只扮演一个角色

### Display 展示文字

标题、名称、大数字和短句。它可以被裁切、压缩、放大、重复、沿图像轮廓行动，甚至部分先作为形状被看见。但至少保留一个清楚可读的主版本。

### Reading 阅读文字

正文、导语、长引文和说明。重点是稳定词形、适当行长、舒服行距与一致段落节奏。字体性格应在阅读中慢慢显现，不应让每个词都成为图形事件。

### Information 信息文字

日期、地点、页码、价格、署名、坐标和图注。小而不弱，靠足够字重、明暗对比、固定位置和分组保持可扫描。

同一个字族可以通过字号、字重、宽度、大小写和位置承担三种角色。若使用第二字族，应带来明确对照，而不是只制造“丰富”。

## 四、行长、行距与段落灰度

### 行长 measure

- 连续正文的栏宽应让眼睛容易找到下一行。作为常用起点，让每行不超过约 75 个英文字符；字体、字号、媒介和阅读距离会改变最佳值。
- 行太长时，先缩窄文本栏，而不是只增大行距。
- 行很短时，避免频繁断词、碎裂右边缘和过度两端对齐；可减少字号、换用稍窄字形或改为左齐。
- 海报短句不受正文行长约束，但每行的语义断点应自然。

### 行距 leading

- 行距取决于 x-height、字宽、笔画密度、行长和背景，而不是固定比例。
- 大 x-height、长行、粗重字体或复杂背景通常需要更多行间分离。
- 全大写短标题可以紧凑；三行以上的阅读文字需要让升部、降部和行间空气清楚。
- 行距太小会让不同文字行粘成纹理；太大则让每行失去段落连续性。

### 段落

- 使用段前后间距或首行缩进建立段落，通常不必两者同时强烈使用。
- 段落之间的距离应大于普通行距的微差，又不应大到让内容误分成章节。
- 标题与其后正文的距离通常小于标题与前一内容的距离，使归属自然。
- 保持一套垂直节奏：字号和间距可以变化，但应彼此存在倍数、重复或明显关系。

WCAG 1.4.12 中的 1.5 倍行高、0.12em 字距等数值是“用户覆盖这些间距后内容不能丢失”的适应性测试，不是要求所有作品默认使用这些数值。

## 五、kerning、tracking 与 word spacing

三者不能混为一谈：

- **Kerning** 调整某一对字母之间的空间，例如斜边与圆形相遇时形成的空洞。
- **Tracking** 同时放松或收紧一段文字的整体字距。
- **Word spacing** 调整词与词之间的空白，决定英文行的呼吸和两端对齐质量。

### 字偶距

- 正文字体先相信字体内置 metrics kerning；不同字体或不同字号混排时可尝试 optical kerning，再用眼睛检查。
- 超大标题必须逐对看空间，不只看软件数值。检查 `AV`、`WA`、`To` 等容易出现三角空洞的组合，也检查圆字母与直笔画。
- 判断的是“空间面积是否均衡”，不是字母边框距离是否完全相等。
- 标题最终以实际尺寸检查；缩略图中成立的字距，放大后可能松散。

### 整体字距

- 全大写标题通常可以略微增加 tracking，使独立字母轮廓更清楚；粗重、窄体或紧迫标题也可以有意收紧。
- 小写正文依靠词形阅读，通常不应为了“高级感”大幅拉开字距。
- 反白小字、细字和低质量印刷可能需要略松，但先保证字重和尺寸足够。
- 若字母开始彼此失去成词关系，tracking 已经过宽。

### 词距

- 正文词距应明显大于字距，却不能形成白色洞穴。
- 两端对齐首先会改变词距；词距变化过大时，应调整栏宽、断词或文字，而不是接受河流。
- 不用多个普通空格手工定位文字；位置关系应由制表、网格、样式或独立文本框完成。

## 六、对齐、rag 与两端对齐

### 左齐右松

英文正文最自然稳妥。左边提供共同入口，右边的 rag 形成节奏。好的 rag 有大小变化但不过度锯齿，不连续形成相同长度，也不留下单个短词孤悬。

### 居中

适合短标题、邀请、仪式性文字和少量诗性内容。每一行都没有共同左入口，长段会降低阅读速度。手动断行要遵守语义，不做无意义的装饰轮廓。

### 右齐左松

可以制造边缘张力、与右侧图像或书脊关系，但不适合长段。确保观众知道从哪里开始下一行。

### 两端对齐

适合编辑、书籍和制度化版式，但需要真正的排字控制：

- 先给文字足够栏宽。
- 使用与语言匹配的断词词典。
- 控制词距范围，避免明显白洞和纵向 rivers。
- 必要时微调 tracking；避免可见地压扁或拉宽字形。
- 单词独占一行时不要把它拉满。
- 最后一行通常保持自然对齐。

若做不到这些，宁可使用左齐右松。整齐的左右边缘不值得用破碎词距交换。

## 七、断词与换行

- 英文通常在词间换行；断词用于改善窄栏、两端对齐和段落灰度，不是必然开启。
- 自动断词必须知道内容语言，因为不同语言的音节和拼写规则不同。
- 标题、人名、品牌名、网址、短栏的首尾行通常避免断词。
- 使用 discretionary hyphen 指定可接受断点；它只在换行发生时显示。
- 原文本来就含有的连字符不是“可见与否由换行决定”的软断词符。
- 避免多行连续以连字符结束，也避免在跨页、跨栏或重要转折处留下半个词。
- 不为填满一行而破坏词义。若断点看起来滑稽、歧义或像另一个词，换行或改写。
- 短标题的换行按语义单元：冠词、介词、姓名组成和固定短语尽量不被孤立。

## 八、大小写、小型大写与强调

### Sentence case

最接近日常阅读，适合说明、当代标题和友好语气。大小写轮廓变化让词形易认。

### Title Case

更正式、编辑化，但具体哪些词大写取决于选定的语言与 house style。不要临时混合规则。

### ALL CAPS

形成矩形、纪念碑和声音放大感，适合短标题、标签和导航。它的字形高度趋同，长段阅读更慢；需要重新检查 tracking、行距和小字号重量。

### Small caps

真正的小型大写具有为小尺寸重新设计的笔画重量与比例，适合缩写、章节标记和内文中的低声量强调。不要把普通大写字母机械缩小伪装成 small caps。

### Italic 与 bold

- Italic 改变节奏与语气，适合书名、外语词、引文或轻强调；它不是把正体机械倾斜。
- Bold 提高密度与扫描速度，适合关键词和层级；连续大段粗体会失去强调。
- 下划线在印刷与海报中通常容易穿过降部并制造界面感，除非它是有意的链接或图形语言。
- 不同时叠加粗体、斜体、全大写、颜色和下划线表达同一个强调。

## 九、连字、数字与 OpenType 细节

### Ligatures

- 标准连字可解决相邻字母碰撞并让正文更顺畅。
- 装饰性连字只在标题或特定气质中使用，不能让单词难以辨认。
- 大 tracking 的全大写标题通常不需要连字；检查软件是否错误保留。

### 数字

- **Lining figures** 高度接近大写字母，适合表格、标题、技术信息和全大写环境。
- **Oldstyle figures** 有升降部，更自然地融入小写正文与文学版式。
- **Tabular figures** 等宽，适合价格表、年份列、统计和任何需要纵向对齐的数字。
- **Proportional figures** 宽度随字形变化，适合普通句子与展示标题。
- 分数、上标、序数和科学记号优先使用字体真实 OpenType 形式，不手工缩小和抬高普通数字。

### 光学尺寸与可变字体

若字体提供 optical size，让正文尺寸与展示尺寸使用相应设计；小字号版本通常更坚实、开口更清楚，超大标题版本可以更精细。可变字体的字重、宽度与光学尺寸可以连续变化，但仍应选少量有意义的停靠点建立层级。

## 十、英文标点也有视觉形状

### 引号与撇号

- 正式排版优先使用方向正确的 typographic quotes：`“ ”` 与 `‘ ’`，不要把直引号 `" '` 当作最终成品。
- Apostrophe 通常使用右单引号形 `’`，包括缩写与省略年份；检查自动智能引号是否误给成开引号。
- 美式与英式引号层级、标点位置传统不同，选择一套并保持一致。

### Hyphen、en dash、em dash

- `-` hyphen 连接复合词或构成词内部关系，不承担数字范围。
- `–` en dash 常用于数字或日期范围；也可表达某些“从……到……”或并列关系。
- `—` em dash 表示插入、转折或中断。美式书刊常紧贴文字，英式出版也常使用两侧留空的 en dash；不要在同一作品中无意识混用。
- 视觉上若读者难以分辨，优先改写清楚，不炫耀细微标点差异。

### 其他标点

- Ellipsis 应使用真正的省略号字符或一致的三点样式，不在同一作品混用。
- Colon、semicolon、question mark 和 exclamation mark 会在行尾制造不同视觉重量，标题断行时需要一起观察。
- 括号、方括号和斜杠不只是语法，也会形成强方向与容器；技术美学中尤其容易被过量使用。
- Ampersand 可以成为展示字形，但正文中是否替代 `and` 取决于名称和 house style。
- 句号后使用一个正常词间空格；打字机时代的双空格不属于当代比例字体的默认排法。

## 十一、孤行、寡行、短末行与 rivers

- **Widow**：段落末行孤零零落到下一栏或下一页。
- **Orphan**：段落首行或短片段被留在上一页/栏底。具体命名传统会有差异，但两类视觉问题都应避免。
- 极短末行会在段落右下制造洞；可轻微编辑、调整栏宽或让整段重新排，而不是只压缩那一行。
- 标题不应与其正文分离，图注不应失去对应图像。
- 两端对齐的多个词距空洞上下连通会形成 river；从正常观看距离检查，不要只在放大状态修字。
- 连续页面中，页顶和页底的文字线要形成稳定节奏，同时允许图片和章节开场有意打破。

## 十二、英文标题怎样成为图形

标题可以通过以下方式进入画面，每张选一个主动作：

- **尺度**：一个词占据整个画幅，其他信息降为注脚。
- **宽度**：极窄或极宽字形回应纵向人物、横向空间或包装折面。
- **裁切**：允许部分字形越出边缘，但保留足以识别的词形。
- **重复**：一个可读主标题加若干作为节奏或空间的重复副本。
- **方向**：沿人物视线、动作、建筑边缘或对角线排布。
- **遮挡**：文字与人物前后穿插，保护脸、手、关键道具和最低可读信息。
- **密度**：标题可以成为黑色块、灰度纹理或留白形状。
- **反差**：极精细标题对抗粗糙图像，或机械字形对抗柔软人物。
- **语义造型**：让压缩、断裂、下坠、消失或扩张与词义发生关系。

不要为了形状把英文随机拆成错误词组。需要分行时，朗读标题，保持意义和语气的停顿。

## 十三、中英混排

- 中文以方形字框和连续密度组织，英文以词形和不等宽字母组织；两者不能只按相同字号对齐。
- 先比较视觉字面：英文 x-height、cap height 与汉字实际字面，调整到看起来同级，而不是数值相同。
- 正文混排通常让英文基线与中文视觉中心协调；标题可有意制造高低差，但要清楚是设计动作。
- 汉字与英文之间保留适度间隔，避免粘连；不要通过给所有英文逐字加空格来模拟汉字节奏。
- 中文标点与英文标点按主要语言和具体语段选择，不在一个句子内来回切换全角/半角逻辑。
- 英文缩写、日期和数字可作为密度较低的节奏单元；使用同一套数字样式维持一致。
- 双语标题先决定谁是主语言。平级双语需要在视觉重量上真正相等；主副语言则通过字号、位置或明度清楚区分。
- 直排中文旁的英文可保持横向作为独立标签，也可旋转成侧排；不可假装英文拥有中文逐字直排的自然阅读方式。

## 十四、为 NovelAI V5 写英文版式

图像模型理解的是视觉关系，不是真正的排版软件。用短标签写标题形状、位置、尺度和图像关系，再在绝对末尾给出实际短文字：

```text
english text, editorial poster, bold typographic composition,
large condensed uppercase title, restrained secondary information,
precise alignment, strong visual hierarchy, clean typography-safe negative space,
left-side typography, tall vertical text block, text behind character,
overlapping elements, unobstructed face, unobstructed hand,
small date line, right-aligned text

Text: AFTERIMAGE
```

- 不要求生成正确长段正文；需要正文时描述为 `small editorial text blocks` 或 `fine-print texture`，但不要把伪文字当作可阅读信息。
- 若必须准确，内容保持短、拼写简单、字号足够大、背景干净。
- 实际文字放在 `Prompt` 绝对末尾的 `Text:` 后；之后不再加 tag 或质量词。
- Quality Tags 可能带入 `no text`，需要文字时检查冲突。
- 排版质量标签可按画面并入 Prompt 末段：`precise letter spacing, clean word shapes, crisp typographic edges, balanced negative space, clear title hierarchy, controlled print texture`。
- 质量强化能改善边缘和层级，不能保证长文本逐字正确；必要时明确建议后期真实排版。

## 十五、最后用眼睛读一遍

- 拼写、大小写、标点和原文是否准确？
- 美式或英式传统是否前后一致？
- 标题分行是否服从语义，而不是只追求矩形？
- 字体的 x-height、字宽、笔画与使用尺寸是否相合？
- 正文行长是否让眼睛容易回到下一行？
- 行距是否既分开文字行，又维持段落整体？
- 字偶距是在平衡空间，还是只追求数值统一？
- tracking 是否仍让字母组成词？
- 右侧 rag 是否自然，两端对齐是否出现 rivers 与白洞？
- 是否有连续断词、孤立短末行、widow、orphan 或标题与正文分离？
- 引号、撇号、hyphen、en dash、em dash 和省略号是否使用正确字符并保持同一传统？
- 数字是否选择了适合正文、表格或标题的样式？
- 中英混排是否按视觉字面而非软件字号协调？
- 图像模型承担的文字是否足够短，且 `Text:` 位于最后？

若英文看起来只是“被放进版式”，让它与图像共享一个边缘、方向、尺度或语义动作；若英文已经太像视觉效果，先把它重新读成语言。

## 十六、专业资料

- [W3C：Latin Script Resources](https://www.w3.org/TR/latn-lreq/)：拉丁文字的换行、断词、行与段落等语言需求索引。
- [W3C：Requirements for Latin Text Layout and Pagination](https://www.w3.org/TR/dpub-latinreq/)：拉丁文字断词、分页及出版排版问题。
- [W3C：CSS Text Module Level 3](https://www.w3.org/TR/css-text-3/)：语言标记、换行、断词、对齐、两端对齐、词距和字距。
- [W3C：Approaches to Line Breaking](https://www.w3.org/International/articles/typography/linebreak.en.html)：不同书写系统与语言的换行、断词差异。
- [GOV.UK Design System：Layout](https://design-system.service.gov.uk/styles/layout/)：英文连续阅读中限制行长与使用栏宽的方法。
- [GOV.UK Design System：Type Scale](https://design-system.service.gov.uk/styles/type-scale/)：字号与行距共同建立垂直节奏和层级。
- [W3C：WCAG Text Spacing](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing)：用户覆盖行距、段距、字距和词距时的适应性要求。
- [W3C：WCAG Images of Text](https://www.w3.org/WAI/WCAG22/Techniques/css/C22.html)：可由真实文字实现时优先保留文字的可调整性。
- [Adobe InDesign：Kerning](https://helpx.adobe.com/indesign/desktop/format-and-style-text/tabs-indents-and-spacing/adjust-kerning.html)：metrics、optical 与手工字偶距的差异。
- [Adobe InDesign：Kerning and Tracking](https://helpx.adobe.com/in/indesign/using/kerning-tracking.html)：字偶距、整体字距及其相对单位。
- [Adobe InDesign：Hyphenation and Word Breaks](https://helpx.adobe.com/indesign/desktop/format-and-style-text/composition-and-text-wrapping/control-hyphenation-and-word-breaks.html)：自动断词、discretionary hyphen 与不可断词控制。
- [Adobe InDesign：Text Composition and Justification](https://helpx.adobe.com/uk/indesign/using/text-composition.html)：词距、字距、字形缩放、断词和两端对齐之间的关系。
- [Adobe：Typography Guide](https://www.adobe.com/creativecloud/design/discover/typography.html)：行长、行距、字偶距、tracking、层级与基线网格。
- [Microsoft OpenType：Specification Overview](https://learn.microsoft.com/en-us/typography/opentype/spec/overview)：kerning、小型大写、连字等字体特性与语言系统。
- [Microsoft OpenType：Registered Features](https://learn.microsoft.com/en-us/typography/opentype/spec/featurelist)：small caps、ligatures、lining/oldstyle 和 tabular/proportional figures 等功能。
- [Chicago Manual of Style：Typographer’s Quotation Marks](https://www.chicagomanualofstyle.org/qanda/data/faq/topics/SpecialCharacters/faq0002.html)：方向引号与撇号的专业排版用法。
- [Chicago Manual of Style：En Dash](https://www.chicagomanualofstyle.org/qanda/data/faq/topics/HyphensEnDashesEmDashes/faq0081.html)：hyphen、en dash 与 em dash 的主要区别和范围用法。
