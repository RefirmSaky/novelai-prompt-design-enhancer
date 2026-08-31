<p align="center">
  <img src="./assets/readme/hero.webp" width="100%" alt="NPE turns ideas into NovelAI V5 Prompt">
</p>

<p align="center">
  <strong>Turn an idea, old prompt, or reference image into a ready-to-use NovelAI V5 Prompt.</strong>
</p>

<p align="center">
  <a href="#three-modes"><img src="https://img.shields.io/badge/Modes-3-E89B2D" alt="3 modes"></a>
  <a href="#what-npe-draws-from"><img src="https://img.shields.io/badge/Creative%20Notes-22-8B5E3C" alt="22 creative notes"></a>
  <a href="#optional-artist-selection"><img src="https://img.shields.io/badge/Artist%20Library-Opt--in-6E4634" alt="Optional artist library"></a>
  <a href="#example"><img src="https://img.shields.io/badge/Output-Prompt-B91C1C" alt="Prompt output"></a>
</p>

<p align="center">
  <a href="README.md">简体中文</a> · <strong>English</strong> · <a href="README_JA.md">日本語</a>
</p>

<p align="center">
  <a href="#showcase">Showcase</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#three-modes">Three modes</a> ·
  <a href="#install">Install</a> ·
  <a href="#example">Example</a>
</p>

---

## What is NPE?

NPE is a prompt design tool (Agent Skills) built specifically for **NovelAI Diffusion V5**. Retaining your core characters and requirements, it systematically designs the setting, framing, color, and light into a ready-to-copy **Prompt**.

> [!IMPORTANT]
> **In NovelAI V5, artist tags impact overall image quality far more than prompt words.**
> - **Artist tags decide the aesthetic ceiling**: Line art quality, rendering richness, and draftsmanship are governed directly by **Artist Tags**, far exceeding the effect of descriptive prompt keywords.
> - **NPE builds the visual skeleton**: Focuses on **pose dynamics, camera framing, spatial depth, and motivated lighting**, preventing stiff poses and empty scenes.
> - **No default artist tags, complete freedom**: Leaves style choices entirely to you for pairing your own presets; only consults its 40-artist library to recommend 1–4 matching artists when explicitly requested (e.g., "design artist tags for me").

## Showcase

<table>
  <tr>
    <td width="33.33%" align="center"><img src="./assets/readme/examples/atmosphere.jpg" alt="Atmospheric scene" width="100%"><br><strong>Atmospheric Scene</strong></td>
    <td width="33.33%" align="center"><img src="./assets/readme/examples/color-and-pose.jpg" alt="Color and action" width="100%"><br><strong>Color & Action</strong></td>
    <td width="33.33%" align="center"><img src="./assets/readme/examples/graphic-design.jpg" alt="Poster design" width="100%"><br><strong>Poster Design</strong></td>
  </tr>
  <tr>
    <td width="33.33%" align="center"><img src="./assets/readme/examples/dynamic-perspective.jpg" alt="Copyrighted character" width="100%"><br><strong>Copyrighted Character</strong></td>
    <td width="33.33%" align="center"><img src="./assets/readme/examples/scene-atmosphere.jpg" alt="Scene lighting" width="100%"><br><strong>Scene Lighting</strong></td>
    <td width="33.33%" align="center"><img src="./assets/readme/examples/character-design.jpg" alt="Character design" width="100%"><br><strong>Character Design</strong></td>
  </tr>
</table>

<p align="center"><sub>These images show the direction produced by the prompts. Results still vary with the model, canvas size, sampling settings, and seed.</sub></p>

### Wide-format examples

Wide images leave more room for setting, atmosphere, and layout, making them a good fit for wallpapers, covers, and banner art.

<table>
  <tr>
    <td width="100%" align="center"><img src="./assets/readme/examples/landscape-gothic-motion.webp" alt="Dynamic pose" width="100%"><br><strong>Dynamic Pose</strong></td>
  </tr>
  <tr>
    <td width="100%" align="center"><img src="./assets/readme/examples/landscape-graphic.webp" alt="Wide poster" width="100%"><br><strong>Wide Poster</strong></td>
  </tr>
  <tr>
    <td width="100%" align="center"><img src="./assets/readme/examples/landscape-sunflowers.webp" alt="Sunflower field" width="100%"><br><strong>Sunflower Field</strong></td>
  </tr>
  <tr>
    <td width="100%" align="center"><img src="./assets/readme/examples/landscape-moonlit-garden.webp" alt="Moonlit garden" width="100%"><br><strong>Moonlit Garden</strong></td>
  </tr>
</table>

## How it works

<p align="center">
  <img src="./assets/readme/workflow.svg" width="100%" alt="NPE in four steps">
</p>

NPE keeps four simple promises:

