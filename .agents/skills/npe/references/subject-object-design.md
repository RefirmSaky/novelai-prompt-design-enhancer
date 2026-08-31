# 主体与物件设计：轮廓、结构、功能、尺度与使用痕迹

本模块管理人物之外的可见实体：产品、日常道具、武器、工具、机械、载具、食物、植物、动物、幻想生物与静物组合。它既处理“人物手里的物件”，也处理“物件本身就是主角”的画面。地点和环境证据交给 [场景](scene-design.md)，支撑、前后、遮挡和尺度交给 [空间推理](spatial-reasoning.md)，手怎样接触物件交给 [姿势与手势](pose-gesture-design.md)。

## 一、主体与物件标签池

### 日常携带与个人物件

```text
bag, handbag, shoulder bag, backpack, briefcase, suitcase,
wallet, key, keychain, umbrella, folding umbrella,
book, notebook, letter, envelope, document, newspaper,
pen, pencil, fountain pen, glasses, sunglasses,
watch, wristwatch, pocket watch, compact mirror,
camera, headphones, earphones, smartphone, tablet
```

### 室内物件与家具

```text
chair, armchair, stool, bench, sofa, bed,
table, desk, side table, cabinet, shelf, bookshelf,
lamp, table lamp, floor lamp, mirror, picture frame,
vase, bottle, cup, glass, teapot, tray,
curtain, rug, cushion, clock, telephone
```

### 工具、工作与制作

```text
tools, toolbox, hammer, screwdriver, wrench, pliers,
scissors, paintbrush, palette, sewing needle, thread,
measuring tape, ruler, blueprint, clipboard,
laboratory glassware, microscope, camera, tripod,
musical instrument, guitar, violin, piano, microphone
```

### 武器与防具

```text
weapon, sword, katana, dagger, knife, spear, polearm,
bow (weapon), arrow, firearm, handgun, rifle, shotgun,
shield, armor, helmet, scabbard, sheath, blade,
hilt, guard, grip, trigger, barrel, magazine,
sheathed sword, drawn sword, sharp blade, ornate weapon
```

先锁定类别和可见部件，再写材料、状态和持握。不要只用 `detailed weapon` 期待模型自行设计结构。

### 科技、机械与界面载体

```text
computer, laptop, monitor, keyboard, mouse,
control panel, circuit board, cable, wire, antenna,
robot, android, mechanical arms, prosthetic arm,
machinery, engine, gear, piston, hydraulic cylinder,
drone, hologram, holographic display, transparent screen,
heads-up display, projected display, indicator light
```

### 载具与交通实体

```text
vehicle, car, sports car, race car, taxi, bus, truck,
motorcycle, bicycle, train, subway train, tram,
airplane, helicopter, spacecraft, spaceship,
boat, ship, yacht, sailboat,
wheel, tire, headlight, windshield, cockpit,
open door, open trunk, exhaust, motion blur
```

载具应选择“类别 + 标志比例 + 2–4 个识别部件 + 材料/状态”，而不是平铺所有零件。

### 产品与陈列

```text
product focus, object focus, product shot, still life,
single object, isolated object, collection, arranged objects,
display stand, pedestal, plinth, showcase, packaging,
box, bottle, jar, can, tube, cosmetic bottle,
jewelry, ring, necklace, perfume bottle, shoes,
front view, side view, three-quarter view, top-down view
```

`product shot`、`plinth` 等需以 NovelAI 自动补全确认；不熟悉时保留具体物件、支撑面、视角与光线。

### 食物、饮料与餐具

```text
food, fruit, apple, orange, strawberry, grapes,
bread, cake, pastry, sandwich, noodles, rice,
dessert, ice cream, chocolate, candy,
coffee, tea, juice, cocktail, drink,
plate, bowl, cup, glass, fork, spoon, knife,
steam, condensation, crumbs, sauce, sliced, bitten
```

食物需要形态和新鲜度证据：切面、蒸汽、冷凝、酱汁、碎屑或咬痕中只选真正可见者。

### 植物、自然物与标本

```text
plant, potted plant, flower, bouquet, rose, lily,
leaves, branch, vine, grass, moss, mushroom,
rock, crystal, gemstone, shell, feather,
pressed flower, specimen, terrarium,
withered, blooming, overgrown, dew, droplets
```

### 动物与幻想生物

```text
animal focus, cat, dog, bird, raven, owl, butterfly,
fish, horse, rabbit, fox, wolf, snake,
dragon, monster, creature, familiar,
wings, horns, tail, claws, scales, fur, feathers,
perched, flying, crouching, coiled, snarling, sleeping
```

