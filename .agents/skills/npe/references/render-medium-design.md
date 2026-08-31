# 表现媒介与渲染：线、色、材质、印刷和成像气质

本模块维护不依赖画师姓名的表现语言。它决定画面怎样被“做出来”：线条是否存在、颜色如何铺设、体积怎样建模、表面有什么纹理、最终像插画、印刷品、摄影还是三维渲染。

## 一、媒介与渲染标签池

### 动画与数字插画

```text
anime artwork, illustration, digital illustration,
anime coloring, flat color, cel shading,
soft shading, smooth shading, gradient shading,
clean coloring, colored lineart, depthness,
visual novel art, visual novel cg, cover art
```

### 线稿与墨线

```text
lineart, clean lineart, colored lineart, no lineart,
outline, clean lines, crisp lines, thin lines,
thick lines, varied line weight, contour lines,
ink (medium), pen (medium), graphite (medium),
crosshatching, linear hatching, stippling
```

### 绘画媒介

```text
watercolor (medium), watercolor effect,
watercolor pencil (medium), copics (medium),
marker (medium), pastel (medium), gouache (medium),
oil painting (medium), acrylic paint (medium),
painterly, impasto, brush strokes, textured painting
```

部分媒介短语需以 NovelAI 自动补全为准。官方已明确示例包括 `watercolor (medium)`, `ink (medium)`, `pen (medium)`, `copics (medium)`, `graphite (medium)`, `watercolor pencil (medium)` 和 `spot color (medium)`。

### 平面、矢量与版画

```text
flat design, vector art, vector trace, superflat,
silkscreen, screen print, risograph, linocut,
woodcut, printmaking, poster (medium),
spot color (medium), limited colors,
halftone, ben-day dots, screentone, dithering,
newsprint, offset print texture, misregistration
```

### 拼贴与材料表面

```text
collage, photomontage, paper cutout, torn paper,
paper texture, newsprint background, photocopy,
rough texture, distressed texture, fabric texture,
film grain, dust, scratches, crease, scan artifacts,
glitch art, scanlines, chromatic aberration
```

`scan artifacts` 通常是质量缺陷；只有档案、复印、旧印刷或故障美学明确需要时才正向使用。

### 摄影与镜头成像

```text
photo (medium), fake photograph, photorealistic,
depth of field, shallow depth of field, bokeh,
soft focus, motion blur, lens flare,
film grain, high dynamic range, vignetting,
wide-angle lens, telephoto lens, fisheye
```

### 三维与材质渲染

```text
3d (medium), 3d, low poly, realistic,
subsurface scattering, reflective surface,
metallic, glossy, matte, translucent,
transparent, refraction, caustics,
ambient occlusion, volumetric lighting
```

### 边缘与完成气质

```text
clean silhouette, sharp edges, soft edges,
crisp shadow shapes, controlled highlights,
color separation, high contrast, soft gradients,
hard-edged shadows, detailed texture,
minimal texture, polished illustration
```

## 二、五层表现模型

每张图依次选择：

```text
成品语境 → 主媒介 → 线条模型 → 着色/体积模型 → 表面与后期
```

示例：

```text
magazine cover → anime artwork → clean lineart → flat color, cel shading → subtle print texture
artbook illustration → watercolor → soft pencil line → pale washes → paper texture
technical poster → vector art → no lineart → color blocking → halftone accent
cinematic scene → digital illustration → selective edges → painterly shading → film grain
```

不要把所有媒介写在一起。`watercolor, vector art, thick oil impasto, photorealistic 3d` 没有主次时只会稀释风格。

## 三、线条模型

### 线主导

```text
clean lineart, varied line weight, crisp lines,
flat color, cel shading, minimal texture
```

适合动画、角色设计、平面海报和需要清晰服装结构的图。

### 边缘主导、无线稿

```text
no lineart, hard-edged color shapes,
color separation, silhouette, flat design
```

适合图形化、剪纸、矢量和色块主导。

### 失边与绘画性

```text
painterly, visible brush strokes, soft edges,
lost edges, textured painting, atmospheric perspective
```

适合电影场景和柔和肖像。焦点仍需至少一处最清楚边缘。

## 四、着色与体积

| 模式 | 体积方法 | 适合 | 冲突 |
|---|---|---|---|
| 平涂 | 大色块、少渐变 | 海报、动画、图标 | 过多材质微表面 |
| 赛璐璐 | 1–3 层硬阴影 | 动态人物、服装结构 | 全图柔焦 |
| 柔和渐变 | 软明暗和局部边缘 | 肖像、梦境 | 过多粗黑线 |
| 绘画 | 色温、笔触、失边塑形 | 场景、氛围 | 机械式均匀细节 |
| 摄影式 | 镜头、景深、反射、噪点 | 都市、写实场景 | 强平面色块等权 |
| 三维式 | 材质参数、体积光、反射 | 机械、产品、建筑 | 无因果手绘纹理 |

