<p align="center">
  <img src="./assets/readme/hero.webp" width="100%" alt="NPEはアイデアからNovelAI V5のPromptを作ります">
</p>

<p align="center">
  <strong>アイデア、古いプロンプト、参考画像から、そのまま使える NovelAI V5 Prompt を作ります。</strong>
</p>

<p align="center">
  <a href="#3つのモード"><img src="https://img.shields.io/badge/モード-3-E89B2D" alt="3つのモード"></a>
  <a href="#npeが参考にするもの"><img src="https://img.shields.io/badge/創作ノート-22-8B5E3C" alt="22の創作ノート"></a>
  <a href="#絵師選びは必要なときだけ"><img src="https://img.shields.io/badge/絵師ライブラリ-必要な時だけ-6E4634" alt="絵師ライブラリは必要な時だけ"></a>
  <a href="#使用例"><img src="https://img.shields.io/badge/出力-Prompt-B91C1C" alt="Promptを出力"></a>
</p>

<p align="center">
  <a href="README.md">简体中文</a> · <a href="README_EN.md">English</a> · <strong>日本語</strong>
</p>

<p align="center">
  <a href="#作例">作例</a> ·
  <a href="#使い方の流れ">使い方の流れ</a> ·
  <a href="#3つのモード">3つのモード</a> ·
  <a href="#インストール">インストール</a> ·
  <a href="#使用例">使用例</a>
</p>

---

## NPEとは

NPEは、**NovelAI Diffusion V5** のために設計されたプロンプト設計ツール（Agent Skills）です。指定したキャラクターや要件を守りながら、背景・構図・色彩・光影を体系的に補完し、そのままコピーできる **Prompt** を出力します。

> [!IMPORTANT]
> **NovelAI V5において、絵師タグが画質に与える影響は通常のプロンプトを遥かに上回ります。**
> - **絵師タグが「画力とクオリティの上限」を決定**：線の質感・塗り・美的な完成度は **絵師タグ（Artist Tags）** に直接左右され、通常の状況説明語句を圧倒します。
> - **NPEは「画面の骨格と設計」を担当**：**ポーズの躍動感・構図・空間深度・光源ロジック**に集中し、硬直や背景の空虚化を防ぎます。
> - **標準では絵師タグなし・選択は完全自由**：お好みの絵師プリセットをそのまま重ねられます。明確な指定（「絵師を提案して」等）があった場合のみ、40名の絵師資料から相乗効果の高い1〜4名を提案します。

## 作例

<table>
  <tr>
    <td width="33.33%" align="center"><img src="./assets/readme/examples/atmosphere.jpg" alt="雰囲気のある場面" width="100%"><br><strong>雰囲気のある場面</strong></td>
    <td width="33.33%" align="center"><img src="./assets/readme/examples/color-and-pose.jpg" alt="色と動き" width="100%"><br><strong>色と動き</strong></td>
    <td width="33.33%" align="center"><img src="./assets/readme/examples/graphic-design.jpg" alt="ポスターデザイン" width="100%"><br><strong>ポスターデザイン</strong></td>
  </tr>
  <tr>
    <td width="33.33%" align="center"><img src="./assets/readme/examples/dynamic-perspective.jpg" alt="版権キャラクター" width="100%"><br><strong>版権キャラクター</strong></td>
    <td width="33.33%" align="center"><img src="./assets/readme/examples/scene-atmosphere.jpg" alt="場面の光" width="100%"><br><strong>場面の光</strong></td>
    <td width="33.33%" align="center"><img src="./assets/readme/examples/character-design.jpg" alt="キャラクターデザイン" width="100%"><br><strong>キャラクターデザイン</strong></td>
  </tr>
</table>

<p align="center"><sub>作例はプロンプトが作る方向を示したものです。結果はモデル、画像サイズ、サンプリング設定、シードによって変わります。</sub></p>

### 横長の作例

横長の画面は場所、空気感、レイアウトにより多くの余白を使えるため、壁紙、カバー、バナーに向いています。

<table>
  <tr>
    <td width="100%" align="center"><img src="./assets/readme/examples/landscape-gothic-motion.webp" alt="ダイナミックポーズ" width="100%"><br><strong>ダイナミックポーズ</strong></td>
  </tr>
  <tr>
    <td width="100%" align="center"><img src="./assets/readme/examples/landscape-graphic.webp" alt="横長ポスター" width="100%"><br><strong>横長ポスター</strong></td>
  </tr>
  <tr>
    <td width="100%" align="center"><img src="./assets/readme/examples/landscape-sunflowers.webp" alt="ひまわり畑" width="100%"><br><strong>ひまわり畑</strong></td>
  </tr>
  <tr>
    <td width="100%" align="center"><img src="./assets/readme/examples/landscape-moonlit-garden.webp" alt="月夜の花園" width="100%"><br><strong>月夜の花園</strong></td>
  </tr>
</table>

## 使い方の流れ

<p align="center">
  <img src="./assets/readme/workflow-ja.svg" width="100%" alt="NPEの4ステップ">
</p>

NPEは次の4つを大切にします。

- **あなたの指定を優先**：主体、人数、服装、動き、文字、除外したものを勝手に変えません。
- **気持ちを見える形にする**：「幻想的」「緊張感」「やさしい」を、天気、距離、表面、動き、光で表します。
- **一つの方向にまとめる**：物語、構図、色、光が同じ見せ場を支えるようにし、要素同士のぶつかりを減らします。
- **すぐ使える形で渡す**：絵に合う正の品質タグを入れ、コピーできるPromptにまとめます。

## 3つのモード