非人主体仍遵循“身份类别 + 轮廓部件 + 表面 + 姿态 + 视线/朝向”。设计幻想生物时先确定一种主骨架，再加入最多两种异源部件，避免无层级拼兽。

### 材料与表面

```text
metal, steel, brass, gold, silver, glass, crystal,
wood, leather, ceramic, porcelain, plastic, rubber,
paper, fabric, stone, concrete,
matte, glossy, reflective, translucent, transparent,
polished, brushed metal, frosted glass, rough surface,
scratched, worn, chipped, cracked, rusty, dusty, wet
```

### 状态、方向与关系

```text
open, closed, folded, unfolded, broken, intact,
empty, full, overflowing, scattered, stacked, arranged,
floating, hanging, suspended, tilted, overturned,
held object, holding, carrying, presenting, offering,
using, touching, opening, closing, pulling, pushing,
attached, detached, connected, plugged in,
foreground object, background object, partially obscured
```

## 二、物件分级：英雄物件才值得构造

先给物件分级，再决定写多少：

- **英雄物件**（用户指定的主体物、视觉焦点、剧情关键道具）：使用下面的七层构造，值得完整描述。
- **功能性陪衬**（手里的伞、桌上的杯、身上的饰品）：1–2 个标签——品类，至多再加一个属性，到此为止。
- **氛围性存在**（远处招牌、散落杂物）：要么不写，要么并入一句场景短语。

判断标准：它是否改变画面的第一印象？只影响细部的，多写一个词都是浪费。

英雄物件从七层中选择必要项：

```text
class: 它是什么类别
proportion: 高矮、宽窄、厚薄与主次体块
parts: 识别类别所必需的部件
material: 表面怎样响应光
state: 开合、完整、磨损、装填或运动状态
ownership: 属于谁、被谁使用、放在哪里
story mark: 使用、时间或事件留下的少量证据
```

标签顺序：

```text
类别 → 主比例/形状 → 核心部件 → 材料 → 状态 → 痕迹 → 动作/归属
```

示例：

```text
katana, long narrow blade, black scabbard, silver guard,
brushed metal, red tassel, sheathed sword, holding katana
```

```text
perfume bottle, tall rectangular bottle, faceted glass stopper,
transparent glass, amber liquid, condensation, on marble pedestal
```

## 三、先靠轮廓识别，再靠细节说服

一个物件缩小成黑影时仍应能看出类别。先找：

- 最显著的长宽比。
- 一个不可替代的突出、缺口或连接方式。
- 主体块和次级块的尺寸差。
- 与手、身体或支撑面的尺度关系。

可用标签：

```text
clear silhouette, distinctive shape, elongated shape,
compact shape, rounded body, angular body,
large main body, small attached parts,
asymmetrical design, geometric design, organic design
```

不要用十个装饰词补救一个不可辨识的大轮廓。

## 四、功能决定构造和姿态

“它能做什么”必须在部件和动作中得到响应：

| 功能 | 构造证据 | 动作证据 |
|---|---|---|
| 切割 | 刃、护手、握柄 | 手握握柄、刃朝外、腕肩受力 |
| 容纳 | 开口、盖、把手、透明液位 | opening、pouring、carrying |
| 照明 | 发光面、灯罩、电源或支架 | 邻近受光、投影、反射 |
| 运输 | 轮/翼/船体、驾驶位、门 | 行驶方向、尾流、乘坐尺度 |
| 观察 | 镜片、取景器、目镜 | 靠近眼部、视线同轴 |
| 连接 | 插头、铰链、扣、线缆 | attached、plugged in、pulling |

功能不清时少设计花纹，多设计握持面、开口、连接点和支撑。

## 五、尺度锚

物件必须有参照才能显出尺度：

```text
hand scale, human scale, furniture scale,
doorway scale, vehicle scale, monumental scale,
oversized object, miniature object,
tiny figure beside object, object filling the frame
```

产品图可用支座、瓶盖、接缝、标签和可控阴影建立尺度；巨物用人物、门窗、道路或空气透视；微缩物用手指、硬币、布纹或颗粒作参照。

## 六、持物与接触

物件归属需要同时满足：

```text
owner + contact point + load direction + object orientation + gaze response
```

示例：

```text
holding umbrella, one hand on handle, umbrella over shoulder,
tilted umbrella, rain, looking forward
```

```text
two-handed grip, holding rifle, stock against shoulder,
barrel pointing upward, focused gaze
```

手部具体姿势在 [姿势与手势](pose-gesture-design.md) 选择；遮挡、接触和重心在 [空间推理](spatial-reasoning.md) 检查。物件不能穿过手掌，重物不能悬在松弛指尖，长物件方向不能与手臂完全无关。

