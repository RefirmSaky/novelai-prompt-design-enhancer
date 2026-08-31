<p align="center">
  <img src="./assets/readme/hero.webp" width="100%" alt="NPE turns a visual seed into a story-, atmosphere-, and lighting-led NovelAI V5 Prompt plus UC">
</p>

<p align="center">
  <strong>一句想法、已有 Prompt 或参考图 → 一份可直接复制的 NovelAI Diffusion V5 Prompt + UC</strong>
</p>

<p align="center">
  <code>ARTIST-TAG-FREE</code> · <code>3 MODES</code> · <code>22 DESIGN MODULES</code> · <code>PROMPT + UC</code>
</p>

<p align="center">
  <a href="#效果先看">效果</a> ·
  <a href="#它解决什么">价值</a> ·
  <a href="#它怎样工作">机制</a> ·
  <a href="#三种模式">模式</a> ·
  <a href="#推荐搭配模型">模型</a> ·
  <a href="#快速开始">使用</a>
</p>

---

## 效果先看

NPE 的产品不是一串抽象承诺，而是更完整、更统一、更容易落地的画面设计。

<table>
  <tr>
    <td width="33.33%" align="center">
      <img src="./assets/readme/examples/atmosphere.jpg" alt="Warm forest illustration demonstrating atmosphere, depth, and motivated backlight" width="100%"><br>
      <sub><strong>氛围叙事</strong><br>空气、表面与逆光共同建立温度</sub>
    </td>
    <td width="33.33%" align="center">
      <img src="./assets/readme/examples/color-and-pose.jpg" alt="Colorful character illustration demonstrating silhouette, pose, and accent-color control" width="100%"><br>
      <sub><strong>色彩与姿态</strong><br>强调色、轮廓与身体叙事彼此呼应</sub>
    </td>
    <td width="33.33%" align="center">
      <img src="./assets/readme/examples/graphic-design.jpg" alt="Editorial character poster demonstrating negative space, typography field, and graphic rhythm" width="100%"><br>
      <sub><strong>平面设计</strong><br>人物轮廓、负形与字排形成统一骨架</sub>
    </td>
  </tr>
</table>

<p align="center"><sub>示例用于展示提示词设计方向；实际结果会随模型、参数、种子与后续编辑变化。</sub></p>

## 它解决什么

很多提示词的问题不是“不够长”，而是没有同一个画面方向：动作、背景、色彩和光线各说各话。NPE 先保护你的主体、人数、关系、动作、颜色与禁项，再围绕一个核心意象补齐缺失层。

| 普通堆词 | NPE |
|:---|:---|
| 添加更多同义质量词 | 添加具体、可见、有职责的画面信息 |
| 场景只是背景名词 | 场景留下事件证据，并与人物发生接触 |
| 光线只负责“好看” | 光有来源、方向和揭示顺序 |
| 所有信息同样响亮 | 焦点密集，支持层克制，安静区负责呼吸 |
| 参考图等于画师标签 | 只迁移可见的构图、色盘、材质、光线与节奏 |

> **故事节拍 × 可感知的氛围 × 有动机的光影**

## 它怎样工作

<p align="center">
  <img src="./assets/readme/workflow.svg" width="100%" alt="NPE pipeline: input a visual seed, expand a design field, curate one coherent blueprint, and deliver a V5 Prompt plus UC">
</p>

```text
视觉种子 → 故事 / 氛围 / 空间 / 色光扩写 → 审美筛选 → 单一成图蓝图 → Prompt + UC
```

- **忠实**：不擅自改写明确角色、人数、关系、动作、颜色、文字与禁项。
- **具体**：不用 `ultra detailed` 一类元标签冒充设计。
- **统一**：只保留能共享主焦点、空间逻辑和色光关系的候选。
- **可用**：Prompt 与 UC 分开输出；模块化换行；正负质量标签按画面选择。

## 三种模式

| 模式 | 调用 | 最适合 | 读取策略 |
|:---|:---|:---|:---|
| **Lite** | `$npe-lite` | 快速补全、日常迭代 | 聚焦一个方向，必要时读取 1–3 个模块 |
| **Standard** | `$npe` | 默认推荐，质量与速度平衡 | 内部发散后选出最强方向，按需读取 2–6 个模块 |
| **X / EX** | `$npe-x` | 复杂场景、海报、重要成图 | 按固定顺序完整吸收 22 个设计模块 |

<details>
<summary><strong>不知道选哪个？</strong></summary>

