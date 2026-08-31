# 姿势与手势设计：受力、动作线、接触与表演

本模块集中维护姿势、四肢、手势、运动和多人接触标签。人物模块决定“谁与什么气质”，本模块决定身体怎样在重力、环境、道具和相机中表达它。

## 项目审美在姿势中的执行

姿势服从 [项目审美预设](aesthetic-direction.md)。身体是叙事工具：神态、视线、重心、肩髋、手势、支撑和环境接触共同说明人物此刻在做什么、感到什么。默认排除没有意图的双腿平行、双手贴腿、正中站桩，但不强制每个角色都使用 `contrapposto`、躯干扭转或夸张动作。

按情绪选择身体叙事：

- **安静**：轻微重心偏移、呼吸感肩线、手与物件的细小接触、停顿或回望；
- **力量**：稳定支撑、明确动作线、克制手势与开放轮廓，不必依赖攻击姿势；
- **紧张/速度**：前倾、关节方向、动作交接点和统一次级动态；
- **疲惫/亲密**：身体把重量交给墙、座椅、他人或物件，轮廓收拢；
- **仪式/图标**：正立、对称或居中可以成立，但手势、视线和受力仍必须有目的。

每个主要人物至少有一个可信支撑点和一个有意义的环境或物件接触。头发、布料、雨、烟等次级动态只在重力、动作或气流确实存在时响应，并与主动作线同向或有可解释的延迟。

## 一、姿势标签池

### 基础支撑状态

```text
standing, sitting, kneeling, on one knee, crouching, squatting,
lying, on back, on side, on stomach, reclining,
all fours, seiza, wariza, yokozuwari,
standing on one leg, balancing, arm support, head rest
```

每张只选一个基础状态。`standing, sitting, kneeling` 并列会让下半身失去明确支撑。

### 移动与空中状态

```text
walking, running, crawling, jumping, hopping, pouncing,
midair, falling, floating, flying, landing,
fighting stance, battoujutsu stance, superhero landing,
stretching, handstand, headstand, upside-down
```

移动标签需要方向、支撑变化或衣物响应之一。`midair` 需要起跳、下落或悬浮逻辑，不能与沉重静态站姿等权并列。

### 头部、胸腔与骨盆

```text
head down, head tilt, head back, chin up,
arched back, bent back, bent over, leaning back,
leaning forward, slouching, sway back, twisted torso,
contrapposto, asymmetrical pose, elegant posture,
dynamic pose, action pose, fashion pose
```

原子补充：

```text
weight on one leg, shoulders tilted opposite hips,
chest turned away, pelvis facing forward, compressed torso,
extended torso, c-curve pose, s-curve pose, straight action line
```

### 手臂位置

```text
arm behind back, arms behind back, arm up, arms up,
arm behind head, arms behind head, outstretched arm,
outstretched arms, spread arms, arm at side, arms at sides,
crossed arms, reaching, shrugging, airplane arms,
hand on hip, hands on hips, hand in pocket, hands in pockets,
hand on own chin, hand on own cheek, hand on own head,
hand on headwear, adjusting eyewear
```

### 手型与单手手势

```text
open hand, open hands, spread fingers, clenched hand,
clenched fist, raised fist, fist pump, outstretched hand,
pointing, pointing at viewer, pointing at another,
pointing forward, pointing up, pointing down,
beckoning, reaching, waving, salute, shushing,
thumbs up, thumbs down, v, v over eye,
finger gun, finger heart, ok sign, pinching gesture,
stroking own chin, hat tip, facepalm, stop gesture
```

### 双手手势

```text
own hands clasped, own hands together, interlocked fingers,
steepled fingers, clenched hands, cupping hands,
open hands, heart hands, finger frame, triangle hands,
fist in hand, palm-fist greeting, fidgeting,
double thumbs up, double v, x arms
```

手势越具体，其他手部职责越应减少。`two-handed grip` 不能同时配 `hand in pocket` 或双手心形。

### 腿、膝与脚

```text
legs apart, crossed legs, crossed ankles, standing on one leg,
one knee bent, knee up, knees up, leg up, leg lift,
outstretched leg, spread legs, folded legs, legs up,
knees to chest, tiptoes, uneven footing,
pigeon-toed, plantar flexion, dorsiflexion
```

原子补充：