- **Your choices come first:** clearly stated subjects, counts, outfits, actions, text, and exclusions stay in place.
- **Feelings become visible:** words such as “dreamy” or “tense” turn into weather, distance, surfaces, movement, and light.
- **One clear direction:** story, framing, color, and light support the same focal point instead of fighting for attention.
- **Ready to use:** The result is a copy-ready Prompt with fitting positive quality tags.

## Three modes

| Mode | Invoke | Best for | What it does |
|:---|:---|:---|:---|
| **Lite** | `$npe-lite` | Fast idea checks | Keeps only the most useful details and reads 1–3 related notes only when needed. It still returns a complete Prompt. |
| **Standard** | `$npe` | Everyday creation; recommended | Reads the 2–6 notes that matter most, then brings story, setting, pose, color, and light together. |
| **X / EX** | `$npe-x` | Complex scenes, posters, and work you want to refine carefully | Reads all 22 core notes in order, then narrows them into one rich direction. It takes longer and keeps more connected detail. |

If you are unsure, use **`$npe`**. Pick Lite for a quick trial and X when you clearly want a fuller result.

## Choosing a host

Text ideas work in almost any AI tool that supports Agent Skills. For reference images, choose a model that can see images, read longer files, and follow formatting carefully. This README avoids fixed model-version recommendations so it does not become outdated every few months.

## What NPE draws from

The project includes 22 creative notes. They are working notes for NPE; you do not need to read them first.

| Area | Count | How it helps |
|:---|:---:|:---|
| Idea and direction | 4 | Understands what matters and finds a fitting mood and story. |
| Character and movement | 4 | Handles identity, clothing, pose, gesture, and objects. |
| Setting and camera | 4 | Arranges depth, viewpoint, framing, and breathing room. |
| Posters and sequences | 3 | Handles empty space, text placement, covers, and connected images. |
| Color and light | 4 | Chooses color roles, light sources, weather, and material response. |
| Prompt and quality | 3 | Shapes the V5 prompt and chooses fitting positive quality tags. |

Lite and Standard read only what the current image needs. X is the mode that reads all 22 notes.

### Optional artist selection

The project also includes researched notes for 40 artists, but this library stays off by default. It is used only when you clearly ask NPE to choose artists, keep an Artist Tag, or build an artist blend. NPE then selects 1–4 artists with distinct roles. One lead artist is preferred; supporting artists are added only when the image has a real gap to fill.

```text
$npe Choose artists for a mecha scout in jade rain and mist
```

You can also ask for recommendations without placing the Artist Tags in the final Prompt.

## Install

Download or clone this repository, then open a terminal at its root. It already contains the three skill folders: `npe`, `npe-lite`, and `npe-x`.

### Antigravity

Antigravity discovers `.agents/skills` inside a project, so no copying is needed:

1. Open the repository root in Antigravity.
2. Run `/skills` and confirm that `npe`, `npe-lite`, and `npe-x` appear.
3. Describe the image you want, or name the NPE mode in your request.

[Antigravity documentation](https://codelabs.developers.google.com/antigravity/how-to-create-agent-skills-for-antigravity-cli)

### Codex

Codex reads `.agents/skills` from the repository root. To use NPE only in this project, open the repository with Codex and type `$npe`, `$npe-lite`, or `$npe-x`.

To make the skills available in every project, copy them to your personal skills folder:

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

[Codex documentation](https://developers.openai.com/codex/skills)

### Claude Code

Claude Code uses `.claude/skills`. These commands install all three skills for the current project:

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

For personal installation, change the target to `~/.claude/skills/`. After installation, type `/npe` or simply describe the task and let Claude Code select the skill.

[Claude Code documentation](https://code.claude.com/docs/en/skills)

### Universal method

If your tool supports `SKILL.md` or the Agent Skills format:

1. Find its project or personal skills folder.
2. Copy the complete `npe`, `npe-lite`, and `npe-x` folders from `.agents/skills/`.
3. Keep the full folders, including `npe/references/`; copying only `SKILL.md` is not enough.
4. Restart the tool or refresh its skills list, then confirm that all three names appear.

If the tool accepts a custom skills path, point it directly at this repository's `.agents/skills` folder.

## Example

Start with one sentence:

```text
$npe A girl rides the last tram after rain while the neon city streams backward outside the window
```

You can also paste an old Prompt and ask NPE to keep the good parts while filling the weak ones. With a reference image, NPE can follow visible framing, color, light, and material cues.

The response looks like this:

````markdown
### Design

- A few lines describing the main idea.

### Prompt

```text
<a clean, ready-to-copy positive prompt arranged in readable sections>,

<positive quality tags chosen for this image>,
```

````

Paste **Prompt** into NovelAI V5's positive prompt box.

## Tips

- State what must stay and what must never appear.
- When you name a known character but do not specify an outfit, NPE keeps the character tag without inventing appearance, clothing, accessories, or other character-design terms. State the outfit clearly when you want a costume change.
- For multiple characters, state the count, relationship, and each person's action to reduce mixed attributes.
- When exact text matters, provide the wording separately and say where it should appear.