选择一个主着色模型。可用一个次模型增加局部反差，例如“平涂人物 + 柔和背景渐变”。

## 五、材料响应

标签顺序：

```text
材料 → 表面状态 → 光响应 → 使用痕迹
```

### 织物

```text
matte wool, fabric texture, soft folds, absorbed light
silk, smooth fabric, soft highlights, flowing fabric
chiffon, sheer fabric, translucent, delicate folds
leather, glossy leather, hard folds, edge highlights
```

### 金属与珠宝

```text
metal, reflective metal, sharp highlights, dark reflections,
gold accents, silver accents, polished metal,
ornate jewelry, gemstone, glint, sparkle
```

金属不是黄色或灰色平涂；至少有暗反射、亮边或环境色之一。

### 玻璃与透明层

```text
glass, transparent, refraction, reflections,
window reflection, caustics, edge highlights,
translucent fabric, overlapping colors
```

### 皮肤与头发

```text
soft skin shading, subtle skin texture,
subsurface scattering, controlled highlights,
detailed hair, hair strands, glossy hair,
rim-lit hair, flowing hair
```

不把皮肤、头发、布、皮革和金属全部用同一高光宽度处理。

## 六、印刷与故障美学

### 干净编辑印刷

```text
editorial design, clean print, precise alignment,
sharp typography, limited colors, paper texture,
subtle film grain
```

### 丝网与套色

```text
screen print, spot color, limited palette,
halftone, bold shapes, slight misregistration,
ink texture, paper texture
```

### 复印与刊物

```text
photocopy, high contrast, black and white,
rough texture, toner grain, scanlines,
torn paper, collage, distressed typography
```

### 数字故障

```text
glitch, chromatic aberration, scanlines,
pixel sorting, compression artifacts, color channel offset,
distortion, digital noise
```

粗糙风格有自己的完成度：对齐、噪点尺度、损伤位置和可读层级仍应受控。不要用 `clean lines` 抹掉故意的错位和颗粒。

## 七、时代与媒介语境

```text
1920s (style), 1930s (style), 1940s (style),
1950s (style), 1960s (style), 1970s (style),
1980s (style), 1990s (style), 2000s (style),
retro, faux retro artstyle, retrofuturism,
art deco, art nouveau, minimalism, superflat,
pixel art, ligne claire, ukiyo-e, sumi-e
```

时代标签会改变字体、色彩、材料和构图预期。只写年份而其他元素完全现代，会得到表面滤镜；至少让字体、印刷、服装或产品形态响应一个。

## 八、与质量强化分工

- 表现模块决定“采用什么视觉语言”。
- 质量模块决定“这个语言的边缘、焦点、材料和结构完成得是否清楚”。
- `clean lineart` 可以同时是表现与质量标签，但只在 Prompt 出现一次。
- `high complexity` 不能把极简、矢量、丝网或留白海报误推向碎细节。
- 故意粗糙时强化 `controlled texture, clear hierarchy, readable silhouette`，不强制 `clean lines`。

## 九、输出原型

### 高级动画封面

```text
anime artwork, clean lineart, varied line weight,
flat color, cel shading, crisp shadow shapes,
color separation, subtle print texture
```

### 绘画电影场景

```text
digital illustration, painterly, soft edges,
visible brush strokes, atmospheric perspective,
controlled highlights, subtle film grain
```

### 图形丝网海报

```text
flat design, vector art, no lineart,
screen print, spot color, halftone,
slight misregistration, paper texture
```

### 柔和水彩肖像

```text
watercolor (medium), delicate lineart,
pale colors, soft shading, color bleed,
paper texture, minimal hard edges
```

## 十、冲突检查

- 主媒介是否唯一？
- 线条模型和着色模型是否相容？
- 材料高光、褶皱和透明度是否不同？
- 后期效果是否服务媒介，而不是掩盖结构？
- 时代标签是否至少影响字体、服装、颜色或印刷之一？
- 质量强化是否尊重故意粗糙、平面或低复杂度？
- 是否完全由视觉属性构成，没有画师姓名？

## 十一、资料依据

- [NovelAI：Image Generation Basics](https://docs.novelai.net/en/image/basics/)：官方媒介标签示例与风格/景别的作用。
- [NovelAI：Art Styles](https://docs.novelai.net/en/image/tutorial-artstyles/)：颜色、线条、效果和多种表现标签的官方示例。
- [Danbooru：Image Composition](https://danbooru.donmai.us/wiki_pages/tag_group%3Aimage_composition)：格式、媒介、线稿、印刷、纹理和成像技法标签。
- [Danbooru：Visual Aesthetic](https://danbooru.donmai.us/wiki_pages/tag_group%3Avisual_aesthetic)：视觉流派、时代与美学标签组。
- [Pixar RenderMan：Stylization at Pixar](https://renderman.pixar.com/stories/stylization-at-pixar)：形状抽象、线条、材料和渲染共同服务叙事风格。
