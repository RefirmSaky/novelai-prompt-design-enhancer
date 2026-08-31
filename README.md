<p align="center">
  <img src="./assets/readme/hero.webp" width="100%" alt="NPE 将你的视觉想法转化为富有故事感、氛围感与光影美感的 NovelAI V5 提示词">
</p>

<p align="center">
  <strong>一句话想法、已有 Prompt 或参考图 → 自动生成可直接复制的 NovelAI Diffusion V5 正面词 (Prompt) + 负面词 (UC)</strong>
</p>

<p align="center">
  <code>3 种创作模式</code> · <code>22 个专业设计模块</code> · <code>Prompt + UC 独立输出</code>
</p>

<p align="center">
  <a href="#效果展示">效果展示</a> ·
  <a href="#工作机制">工作机制</a> ·
  <a href="#三种模式">运行模式</a> ·
  <a href="#推荐搭配模型">模型推荐</a> ·
  <a href="#设计资料库">设计资料库</a> ·
  <a href="#快速开始">快速开始</a>
</p>

---

> **项目说明**：本项目主要专注于**画面内容本身（主体姿态、场景空间、构图镜头、光影色彩与环境氛围）**的系统化设计与优化。画师风格串（Artist Tag 组合）目前需要用户根据个人喜好自行搭配与保留。

## 效果展示

依靠扎实的美术构图、色彩搭配与光影塑造，稳定生成具有专业插画质感的画面：

<table>
  <tr>
    <td width="33.33%" align="center">
      <img src="./assets/readme/examples/atmosphere.jpg" alt="温暖森林插画，展现空间景深与逆光层次" width="100%"><br>
      <sub><strong>氛围叙事</strong><br>空气感、物理材质与逆光层次共同构建画面的温度</sub>
    </td>
    <td width="33.33%" align="center">
      <img src="./assets/readme/examples/color-and-pose.jpg" alt="色彩鲜艳的角色插画，展现剪影与姿态控制" width="100%"><br>
      <sub><strong>色彩与姿态</strong><br>主色与强调色对比鲜明，肢体语言自然且富有情绪</sub>
    </td>
    <td width="33.33%" align="center">
      <img src="./assets/readme/examples/graphic-design.jpg" alt="杂志海报风格角色插画，展现版面负形与文字节奏" width="100%"><br>
      <sub><strong>平面设计感</strong><br>人物轮廓、版面留白与排版文字形成统一的封面骨架</sub>
    </td>
  </tr>
</table>

<p align="center"><sub>注：示例为提示词实际生成效果演示；最终出图受采样步数、尺寸与随机种子影响，但风格走向与设计结构高度稳定。</sub></p>

## 工作机制

<p align="center">
  <img src="./assets/readme/workflow.svg" width="100%" alt="NPE 运行流程图">
</p>

```text
原始输入 (文字想法 / 旧词 / 参考图) → 扩写场景、光影与色彩 → 审美筛选与去噪 → 统一画面蓝图 → 输出 Prompt + UC
```

在生成与编译过程中，NPE 始终遵循以下原则：
- **忠实原意**：严格保留用户指定的主体、人数、服装特征及明确要求排除的内容。
- **具象表达**：不使用空洞的抽象形容词，全部转化为看得见、有职责的具体画面细节。
- **画面统一**：机位视角、空间透视、色彩基调与光影逻辑朝同一个方向发力，消除元素冲突。
- **即拿即用**：正面词（Prompt）与负面词（UC）分行排版，直接复制即可使用。

## 三种模式

根据创作场景与复杂度，NPE 提供了三档执行模式：

| 模式 | 指令调用 | 适用场景 | 内部工作机制 |
|:---|:---|:---|:---|
| **Lite（轻量模式）** | `$npe-lite` | 快速补全、日常测图、快速出方案 | 聚焦核心方向，按需读取 1–3 个必要专业模块，速度快且节省 Token |
| **Standard（标准模式）** | `$npe` | **日常创作首选推荐**，绝大多数需求适用 | 内部多方向发散并择优深化，按需调取 2–6 个设计模块，平衡质量与响应 |
| **X / EX（极致模式）** | `$npe-x` | 杂志封面、海报级插画、复杂宏大场景 | 完整吸收全部 22 个专业设计模块，将构图、光影与材质细节打磨至极致 |

