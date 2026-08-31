<p align="center">
  <img src="./assets/readme/hero.webp" width="100%" alt="NPE：输入想法，输出 NovelAI V5 Prompt">
</p>

<p align="center">
  <strong>把想法、旧提示词或参考图变成可直接使用的 NovelAI V5 Prompt。</strong>
</p>

<p align="center">
  <a href="#三种模式"><img src="https://img.shields.io/badge/创作模式-3-E89B2D" alt="3 种创作模式"></a>
  <a href="#npe-会参考什么"><img src="https://img.shields.io/badge/设计参考-22-8B5E3C" alt="22 份设计参考"></a>
  <a href="#可选画师设计"><img src="https://img.shields.io/badge/画师库-按需开启-6E4634" alt="画师库按需开启"></a>
  <a href="#使用示例"><img src="https://img.shields.io/badge/输出-Prompt-B91C1C" alt="输出 Prompt"></a>
</p>

<p align="center">
  <strong>简体中文</strong> · <a href="README_EN.md">English</a> · <a href="README_JA.md">日本語</a>
</p>

<p align="center">
  <a href="#效果展示">效果展示</a> ·
  <a href="#它怎样工作">它怎样工作</a> ·
  <a href="#三种模式">三种模式</a> ·
  <a href="#安装">安装</a> ·
  <a href="#使用示例">使用示例</a>
</p>

---

## NPE 是什么

NPE 是专为 **NovelAI Diffusion V5** 打造的提示词设计工具（Agent Skills）。保留你指定的人物与要求，系统化补足场景、构图、色彩与光影，输出可直接复制的 **Prompt**。

> [!IMPORTANT]
> **在 NovelAI V5 中，画师串对画面质量的影响远大于普通提示词。**
> - **画师串决定「质感与画力上限」**：线条笔触、上色层次与审美高度由 **画师串（Artist Tags）** 直接决定，作用远超一般画面描述词。
> - **NPE 负责「画面骨架与设计」**：专注**主体姿态、镜头机位、空间纵深与光影逻辑**，解决空洞呆板、缺少叙事感的问题。
> - **默认不加画师，风格自由**：把风格权完全留给你，方便套用个人画师串；只有明确要求时（如“帮我设计画师”），才会调阅画师库推荐 1–4 位相配画师。

## 效果展示

<table>
  <tr>
    <td width="33.33%" align="center"><img src="./assets/readme/examples/atmosphere.jpg" alt="氛围场景" width="100%"><br><strong>氛围场景</strong></td>
    <td width="33.33%" align="center"><img src="./assets/readme/examples/color-and-pose.jpg" alt="色彩与动作" width="100%"><br><strong>色彩与动作</strong></td>
    <td width="33.33%" align="center"><img src="./assets/readme/examples/graphic-design.jpg" alt="海报设计" width="100%"><br><strong>海报设计</strong></td>
  </tr>
  <tr>
    <td width="33.33%" align="center"><img src="./assets/readme/examples/dynamic-perspective.jpg" alt="版权角色" width="100%"><br><strong>版权角色</strong></td>
    <td width="33.33%" align="center"><img src="./assets/readme/examples/scene-atmosphere.jpg" alt="场景光影" width="100%"><br><strong>场景光影</strong></td>
    <td width="33.33%" align="center"><img src="./assets/readme/examples/character-design.jpg" alt="人物造型" width="100%"><br><strong>人物造型</strong></td>
  </tr>
</table>

<p align="center"><sub>示例展示提示词的实际出图方向。最终结果仍会受到模型、尺寸、采样设置和随机种子的影响。</sub></p>

### 横屏展示

横屏画面会把更多空间留给环境、气氛和排版，适合壁纸、封面与宽幅主视觉。

<table>
  <tr>
    <td width="100%" align="center"><img src="./assets/readme/examples/landscape-gothic-motion.webp" alt="动态姿势" width="100%"><br><strong>动态姿势</strong></td>
  </tr>
  <tr>
    <td width="100%" align="center"><img src="./assets/readme/examples/landscape-graphic.webp" alt="宽幅海报" width="100%"><br><strong>宽幅海报</strong></td>
  </tr>
  <tr>
    <td width="100%" align="center"><img src="./assets/readme/examples/landscape-sunflowers.webp" alt="向日葵花田" width="100%"><br><strong>向日葵花田</strong></td>
  </tr>
  <tr>
    <td width="100%" align="center"><img src="./assets/readme/examples/landscape-moonlit-garden.webp" alt="月夜花园" width="100%"><br><strong>月夜花园</strong></td>
  </tr>
</table>

## 它怎样工作

<p align="center">
  <img src="./assets/readme/workflow-zh.svg" width="100%" alt="NPE 的四步创作流程">
</p>

NPE 会一直守住四件事：

- **先听你的**：明确写出的主体、人数、服装、动作、文字和禁项不会被随意改掉。
- **补得看得见**：把“梦幻”“压迫”“温柔”等感觉落到天气、距离、表面、动作与光线中。
- **只留一个方向**：让故事、构图、颜色和光服务同一个重点，避免互相抢戏。
- **交付能直接用**：整理成可复制的 Prompt，并自动补上适合当前画面的正面质量词。

## 三种模式

| 模式 | 调用 | 适合 | 会做什么 |
|:---|:---|:---|:---|
| **Lite** | `$npe-lite` | 快速试想法 | 只抓最重要的内容，必要时查看 1–3 份相关参考；仍会给出完整 Prompt。 |
| **Standard** | `$npe` | 日常创作，推荐 | 根据画面查看 2–6 份最有用的参考，把故事、场景、动作、色彩和光整理到一起。 |
| **X / EX** | `$npe-x` | 复杂场景、海报、想认真打磨的作品 | 按顺序读完 22 份主要参考，再收束成一个完整方向。用时更长，也会保留更多互相呼应的细节。 |

