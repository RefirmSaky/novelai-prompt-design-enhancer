---
name: npe-lite
description: "Quickly expand a visual idea or existing prompt into a coherent NovelAI Diffusion V5 prompt. Defaults to artist-tag-free output; an explicit artist-design request enables the compact 1–4 artist selector. Uses the NPE aesthetic preset with low context cost, embeds adaptive positive quality tags, and outputs a separate non-empty UC."
---

# npe-lite：轻量快速增强

这是 NPE 家族的低成本入口，对应 `/npe-lite`、`/npe lite` 或 `$npe-lite`。

## 执行

1. 完整读取 [NPE 共享核心](../npe/SKILL.md)，并将模式锁定为 **lite**。
2. 用共享扩写引擎完成一次定向扩写：提取种子 → 激活审美预设 → 建立一个方向 → 补齐高影响层 → 审美筛选 → 编译与剪枝。
3. 默认不读取可选设计模块。只有出现以下情况才查设计资料：
   - 用户点名一种专业模块；
   - 标签、版式、多人归属或媒介写法存在实际不确定性；
   - 不读取会明显降低正确性。
4. 需要设计参考时，从 [参考路由](../npe/SKILL.md#参考路由) 选择最多 1–3 篇最有价值的模块；允许一次批量读取，读完后只扩充一次首选蓝图，不逐篇写总结。
5. 忠于用户种子，但主动扩写自由空间。先用最少决定补成“故事节拍 → 空气状态 → 主光揭示/遮蔽”的闭环，再补神态/姿势、非呆板构图、场景纵深、色彩职责；不建立多个分支，不增加次要人物或无关世界观。
6. 只有用户显式启用画师设计时，Prompt 主体完成后完整读取 [画师运行时选择器](../npe/references/artist-selection.md)，按兼容职责选 1–4 个；需要来源、消歧或难分候选时再完整读取 [画师档案](../npe/references/artist-tags.md)。未触发则两篇都跳过。
7. 随后必须依次完整读取 [正面质量 Tag](../npe/references/positive-quality-tags.md) 与 [负面质量 Tag](../npe/references/negative-quality-tags.md)：正面质量嵌入 Prompt 末行，负面质量形成独立非空 UC。
8. 交付共享核心规定的 Markdown 短格式。`Prompt` 与 `UC` 各用独立 `text` 代码块，每个 Tag 模块之间空一行，每个模块行以英文逗号结尾；用户只要 Prompt 时，两者及其质量 tag 仍不能省略。交付前最后执行逐行检查：除 `Text:` 外，每个非空内容行的最后一个字符必须是 `,`，不能用换行代替逗号。

## 轻量标准

- 一句话视觉主张清楚；扩写后的主体表演、场景、动作和焦点不含糊。
- 故事变化有可见证据，氛围至少影响两个物理载体，主光有来源并承担观看顺序。
- 选择一个构图骨架、一套色彩职责和一个主光逻辑，不做多方案内耗。
- 优先复用用户已有的有效标签；每个内容块只保留最强的少数锚点。
- 省略不会改变成图的解释、质量同义词和装饰性小物；UC 保留通用质量底线与当前最高风险，不扩成长串。

轻量指分支更少、读取更少，不代表停止扩写或降低审美。它以一个方向的集中扩写获得完成度。