> **选型建议**：日常使用直接选用 **Standard (`$npe`)** 即可兼顾极佳的质感与效率；需要快速迭代时选择 **Lite**；仅在追求极限画面密度与复杂海报创作时选用 **X**。

## 推荐搭配模型

NPE 是基于系统化设计资料库的提示词生成技能。由于流程涉及多篇专业模块的理解吸收，且高度依赖对**参考图视觉语言的深度解析**，因此**大语言模型的多模态与推理能力将直接决定最终提示词的设计水准**。

> **强烈建议：优先选用多模态理解与长上下文能力强大的大模型。**

- **多模态视觉理解尤为关键**：当你提供参考图进行风格迁移或扩写时，强大的多模态模型能够敏锐提取出图像中的**机位构图、空间纵深、受光逻辑、主辅色板比例及材质质感**，将其转化为精准的描述语言。
- **长上下文与复杂指令遵循**：在标准模式与 X 模式下，模型需动态检索并吸收多篇设计资料，同时严格遵守“Prompt 与 UC 独立分离”、“模块化空行排版”等格式约束，上下文长且遵循度高的模型输出更加稳定可靠。

**推荐首选：Gemini 3.7 Flash** —— 兼具高吞吐响应速度、超长上下文窗口与出色的多模态视觉反推能力。其他具备优秀多模态和推理能力的前沿模型（如 Claude 3.5 Sonnet、GPT-4o 等）亦可出色运行。

## 设计资料库

NPE 内置了 6 大维度、共 22 个专业设计模块，在生成时根据画面需要自动调阅：

| 设计维度 | 模块清单 | 核心职责 |
|:---|:---|:---|
| **审美与需求** | `aesthetic-direction` · `user-semantic-understanding`<br>`creative-studio` · `tag-ontology` | 解析用户核心诉求与禁项，把控整体美术基调，筛选协调的画面方案。 |
| **主体与姿态** | `character-design` · `subject-object-design`<br>`fashion-design` · `pose-gesture-design` | 设定角色特征、服饰材质与剪裁，设计生动自然的肢体动态与重心。 |
| **空间与镜头** | `scene-design` · `spatial-reasoning`<br>`composition-design` · `form-rhythm-design` | 规划前后景纵深层次、机位透视与视觉引导线，确保画面呼吸感。 |
| **平面与排版** | `graphic-design` · `english-typesetting`<br>`sequential-comic-design` | 针对海报、封面与分镜，规划图文穿插、版面留白与英文排版。 |
| **色彩与光影** | `color-design` · `lighting-design`<br>`effects-design` · `render-medium-design` | 规划主辅色调分配，设定光源方向与冷暖明暗，引入合理的物理动效。 |
| **编译与质量** | `prompt-craft` · `positive-quality-tags`<br>`negative-quality-tags` | 规范 V5 标签堆栈格式，动态匹配正向画质词与专属排雷 UC。 |

## 快速开始

### 方式一：在当前项目直接运行

本仓库已内置技能定义文件。下载或克隆仓库后，在支持 Agent Skills 的开发工具（如 Codex、Cursor、Windsurf 等）中打开根目录，即可通过命令行或聊天框直接调用。

### 方式二：安装到个人全局技能库

将技能文件夹复制到系统的技能目录（如 `~/.codex/skills/`）：

**Windows (PowerShell)**

```powershell
Copy-Item -Recurse .\.agents\skills\npe* "$env:USERPROFILE\.codex\skills\"
```

**macOS / Linux**

```bash
cp -R .agents/skills/npe* ~/.codex/skills/
```

### 基础调用示例

在对话中输入自然语言描述：

```text
$npe 一位少女坐在雨后的末班电车里，窗外是倒流的霓虹城市
```

模型将交付两段结构规整、可直接复制的标准内容：

````markdown
### Prompt

```text
<成品形态、主体与身份锚点>,

<神态、视线与服装细节>,

<动作姿势与环境物理响应>,

<空间背景、场景痕迹与纵深关系>,

<构图布局、色彩搭配与光源氛围>,

<为当前画面定制的正面质量标签>,
```

### UC

```text
<基础通用防崩标签>,

<针对当前画面潜在风险的特异性排除标签>,
```
````

直接将 **Prompt** 粘贴至 NovelAI V5 的正面提示词框，将 **UC** 粘贴至负面提示词框（Undesired Content）即可生成。
