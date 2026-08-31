# 负面质量 Tag：每次必选并独立输出 UC

本模块是 NPE 的**强制收尾模块**。lite、npe、npeX 每次生成成品前都必须在正面质量模块之后完整读取，并输出一个非空 `UC:`。UC 只放希望模型避开的英文 tag 或短原子词组，与正向 Prompt 分开；不得写“使用当前预设”“无需补充”或空白占位。

负面质量的目标是压制最可能破坏当前蓝图的结果，不是列举所有坏事。官方 UC 预设可以与自定义 UC 组合，但 Heavy 等长预设会排除 `film grain`、`halftone`、`screentone`、`negative space` 等可能正是作品需要的内容，因此本模块始终按当前任务选择。

## 一、每次固定完成两层选择

```text
4–6 个通用质量底线
+ 0–4 个当前任务的高风险排除
= 4–10 个负面质量 tag
```

通用底线每次必有；专项排除只在风险真实存在时加入。最终 UC 至少一行、最多按类别拆成四行，不复制官方 Heavy 长串。

## 二、通用质量底线

每次从下列选择 4–6 个，优先保留官方 V5 UC 预设中稳定出现的词：

```text
lowres, artistic error, worst quality, bad quality,
very displeasing, jpeg artifacts, unfinished, blurry
```

默认紧凑组合：

```text
lowres, artistic error, worst quality, bad quality, very displeasing, jpeg artifacts
```

若用户已有稳定 UC 或明确使用某个官方预设，仍输出自定义 UC，但删除与已知预设完全重复的低价值项，把空间留给任务专项风险。

## 三、专项风险词库

### 人物、脸、手与属性

```text
bad anatomy, bad hands, extra fingers, missing fingers,
fewer digits, extra digits, malformed hands,
mismatched pupils, asymmetric eyes, deformed face,
fused limbs, extra limbs, missing limbs
```

无人物图不加人体排除。手、脚或眼睛不在当前景别中可见时，不为它们占用 UC。

### 人数、归属与重复主体

```text
extra characters, duplicate, cloned face, cloned body,
fused bodies, merged limbs, attribute leakage,
duplicate object, extra object
```

默认单人且画面常冒出路人时才加 `extra characters`。多人图不要用泛化人数排除；改用 Character UC 针对串色、串衣、错持物。

### 构图、裁切、空间与物件

```text
multiple views, accidental collage, unintended crop,
cut-off head, cut-off hands, cut-off feet,
distorted perspective, impossible perspective,
floating object, fused objects, malformed object,
inconsistent geometry, broken reflection
```

漫画、分镜、设定表或拼贴任务不得排除 `multiple views` 或 `collage`。允许戏剧裁切时不排除 crop；全身、产品或几何物件任务才加强相应结构风险。

### 色彩、光影与特效

```text
flat lighting, inconsistent lighting, multiple light sources,
overexposed, underexposed, blown highlights, muddy colors,
color banding, uncontrolled bloom, random particles,
floating effects, inconsistent reflections
```

只有与当前光源剧本冲突时加入。用户明确要平光、高调、低调、多光源舞台或实验色彩时删除相应排除。

### 媒介、压缩与污染

```text
scan artifacts, chromatic aberration, dithering,
halftone, screentone, film grain, white haze,
sepia, watermark, too many watermarks,
logo, signature, username, text
```

这些绝不能成为固定底线：印刷、胶片、复印、漫画、故障艺术、品牌或文字任务可能主动需要它们。只有当前蓝图明确不要时才选。

### 平面设计与准确文字

```text
illegible text, misspelled text, garbled text,
warped typography, inconsistent font, broken layout,
misaligned text, accidental logo, random letters
```

用户需要文字时禁止加入泛化 `text`；使用具体错误排除。用户完全不要文字时可加入 `text, logo, signature, username`，但先检查是否已有 `no text` 或自动 Quality Tags。

## 四、审美保护清单

加入 UC 前逐项反问：它会不会把用户要的美学也一起抹掉？以下词只有明确不要时才允许出现：

```text
negative space, simple background, flat lighting,
monochrome, greyscale, sketch, rough texture,
film grain, halftone, screentone, dithering,
chromatic aberration, blurry background, glowing eyes,
text, logo, multiple views
```

若正向 Prompt 中存在某概念或它是媒介、构图、文字、特效的必要结果，UC 中不得出现它的同义词。

## 五、多人 Character UC

Base UC 只放全局质量、空间和画面污染。只有发生属性串线风险时增加独立角色 UC：

#### Character 1 UC

```text
<不属于角色 1 的发色、服装、物件或动作>,
```

#### Character 2 UC

```text
<不属于角色 2 的发色、服装、物件或动作>,
```

不要在每个角色 UC 重复整套通用底线。

## 六、固定输出

UC 按存在的类别逐行，类别顺序与正向 Prompt 保持一致；实际成品不输出分类名：

```text
<通用质量底线>,

<人物/人数风险；有时才出现>,

<构图/空间/物件风险；有时才出现>,

<色光/特效/媒介/文字风险；有时才出现>,
```

实际交付时 `UC` 使用独立 Markdown `text` 围栏代码块。每个非空类别是一个 Tag 模块，占一行；模块之间恰好空一行，行内逗号分隔，最后一个负面 tag 后也保留英文逗号。UC 与 Prompt 使用不同标题和不同代码块，不把负面 tag 写进正向质量行。

## 七、组合示例

```text
单人全身：
lowres, artistic error, worst quality, bad quality, very displeasing, jpeg artifacts,

bad anatomy, bad hands, extra fingers, fused limbs,

cut-off feet, unintended crop,

无人物电影场景：
lowres, artistic error, worst quality, bad quality, very displeasing, jpeg artifacts,

distorted perspective, malformed object, inconsistent lighting,

含准确文字的海报：
lowres, artistic error, worst quality, bad quality, very displeasing, jpeg artifacts,

illegible text, misspelled text, garbled text, warped typography, broken layout,
```

## 八、最后检查

- 是否实际输出了非空 UC，而不是预设说明？
- 是否包含 4–6 个通用质量底线？
- 专项项是否只针对当前最可能失败的 0–4 个风险？
- 是否误伤正向 Prompt 中的文字、颗粒、留白、模糊、漫画或其他审美？
- 多人属性风险是否放入对应 Character UC，而非全局压制？
- 是否保持逐类分段、模块间空一行，并用独立 Markdown 代码块与 Prompt 完全分开？每个非空 Tag 模块是否以英文逗号结尾？

## 九、官方依据

- [NovelAI：Undesired Content](https://docs.novelai.net/en/image/undesiredcontent/)：UC 可列出希望模型避开的内容，并可与官方预设组合；官方 V5 Light、Heavy、Human Focus 提供质量与人体排除基线。
- [NovelAI：Quality Tags](https://docs.novelai.net/en/image/qualitytags/)：自动质量标签包含 `no text`，文字任务需检查冲突。
- [NovelAI：Tagging](https://docs.novelai.net/en/image/tags/)：已知标签和正确逗号分隔能提供更稳定控制。