## 七、静物组合

静物不是物品清单。先选一种组织逻辑：

```text
collection by function
family by material or color
ritual sequence
before-and-after evidence
one hero object with supporting objects
```

再用大中小与重叠建立层级：

```text
still life, one hero object, arranged objects,
large-medium-small objects, overlapping objects,
triangular composition, negative space,
object focus, controlled reflections
```

同尺寸、同间距、同角度的多物件会像目录；除非用户明确要网格陈列，否则改变高度、前后和朝向，并保留一个安静区。

## 八、产品与机械的审美轴

每次选择一个主形态轴和一个材料轴：

```text
形态：rounded / angular / faceted / streamlined / skeletal / monolithic
密度：minimal / layered / exposed mechanism / ornamented
材料：matte / glossy / translucent / reflective / weathered
语境：luxury / utilitarian / playful / clinical / archival / futuristic
```

其余决策服从这两条主轴。例如“圆润 + 半透明”的产品可用柔和渐变和扩散高光；“骨架化 + 做旧金属”的机械需要可读连接、硬边和局部磨损，而不是均匀锈迹。

## 九、物件与特效

特效必须附着于物件的功能或材料：

```text
blade → glint / sparks / light trail
glass → refraction / caustics / condensation
engine → exhaust / heat haze / vibration
screen → screen glow / scanlines / hologram
food → steam / melting / crumbs / condensation
plant → dew / drifting pollen / falling petals
```

具体效果从 [特殊效果](effects-design.md) 选择，并定义来源、方向、深度、交互和衰减。不要给每个部件各配一种发光色。

## 十、输出原型

### 奢华产品主视觉

```text
no humans, perfume bottle, product focus,
tall faceted glass bottle, crystal stopper, amber liquid,
on marble pedestal, three-quarter view, close-up,
large softbox reflection, controlled highlights,
black and amber, limited palette, deep shadows,
luxury advertisement, clean layout, negative space
```

### 机械英雄物件

```text
no humans, mechanical sword, object focus,
angular silhouette, exposed mechanism, segmented blade,
brushed metal, black grip, red indicator light,
diagonal composition, from below, dark background,
hard rim lighting, sparks, subtle smoke,
anime artwork, clean lineart, cel shading
```

### 编辑静物

```text
no humans, still life, handbag, sunglasses, perfume bottle,
arranged objects, overlapping objects, triangular composition,
top-down view, geometric shadows, color block background,
black ivory and red, limited palette, fashion editorial,
flat design, clean lines, controlled reflections
```

### 生物主角

```text
no humans, raven, animal focus, perched,
black feathers, spread wings, clear silhouette,
foreground branch, low-angle view, misty forest,
backlighting, rim lighting, drifting feathers,
monochrome, silver accent, atmospheric perspective
```

## 十一、冲突与检查

- 主体类别能否仅凭轮廓读出？
- 关键部件是否真的支持它的功能？
- 材料是否有不同的高光、边缘和纹理反应？
- 状态标签是否相容，如 `open/closed`、`intact/broken`？
- 当前景别能否看清所写微部件？
- 物件尺寸是否有参照？是否接触支撑面？
- 持物的手、重量、方向和视线是否一致？
- 磨损是否集中在会接触、摩擦或暴露的位置？
- 多物件是否有主次、重叠和安静区？
- 特效是否附着于来源，而不是浮在画面上？

## 十二、资料依据

- [Danbooru：Tag Groups](https://danbooru.donmai.us/wiki_pages/tag_groups)：物件、食物、科技、武器、乐器、载具、植物与生物的标签导航体系。
- [Danbooru：Holding Tags](https://danbooru.donmai.us/wiki_pages/tag_group%3Aholding_tags)：人物持有服装、容器、电子设备、食物、工具、武器等物件的关系标签。
- [Danbooru：Technology](https://danbooru.donmai.us/wiki_pages/tag_group%3Atechnology)：机器人、机械、电脑、界面、通信、载具、部件和工具的分类。
- [Danbooru：Food Tags](https://danbooru.donmai.us/wiki_pages/tag_group%3Afood_tags)：食材、成品、饮料、容器、餐具、动作与环境的分类。
- [Google Design：From Minimal to Meaningful](https://design.google/library/minimal-meaningful)：形状、颜色、动作与层级共同建立可辨识的设计表达。
- [Pixar RenderMan：Stylization at Pixar](https://renderman.pixar.com/stories/stylization-at-pixar)：用抽象形状、轮廓、材料和布景服务主体身份与叙事。
