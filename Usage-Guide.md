# 使用指南 / Usage Guide

## 调用方式 / Invocation

安装后可显式写 `$boluobao`，也可以使用自然语言隐式调用：

After installation, invoke `$boluobao` explicitly or use a natural-language request:

```text
为我的内容进行配图。
为这篇文章生成封面。
帮我将这个图片用 boluobao 进行设计。
```

```text
Create illustrations for my content.
Create a cover for this article.
Redesign this image with boluobao.
```

## 自动规划 / Automatic planning

当输入是文章或段落时，Boluobao 会先输出并执行一份内容映射：

For article or paragraph input, Boluobao first prepares and follows a content map:

- 内容角色 / source role
- 建议张数 / recommended image count
- 每张叙事命题 / visual proposition for each image
- 比例与像素尺寸 / ratio and pixel dimensions
- 必须保留的短文字 / locked short copy

未指定数量时，只选择覆盖叙事所需的最少张数，默认最多 5 张。不会为了填满版面给每个段落机械配图。

When no count is specified, it selects the smallest set that covers the narrative, with a default maximum of five. It does not illustrate every paragraph mechanically.

## 默认比例 / Default ratios

| 用途 / Use | 默认 / Default |
|---|---|
| 正文配图 / Editorial illustration | `16:9` |
| 通用社媒封面 / Generic social cover | `4:5` |
| 公众号封面 / WeChat cover | `2.35:1` |
| 小红书封面 / Xiaohongshu cover | `3:4` |
| X 封面 / X cover | `5:2` |

指定平台时会分别原生重构，而不是把同一母版裁切、拉伸或加黑边。

Named-platform outputs are recomposed natively instead of cropping, stretching, padding, or letterboxing one master image.

## 精确文字和数据 / Exact text and data

精确文字执行“生成 → 逐字校对 → 最多一次局部修正”。如果第二次仍错误，文章配图、封面和便签交付无字留白版，并另外返回经校验的正确文字；受保护数据仍有错误时不交付近似图表。

Exact copy follows “generate → proofread character by character → at most one surgical correction.” If the second result is still wrong, article, cover, and note modes return a blank writing-zone fallback plus verified copy. Protected-data graphics fail rather than deliver an approximation.

## 图片重构 / Image reconstruction

风格转换不是简单叠加滤镜。系统会锁定主体数量、身份或角色、姿态、视角、重叠关系和辨识特征，再用纸张、墨线、彩铅、留白与受控不规则感重新构图。

Reconstruction is not a filter overlay. It locks subject count, identity or role, pose, viewpoint, overlap order, and diagnostic features before rebuilding the image with paper, ink, colored pencil, whitespace, and controlled imperfection.

## 最终交付 / Delivery contract

每张成品同时返回：

Each accepted result includes:

| 字段 / Field | 含义 / Meaning |
|---|---|
| `source_role` | 对应段落或内容角色 / mapped source role |
| `visual_proposition` | 画面要表达的叙事命题 / visual proposition |
| `anchor_state` | 主体与关键关系状态 / anchor preservation status |
| `ratio`, `pixel_dimensions` | 比例和实际像素 / ratio and actual pixels |
| `exact_text_status` | 精确文字校验状态 / exact-copy status |
| `data_verification_status` | 数据校验状态 / data verification status |
| `rubric_score` | 20 分质量评分 / score out of 20 |
| `absolute_path` | 最终成品绝对路径 / absolute final path |

默认只保留验收后的最终成品；候选稿、局部修正稿和生成缓存不会复制到项目输出目录。

By default, only accepted final artwork is retained. Candidates, correction drafts, and generator caches are not copied into the project output directory.