```text
feet planted apart, front leg bearing weight,
rear heel lifted, one foot on higher step,
free leg relaxed, knees following toe direction
```

### 持物与操作

```text
holding, grabbing, gripping, one-handed, two-handed grip,
holding sword, holding katana, holding sheath, hand on hilt,
drawing sword, holding gun, holding staff, holding umbrella,
holding book, holding phone, holding cup, holding bag,
holding camera, holding microphone, holding flower,
holding bouquet, holding key, holding ticket,
holding behind back, weapon over shoulder
```

物件的类别标签应紧邻动作：`katana, black scabbard, holding katana, two-handed grip`。

### 多人空间与接触

```text
side-by-side, back-to-back, face-to-face, eye contact,
holding hands, locked arms, heads together,
forehead-to-forehead, shoulder-to-shoulder,
hug, arm hug, hug from behind, waist hug,
piggyback, princess carry, fireman's carry,
group hug, circle formation
```

多人接触先确定施受、支撑与遮挡，再使用角色栏动作前缀；只写 `hug` 容易让手臂和身体归属混乱。

### 次级动态

```text
wind, strong wind, flowing hair, hair blowing,
floating hair, flowing fabric, fluttering clothes,
fluttering cape, trailing fabric, dangling ornaments,
motion lines, speed lines, motion blur, afterimage,
flying debris, flying petals, dust trail
```

## 二、姿势的八层构造

按顺序选择，不把八层都写成标签：

```text
意图 → 基础支撑 → 重心 → 主动作线 → 胸腔/骨盆 → 四肢职责 → 手势/接触 → 次级动态
```

例如“从容地拔刀回身”：

```text
standing, contrapposto, weight on one leg,
mid-turn, twisted torso, looking back,
drawing sword, one hand on hilt,
flowing hair, trailing fabric
```

姿势的创造性来自受力与方向关系，而不是把 `dynamic pose` 重复三次。

## 三、动作线 line of action

### C 线

适合保护、俯身、回望、疲惫和单向弯曲：

```text
leaning forward, bent back, head down,
one arm protecting torso, c-curve pose
```

### S 线

适合时装、扭转、舞蹈和优雅不对称：

```text
contrapposto, twisted torso, head tilt,
one knee bent, asymmetrical pose, s-curve pose
```

### I / 直线

适合抵抗、冲刺、仪式和权威：

```text
upright posture, legs apart, squared shoulders,
outstretched arm, straight action line
```

全身只设一条主动作线。武器、头发、披风和背景斜线只能支持、对抗或回环，不能各自成为同强方向。

## 四、受力与平衡

### 静态

- 重心投影落在双脚或单脚支撑区内。
- 单腿承重时，承重侧髋部上升或稳定，肩线常以反向倾斜补偿。
- 坐姿重量必须传给座面；倚靠姿势传给墙、栏杆或手臂。
- 重物使肩、肘、腰髋和支撑面共同改变，不能只改变手指。

### 动态

- 跑、跳、跌落选择运动周期中的一个清楚瞬间：准备、发力、腾空、接触或恢复。
- 有意失衡必须指向下一步；前倾奔跑应有后腿推力或摆臂。
- 速度越快，主动作越简单；复杂手势和多持物会削弱运动可读性。

### 标签块

```text
braced stance, feet planted apart, bent knees,
leaning back, two-handed grip, holding heavy object

running, forward lean, one leg extended back,
opposite arm swing, hair blowing, motion blur
```

`braced stance`、`opposite arm swing` 等属于原子短语；已知姿势标签足够时删去。

## 五、手势是一句视觉动词

手势必须有对象和语气：

| 意图 | 手势标签 | 身体支持 |
|---|---|---|
| 命令 | `pointing forward, outstretched arm` | 下巴抬起、支撑稳定 |
| 邀请 | `beckoning, open hand` | 身体侧开、留出进入空间 |
| 拒绝 | `stop gesture, palm towards viewer` | 上身后撤、肩部防御 |
| 思考 | `stroking own chin, looking away` | 动作收敛、节奏安静 |
| 自信 | `hand on hip, contrapposto` | 胸腔打开、单腿承重 |
| 紧张 | `fidgeting, own hands clasped` | 肩内收、视线避开 |
| 隐秘 | `shushing, finger to lips` | 近景、眼神与观众连接 |
| 互动 | `holding hands, eye contact` | 两人距离和肩线相容 |