不知道选哪个时，直接用 **`$npe`**。想先试试看用 Lite；明确需要更丰富的成品时再用 X。

## 选择运行工具

纯文字想法几乎可以在任何支持 Agent Skills 的 AI 工具中使用。需要读参考图时，请选择能看图、能读取较长文件、并且能认真遵守格式的模型。README 不再绑定某个具体模型版本，避免推荐很快过时。

## NPE 会参考什么

项目带有 22 份参考资料。它们是 NPE 工作时使用的笔记，你不需要提前阅读：

| 内容 | 数量 | 帮助 |
|:---|:---:|:---|
| 想法与方向 | 4 | 听懂你的重点，找到适合这张图的情绪和故事。 |
| 人物与动作 | 4 | 处理人物特点、服装、姿势、手势和物件关系。 |
| 场景与镜头 | 4 | 安排前后远近、视角、构图和画面的呼吸感。 |
| 海报与分镜 | 3 | 处理留白、文字位置、封面和连续画面。 |
| 色彩与光 | 4 | 决定主色、光从哪里来、天气和材质怎样回应。 |
| 提示词与质量 | 3 | 整理 V5 写法，并选择适合画面的正面质量词。 |

Lite 和 Standard 只读取当下真正需要的资料；X 才会读完全部 22 份。

### 可选画师设计

项目还带有一份 40 位画师的研究档案，但默认关闭。只有你明确提出“帮我选画师”“保留这个画师 Tag”或“设计画师组合”时，NPE 才会使用它，并选择真正有用的 1–4 位。通常一位主导画师已经足够；只有画面确实缺少另一种能力时才会增加辅助画师。

```text
$npe 帮我设计画师：玉绿色雨雾中的机甲侦察员
```

如果只想看推荐、不想写进 Prompt，也可以直接说明。

## 安装

先下载或克隆本仓库，并在仓库根目录打开终端。项目内已经包含三个技能目录：`npe`、`npe-lite` 和 `npe-x`。

### Antigravity

Antigravity 会自动发现项目里的 `.agents/skills`，因此无需复制文件：

1. 用 Antigravity 打开仓库根目录。
2. 运行 `/skills`，确认列表中出现 `npe`、`npe-lite` 和 `npe-x`。
3. 直接描述画面，或在请求中点名要使用的 NPE 模式。

[查看 Antigravity 官方说明](https://codelabs.developers.google.com/antigravity/how-to-create-agent-skills-for-antigravity-cli)

### Codex

Codex 会直接读取仓库根目录下的 `.agents/skills`。在本项目中使用时，只需用 Codex 打开仓库，然后输入 `$npe`、`$npe-lite` 或 `$npe-x`。

如果希望在所有项目中使用，可复制到个人技能目录：

**Windows PowerShell**

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.agents\skills" | Out-Null
Copy-Item -Recurse -Force .\.agents\skills\npe* "$env:USERPROFILE\.agents\skills\"
```

**macOS / Linux**

```bash
mkdir -p ~/.agents/skills
cp -R .agents/skills/npe* ~/.agents/skills/
```

[查看 Codex 官方说明](https://developers.openai.com/codex/skills)

### Claude Code

Claude Code 使用 `.claude/skills`。下面把三个技能安装到当前项目：

**Windows PowerShell**

```powershell
New-Item -ItemType Directory -Force .\.claude\skills | Out-Null
Copy-Item -Recurse -Force .\.agents\skills\npe* .\.claude\skills\
```

**macOS / Linux**

```bash
mkdir -p .claude/skills
cp -R .agents/skills/npe* .claude/skills/
```

如需所有项目都可用，将目标目录改为 `~/.claude/skills/`。安装后可输入 `/npe`，也可以直接描述需求，让 Claude Code 自动选择技能。

[查看 Claude Code 官方说明](https://code.claude.com/docs/en/skills)

### 通用方法

如果你的工具支持 `SKILL.md` 或 Agent Skills：

1. 找到该工具的项目技能目录或个人技能目录。
2. 把 `.agents/skills/` 里的 `npe`、`npe-lite`、`npe-x` 三个完整文件夹复制进去。
3. 不要只复制 `SKILL.md`；`npe/references/` 里的参考资料也要一起保留。
4. 重启工具或刷新技能列表，然后确认三个名称都能看到。

如果工具允许添加自定义技能路径，也可以直接把路径指向本仓库的 `.agents/skills`。

## 使用示例

一句话开始：

```text
$npe 一位少女坐在雨后的末班电车里，窗外是向后流动的霓虹城市
```

也可以贴上旧 Prompt，让 NPE 保留有效内容并补足薄弱部分；或者附上一张参考图，让它沿用画面中看得见的构图、配色、光线和材质感觉。

你会得到：

````markdown
### 设计

- 用几句话说明这次画面的重点。

### Prompt

```text
<分段整理、可直接复制的正面提示词>,

<适合当前画面的正面质量词>,
```

````

把 **Prompt** 放进 NovelAI V5 的正面提示词框即可。

## 使用提示

- 说清楚必须保留和绝对不要出现的内容，结果会更稳。
- 指定角色但没有指定服装时，NPE 只保留角色标签，不会自行增加外貌、服装、配饰或其他角色设计词；把描述留给场景、动作和光线。需要换装时请明确写出服装。
- 多人画面最好写清人数、关系和各自动作，能减少属性串到别人身上。
- 需要准确文字时，把文字内容单独写出来，并说明它出现在哪里。
