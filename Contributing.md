# 参与贡献 / Contributing

欢迎提交能够提高复用性、稳定性和可验证性的改进。v1 已冻结画风模式；新的贡献应优先解决真实、可复现的调用失败，而不是无限增加风格分支。

Contributions that improve reuse, stability, and verification are welcome. The v1 style modes are frozen; changes should address real, reproducible invocation failures instead of adding endless style branches.

## 适合贡献的内容 / Good contribution areas

- 可复现的调用失败与最小测试案例
- 文字、数据、比例或主体保持的校验改进
- 更清楚的新手安装和跨平台文档
- 不改变视觉身份的规则去重与上下文精简
- 拥有明确发布权利的测试素材

- Reproducible invocation failures with minimal test cases
- Better validation for text, data, ratios, or subject preservation
- Clearer beginner and cross-platform documentation
- Rule deduplication and context reduction without changing the visual identity
- Test media with clear publication rights

## 提交前 / Before opening a pull request

1. 阅读主仓库的 [CONTRIBUTING.md](https://github.com/xiaomiaode001/boluobao/blob/main/CONTRIBUTING.md)。
2. 不要在 Skill 包内加入 `output/`、`working/`、`candidate/` 或生成缓存。
3. 不要加入第三方字体、未授权图片、在世艺术家的复制性提示或来源不明的素材。
4. 更新相关测试清单、索引和变更记录。
5. 运行包校验，确保零错误。

1. Read the repository [CONTRIBUTING.md](https://github.com/xiaomiaode001/boluobao/blob/main/CONTRIBUTING.md).
2. Do not add `output/`, `working/`, `candidate/`, or generator caches to the Skill package.
3. Do not add third-party fonts, unlicensed images, prompts that copy a living artist, or assets of unknown origin.
4. Update the relevant test manifest, index, and changelog.
5. Run package validation with zero errors.

```powershell
python -X utf8 scripts/validate_package.py
git status --short
```

## Pull Request 说明 / Pull request notes

请说明问题、可复现指令、修改范围、验证结果和素材权利。视觉规则改动应附修改前后的同构测试，而不是只提供主观评价。

Describe the problem, reproducible prompt, scope, validation result, and asset rights. Visual-rule changes should include matched before-and-after tests instead of subjective preference alone.

提交问题或提案： [Issues](https://github.com/xiaomiaode001/boluobao/issues) · [Pull Requests](https://github.com/xiaomiaode001/boluobao/pulls)