手部位于胸腹内部时容易被服装吞没。重要手势移到轮廓外，或用干净背景/明度差分离。

## 六、姿势与相机共同设计

| 相机 | 容易读清 | 应避免 |
|---|---|---|
| 正面平视 | 对称、手势、眼神、权威 | 四肢全部平行、毫无深度 |
| 三分之四 | 胸骨盆扭转、持物、时装轮廓 | 近远手脚无尺寸差 |
| 侧面 | 剪影、跑跳、弯曲动作线 | 双臂重叠、道具贴身 |
| 仰视 | 支撑、腿部透视、威严 | 复杂腿交叉、手遮脸 |
| 俯视 | 地面图形、帽肩手势、脆弱 | 下肢被躯干完全遮挡 |
| 广角近距 | 伸手、踢腿、进入感 | 多个近端肢体同时夸张 |
| 长焦 | 优雅轮廓、层叠人物、编辑感 | 无重叠、无前景导致过平 |

景别决定手势资格：指尖表演需要 portrait/upper body；全身动作优先清楚腿与支撑，不强化微小手指。

## 七、姿势原型

### 冷静时装站姿

```text
standing, contrapposto, weight on one leg,
hand on hip, other hand relaxed, chin up,
looking down at viewer, asymmetrical pose,
wind, flowing fabric
```

### 拔刀瞬间

```text
fighting stance, legs apart, bent knees,
twisted torso, drawing sword, hand on hilt,
focused gaze, flowing hair, trailing fabric
```

### 都市坐姿

```text
sitting on bench, seated weight, leaning back,
one hand on bench, crossed ankles, holding cup,
relaxed smile, looking at viewer
```

### 近距离命令

```text
upper body, from below, large subject,
outstretched hand, pointing at viewer,
foreshortening, stern, eye contact
```

### 双人疏离

```text
2girls, back-to-back, looking away,
unequal poses, separated hands, negative space,
overlapping silhouettes, visual tension
```

## 八、冲突与删减

- 一双手不能同时承担持物、指向、插袋和调整服装。
- `crossed arms` 会遮挡胸前服装与项链；服装是焦点时换手势。
- `arms behind back` 与正面强手势冲突。
- `standing on one leg`、`jumping`、`kneeling` 不应并列。
- `fighting stance` 与松弛时装摆拍需要明确主次。
- 强风响应轻软部件；硬皮革、金属和厚呢只作小幅延迟。
- 多人接触不能让每人拥有相同动作标签；施受和支撑分开。
- 复杂姿势失败时先删次级手势和动态，不追加解剖形容词。

## 九、输出前检查

- 去掉衣服和颜色，剪影能否读出动作？
- 能否指出承重面、自由肢体和下一步运动方向？
- 胸腔、骨盆和头部是否有清楚关系？
- 每只手是否只有一个职责？
- 持物是否改变身体，而不是粘在手上？
- 姿势与景别、角度、镜头距离是否相容？
- 次级动态是否响应主动作和材料重量？

## 十、资料依据

- [Danbooru：Posture](https://danbooru.donmai.us/wiki_pages/tag_group%3Aposture)：基础姿态、躯干、手臂、腿脚、多人接触与姿势标签。
- [Danbooru：Gestures](https://danbooru.donmai.us/wiki_pages/tag_group%3Agestures)：单双手手势、指向、开放/闭合手型和互动标签。
- [Danbooru：Holding Tags](https://danbooru.donmai.us/wiki_pages/tag_group%3Aholding_tags)：持物类别与操作标签。
- [Disney Animation：Hand-Drawn Animation](https://www.disneyanimation.com/process/hand-drawn-animation/)：清楚姿势、表情、重心和角色思维。
- [Disney Animation：Animation](https://www.disneyanimation.com/process/animation/)：staging、重量、follow-through 和 secondary action。
- [Animation Mentor：Building Appealing Character Poses](https://www.animationmentor.com/blog/tutorial-building-appealing-character-poses-for-animation/)：动作含义、剪影、动作线、平衡、contrapposto 与相机。
- [Proko：Balanced Poses](https://www.proko.com/course-lesson/how-to-draw-balanced-poses/)：重心、支撑区和肩髋平衡。