| モード | 呼び出し | 向いているもの | 内容 |
|:---|:---|:---|:---|
| **Lite** | `$npe-lite` | アイデアを早く試したいとき | 大事な部分だけに絞り、必要な場合だけ1〜3個の関連ノートを読みます。完成したPromptを出します。 |
| **Standard** | `$npe` | 普段の制作・おすすめ | 今の絵に役立つ2〜6個のノートを読み、物語、場所、ポーズ、色、光を一つにまとめます。 |
| **X / EX** | `$npe-x` | 複雑な場面、ポスター、じっくり仕上げたい作品 | 22個の基本ノートを順番にすべて読み、一つの豊かな方向に絞ります。時間はかかりますが、つながりのある細部を多く残します。 |

迷ったら **`$npe`** を選んでください。まず試すならLite、はっきりと豊かな仕上がりが必要なときだけXがおすすめです。

## 使うAIツールの選び方

文字だけのアイデアなら、Agent Skillsに対応する多くのAIツールで使えます。参考画像を使う場合は、画像を見られ、長めのファイルを読めて、出力形式を丁寧に守れるモデルを選んでください。すぐ古くならないよう、このREADMEでは特定のモデル名や版を固定しておすすめしません。

## NPEが参考にするもの

このプロジェクトには22個の創作ノートがあります。NPEが作業中に読むためのもので、先に覚える必要はありません。

| 内容 | 数 | 役割 |
|:---|:---:|:---|
| アイデアと方向 | 4 | 大切な点を理解し、合う気分と物語を見つけます。 |
| キャラクターと動き | 4 | 人物、服、ポーズ、しぐさ、持ち物を整えます。 |
| 場所とカメラ | 4 | 奥行き、視点、構図、余白を決めます。 |
| ポスターと連続画 | 3 | 文字の位置、表紙、コマやつながる絵を扱います。 |
| 色と光 | 4 | 色の役割、光源、天気、材質の見え方を決めます。 |
| Promptと品質 | 3 | V5向けに整え、絵に合う正の品質タグを選びます。 |

LiteとStandardは必要なノートだけを読みます。22個すべてを読むのはXだけです。

### 絵師選びは必要なときだけ

このプロジェクトには40人分の絵師研究も入っていますが、標準では使いません。「絵師を選んで」「このArtist Tagを残して」「絵師の組み合わせを作って」とはっきり頼んだときだけ読み、役割が重ならない1〜4人を選びます。まず一人を中心にし、本当に足りない部分がある場合だけ補助を加えます。

```text
$npe 玉緑色の雨と霧の中にいるメカ偵察員に合う絵師を選んで
```

おすすめだけ知りたい場合は、Artist TagをPromptに入れないよう指定できます。

## インストール

このリポジトリをダウンロードまたはcloneし、ルートでターミナルを開いてください。`npe`、`npe-lite`、`npe-x`の3フォルダがすでに入っています。

### Antigravity

Antigravityはプロジェクト内の`.agents/skills`を自動で見つけるため、コピーは不要です。

1. Antigravityでリポジトリのルートを開きます。
2. `/skills`を実行し、`npe`、`npe-lite`、`npe-x`が表示されることを確認します。
3. 作りたい絵を伝えるか、使いたいNPEモードを指定します。

[Antigravity公式ドキュメント](https://codelabs.developers.google.com/antigravity/how-to-create-agent-skills-for-antigravity-cli)

### Codex

Codexはリポジトリの`.agents/skills`を直接読みます。このプロジェクトだけで使う場合は、Codexでリポジトリを開き、`$npe`、`$npe-lite`、`$npe-x`のどれかを入力します。

すべてのプロジェクトで使いたい場合は、個人用のskillsフォルダへコピーします。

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

[Codex公式ドキュメント](https://developers.openai.com/codex/skills)

### Claude Code

Claude Codeは`.claude/skills`を使います。次のコマンドで、3つのskillsを現在のプロジェクトへ入れられます。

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

すべてのプロジェクトで使う場合は、コピー先を`~/.claude/skills/`に変えてください。インストール後は`/npe`を入力するか、普通の言葉で依頼してClaude Codeに選ばせます。

[Claude Code公式ドキュメント](https://code.claude.com/docs/en/skills)

### 共通の方法

利用中のツールが`SKILL.md`またはAgent Skillsに対応している場合：

1. そのツールのプロジェクト用または個人用skillsフォルダを探します。
2. `.agents/skills/`にある`npe`、`npe-lite`、`npe-x`の3フォルダを丸ごとコピーします。
3. `SKILL.md`だけでなく、`npe/references/`も残してください。
4. ツールを再起動するかskills一覧を更新し、3つの名前が見えることを確認します。

独自のskillsパスを指定できるツールなら、このリポジトリの`.agents/skills`を直接指定しても構いません。

## 使用例

一文から始められます。

```text
$npe 雨上がりの最終電車に座る少女、窓の外ではネオンの街が後ろへ流れている
```

古いPromptを貼り、良い部分を残して足りない部分だけ補うこともできます。参考画像を付ければ、見えている構図、色、光、材質の感じを引き継げます。

出力の形：

````markdown
### デザイン

- 今回の絵の中心を短く説明します。

### Prompt

```text
<読みやすく分けた、そのまま使える正のプロンプト>,

<この絵に合う正の品質タグ>,
```

````

**Prompt**をNovelAI V5の正のプロンプト欄へ貼り付けます。

## ヒント

- 必ず残したいものと、絶対に入れたくないものをはっきり書くと安定します。
- 既知のキャラクターを指定し、服装を指定しなかった場合、NPEはキャラクタータグだけを残し、外見、服、アクセサリーなどのキャラクターデザイン語を足しません。着せ替えたい場合は服装を明記してください。
- 複数人では、人数、関係、それぞれの動きを書くと特徴の混ざりを減らせます。
- 正確な文字が必要な場合は、文字列を分けて書き、置く場所も伝えてください。
