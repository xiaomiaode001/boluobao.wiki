# Boluobao Wiki

![Boluobao — Redraw words, images, and data as warm visual stories](https://raw.githubusercontent.com/xiaomiaode001/boluobao/main/docs/showcase/boluobao-hero-16x9.webp)

**把文字、图片与数据，重新画成有温度的视觉故事。**<br>
**Redraw words, images, and data as warm visual stories.**

Boluobao 是一个兼容 Codex 与 Claude Code 的可调用视觉 Skill。它会先理解内容与叙事，再规划配图、封面、手写便签、图片重构、食物与场景、人物近景，以及轻量图表和表格。

Boluobao is an invokable visual Skill for Codex and Claude Code. It understands the content and narrative first, then plans editorial illustrations, social covers, handwritten notes, image reconstructions, food and scenes, close-up characters, and compact charts or tables.

## 从这里开始 / Start here

1. [安装 / Installation](Installation) — 新手可直接复制一段指令到 Codex。
2. [使用指南 / Usage Guide](Usage-Guide) — 了解自动规划、默认比例和交付内容。
3. [模式与案例 / Modes & Examples](Modes-and-Examples) — 浏览各类输出及真实展示。
4. [质量与校验 / Quality & Validation](Quality-and-Validation) — 查看评分、文字与数据保护规则。
5. [贡献指南 / Contributing](Contributing) — 提交规则、测试或文档改进。
6. [常见问题 / FAQ](FAQ) — 安装、工具、授权和调用问题。

## 三句开始使用 / Three prompts to begin

```text
使用 $boluobao 为这篇文章规划并生成配图。
使用 $boluobao 为我的内容生成社媒封面。
使用 $boluobao 重新设计这张图片，并保留主体关系。
```

```text
Use $boluobao to plan and create illustrations for this article.
Use $boluobao to create a social cover for my content.
Redesign this image with $boluobao while preserving the subject relationships.
```

## 稳定能力 / Stable capabilities

| 输入 / Input | 输出 / Output | 默认 / Default |
|---|---|---|
| 文章或段落 / Article or paragraph | 配图规划与系列图 / Illustration plan and image set | `16:9`, 最少必要张数 / minimum useful set |
| 标题与平台 / Title and platform | 原生构图社媒封面 / Native social cover | 通用 `4:5`; 指定平台用原生比例 |
| 用户图片 / Supplied image | 保留主体关系的风格重构 / Relationship-preserving reconstruction | 依输入与用途 / based on source and use |
| 精确文字 / Exact copy | 中英日及多语便签、封面文字 / Multilingual notes and cover text | 逐字校对 / character-by-character verification |
| 紧凑数据 / Compact data | 柱状图或表格 / Bar chart or table | 标签、数值和结构锁定 / protected labels, values, and structure |

当前稳定版本与下载见 [Releases](https://github.com/xiaomiaode001/boluobao/releases/latest)。完整项目说明见 [README](https://github.com/xiaomiaode001/boluobao#readme)。

See [Releases](https://github.com/xiaomiaode001/boluobao/releases/latest) for the current stable package and [README](https://github.com/xiaomiaode001/boluobao#readme) for the full project overview.

> 展示图仅用于本项目的效果说明；授权范围见 [ASSETS-LICENSE.md](https://github.com/xiaomiaode001/boluobao/blob/main/ASSETS-LICENSE.md)。 / Showcase media is provided only to demonstrate this project. See the asset notice for reuse terms.
