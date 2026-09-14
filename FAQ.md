# 常见问题 / FAQ

## Boluobao 是图片模型吗？ / Is Boluobao an image model?

不是。它是面向 Codex 与 Claude Code 的视觉工作流 Skill，负责内容理解、构图、风格规则、文字与数据校验、质量评分和交付。实际像素生成需要运行环境提供图像生成或编辑工具。

No. It is a visual workflow Skill for Codex and Claude Code. It handles content interpretation, composition, style rules, text and data verification, scoring, and delivery. Pixel generation requires an image tool in the active environment.

## 必须写 `$boluobao` 吗？ / Must I type `$boluobao`?

不必须。显式名称最稳定，但“为我的内容进行配图”“为这篇文章生成封面”“帮我将这个图片用 boluobao 进行设计”等自然语言也可以触发。

No. The explicit name is the most deterministic, but natural-language requests such as “create illustrations for my content” or “redesign this image with boluobao” are also supported.

## 为什么默认不为每段配图？ / Why not illustrate every paragraph?

图片应承担叙事作用。系统会选择覆盖观点转折、机制解释或核心场景所需的最少张数，默认最多 5 张，避免重复画面稀释文章。

Images should carry narrative work. The planner selects the smallest set needed for key turns, mechanisms, or scenes, with a default maximum of five, avoiding repetitive visuals.

## 可以指定平台和比例吗？ / Can I specify a platform or ratio?

可以。未指定时，正文配图为 `16:9`，通用封面为 `4:5`。指定公众号、小红书或 X 时，会使用平台原生比例分别重构。你也可以直接提供像素尺寸。

Yes. Editorial images default to `16:9` and generic covers to `4:5`. WeChat, Xiaohongshu, and X requests use native recomposition. You may also provide exact pixel dimensions.

## 文字生成错了怎么办？ / What happens when generated text is wrong?

系统最多执行一次局部修正。仍错误时，文章、封面和便签会交付无字留白版与正确文字，不会把近似文字冒充成品；数据图若仍有保护字段错误则直接失败。

The workflow allows at most one surgical correction. Persistent copy errors return a blank writing-zone fallback plus verified text for article, cover, and note modes. Protected-data graphics fail rather than pass an approximation.

## 会保存所有中间稿吗？ / Are all drafts retained?

不会。默认只把验收后的成品复制到任务输出目录；候选稿和修正过程不作为交付物保留。不会递归删除共享生成器缓存，也不会碰以前已经交付的任务。

No. Only accepted final artwork is copied into the task output directory. Candidate and correction drafts are not deliverables. Shared generator caches are never recursively deleted, and earlier delivered tasks remain untouched.

## 是否复刻特定插画家的风格？ / Does it copy a specific illustrator's style?

不会。项目受到手写、手绘记录日常的创作观念启发，但将纸感、笔触、留白和手账叙事抽象为独立规则，并以自己的参考集校准。项目与任何被提及的艺术家不存在官方合作或授权关系。

No. The project is informed by the broader practice of handwritten, hand-drawn everyday observation, but turns paper, marks, whitespace, and journal storytelling into an independent system calibrated against its own references. It is not affiliated with or endorsed by any mentioned artist.

## 可以商用吗？ / Can I use it commercially?

代码、规则、配置和原创文档采用 Apache-2.0；`assets/tests/` 生成测试图采用 CC BY 4.0。品牌资源、展示素材和原始参考图有独立条款。请先阅读 [LICENSE](https://github.com/xiaomiaode001/boluobao/blob/main/LICENSE) 与 [ASSETS-LICENSE.md](https://github.com/xiaomiaode001/boluobao/blob/main/ASSETS-LICENSE.md)。输出图片的权利还取决于输入素材、生成工具和使用场景。

Code, rules, configuration, and original documentation use Apache-2.0; generated test images under `assets/tests/` use CC BY 4.0. Brand assets, showcases, and original references have separate terms. Read the project licenses first. Rights in generated output also depend on the inputs, generation tool, and intended use.

## 如何报告问题？ / How do I report a problem?

请提交 [Issue](https://github.com/xiaomiaode001/boluobao/issues)，附可复现指令、模式、预期与实际结果、比例、质量评分及可公开的样张。不要上传敏感或无授权素材。

Open an [Issue](https://github.com/xiaomiaode001/boluobao/issues) with a reproducible prompt, mode, expected and actual behavior, ratio, rubric score, and a publishable sample. Do not upload sensitive or unlicensed media.
