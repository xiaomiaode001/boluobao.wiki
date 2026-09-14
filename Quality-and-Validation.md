# 质量与校验 / Quality & Validation

Boluobao 使用 20 分制进行人工可读与机器可检的双重收口。金标模式目标为 `19/20`，仍在校准的复杂场景最低目标为 `18/20`，任何低于 `17/20` 的结果都不应交付。

Boluobao closes each task with a human-readable and machine-checkable 20-point rubric. Gold-standard modes target `19/20`; complex scene modes under calibration target at least `18/20`; no result below `17/20` should be delivered.

## 基础评分 / Base rubric

每项 `0–2` 分：

Each criterion is scored `0–2`:

1. 主体与语义准确 / subject and semantic fidelity
2. 构图与叙事层级 / composition and narrative hierarchy
3. 线条与轮廓角色 / line character and contour roles
4. 纸张、彩铅与物理媒介感 / paper, colored pencil, and physical-media feel
5. 受控不规则感 / controlled imperfection
6. 留白与密度 / whitespace and density
7. 文字与批注融合 / text and annotation integration
8. 颜色与对比 / palette and contrast
9. 模式专属结构 / mode-specific structure
10. 排除项与交付卫生 / exclusions and delivery hygiene

## 模式门槛 / Mode gates

- 文章配图：命题必须能对应原文，不能凭空加强结论。
- 社媒封面：每个平台独立构图；标题逐字准确，信息流在缩略图尺寸仍清楚。
- 便签：中文重心和字宽、英文倾斜与 x-height、日文假名与附加符号分别校对。
- 图表：标签、值、单位、顺序、柱高、基线和映射全部锁定。
- 表格：表头、行列、单元格归属、值、单位和顺序全部锁定。
- 图片重构：主体数量、身份、姿态、视角、接触与辨识特征保持。

- Editorial: every proposition must map back to the source without strengthening the claim.
- Covers: each platform is recomposed; exact titles and feed-size hierarchy are mandatory.
- Notes: verify Chinese centers and widths, English slant and x-height, and Japanese kana and marks independently.
- Charts: lock labels, values, units, order, bar height, baseline, and mapping.
- Tables: lock headers, rows, columns, cell ownership, values, units, and order.
- Reconstruction: preserve count, identity, pose, viewpoint, contact, and diagnostic features.

## 精确文字回退 / Exact-copy fallback

```text
初次生成 → 逐字校对 → 最多一次局部修正
      正确 → 交付 exact
      仍错 → 文章/封面/便签交付 blank-fallback
      数据仍错 → fail，不交付近似版本
```

## 本地验证 / Local validation

从仓库根目录运行：

Run from the repository root:

```powershell
python -X utf8 scripts/validate_package.py
```

macOS / Linux:

```bash
python3 -X utf8 scripts/validate_package.py
```

校验器会检查 YAML 与 Markdown 引用、金标样张、品牌资源、内容映射、图片比例、重复哈希、禁止的中间目录、包体上限和 Claude Code 兼容层。

The validator checks YAML and Markdown references, gold samples, brand resources, content maps, image ratios, duplicate hashes, forbidden intermediate directories, package size, and the Claude Code adapter.

完整规则位于主仓库的 [`references/`](https://github.com/xiaomiaode001/boluobao/tree/main/references)；机器可读调用测试位于 [`assets/tests/invocation-cases.json`](https://github.com/xiaomiaode001/boluobao/blob/main/assets/tests/invocation-cases.json)。