直接用 **Standard**。只想快速补完整时用 **Lite**；只有在确实需要最大创作密度且接受更高上下文成本时使用 **X**。

</details>

## 推荐搭配模型

NPE 是纯文本技能，不绑定任何模型或客户端；但资料库的按需检索、Prompt 与 UC 的分离输出、以及画面语义的理解深度，都会随模型能力被放大或衰减。

**默认推荐：Gemini 3.7 Flash** —— 速度、长上下文与指令遵循的平衡点，最契合 NPE 的工作方式：

| 能力 | 对 NPE 的意义 |
|:---|:---|
| 长上下文 | X 模式需按固定顺序完整吸收 22 个设计模块，全程不丢约束 |
| 指令遵循 | Prompt 与 UC 分离、模块化换行、禁项保护等格式规则执行稳定 |
| 速度与成本 | Lite / Standard 日常迭代可以放开跑，不必在质量上妥协 |

<details>
<summary><strong>没有 Gemini 3.7 Flash？</strong></summary>

任何足够强的对话或编码代理都能运行 NPE。模型上下文较短或指令遵循偏弱时，优先使用 **Lite**；能力更强的模型可以放心交给 **X**。

</details>

## 快速开始

### 项目级使用

下载或克隆本仓库，然后在 Codex 中打开仓库根目录。三个技能已经位于 `.agents/skills/`。

### 安装到个人技能目录

把三个技能目录复制到 Codex skills 目录（通常为 `~/.codex/skills/`）。

**PowerShell**

```powershell
Copy-Item -Recurse .\.agents\skills\npe* "$env:USERPROFILE\.codex\skills\"
```

**macOS / Linux**

```bash
cp -R .agents/skills/npe* ~/.codex/skills/
```

### 第一次调用

```text
$npe 一位少女坐在雨后的末班电车里，窗外是倒流的霓虹城市
```

你会得到两段独立、可复制的结果：

````markdown
### Prompt

```text
<主体与身份>,

<动作、姿势与动态响应>,

<空间、场景与叙事证据>,

<色彩、光影与氛围>,

<适配当前画面的正面质量标签>,
```

### UC

```text
<通用质量底线>,

<只针对当前画面风险的负面标签>,
```
````

### 更多输入方式

```text
$npe-lite 保留角色和服装，把这个 Prompt 补成有纵深的黄昏海边场景：<你的 Prompt>
```

```text
$npe-x 为一张竖版幻想杂志封面设计完整画面：独角精灵、深蓝与金色、克制而华丽
```

```text
$npe 保留参考图的构图节奏、色盘和光线，把主体改成我指定的角色；不要增加其他人物
```

## 设计资料库

标准模式只读取当前任务最有价值的模块；X 模式完整顺序读取全部资料。

| 设计层 | 内容 |
|:---|:---|
| 语义与审美 | 用户语义理解、审美 DNA、扩写与编排、标签本体 |
| 主体与造型 | 人物、主体与物件、服装、姿势与手势 |
| 空间与构图 | 场景、空间推理、构图、形状与节奏 |
| 平面与叙事 | 平面设计、英文排版、顺序视觉与漫画 |
| 色光与表现 | 色彩、光影、特殊效果、表现媒介 |
| 编译与质量 | V5 标签写法、正面质量 Tag、负面质量 Tag |

<details>
<summary><strong>查看项目结构</strong></summary>

```text
novelai-prompt-design-enhancer/
├── .agents/skills/
│   ├── npe/                  # 标准模式与共享核心
│   │   ├── agents/
│   │   ├── references/       # 设计与编译资料库
│   │   └── SKILL.md
│   ├── npe-lite/             # 快速模式入口
│   └── npe-x/                # 极致模式入口
├── assets/readme/
│   ├── examples/             # README 真实输出示例
│   ├── source/               # 可编辑头图源文件与提示词
│   ├── hero.webp
│   └── workflow.svg
├── .gitignore
└── README.md
```

</details>

## 使用边界

- 本项目只生成和整理提示词，不调用 NovelAI API，也不代替 NovelAI 客户端。
- 参考图只用于提取可见视觉语言；请确保你有权使用上传图片与生成结果。
- 本项目为非官方社区项目，与 NovelAI 官方无隶属或背书关系。
- 仓库暂未附加开源许可证；公开分发前请由维护者选择合适的 `LICENSE`。

---

<p align="center">
  <strong>少一点随机堆词，多一点真正能被看见的设计。</strong><br>
  <sub>Designed for coherent NovelAI Diffusion V5 prompting.</sub>
</p>
