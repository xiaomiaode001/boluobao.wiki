# 安装 / Installation

## Codex：直接复制指令（推荐） / Paste into Codex (recommended)

新手不需要下载 ZIP、打开终端或寻找 Skills 目录。把下面整段内容复制到 Codex：

Beginners do not need to download a ZIP, open a terminal, or locate the Skills directory. Paste either complete prompt into Codex.

```text
请使用内置的 $skill-installer，从 GitHub 仓库 https://github.com/xiaomiaode001/boluobao 的仓库根目录安装 Skill，安装名称保持为 boluobao。目标位置使用当前用户的 $CODEX_HOME/skills；如果没有设置 CODEX_HOME，则使用 ~/.codex/skills。安装前先检查目标目录：如果 boluobao 已经存在，不要覆盖、删除或修改其中内容，只报告当前状态并告诉我安全更新方式。安装完成后验证 SKILL.md，并告诉我从下一轮开始如何使用 $boluobao。
```

English copy-ready prompt:

```text
Use the built-in $skill-installer to install the Skill from the repository root of https://github.com/xiaomiaode001/boluobao, keeping the installed name as boluobao. Install it under the current user's $CODEX_HOME/skills, or ~/.codex/skills when CODEX_HOME is not set. Check the destination first: if boluobao already exists, do not overwrite, delete, or modify it; report its status and explain the safe update path. After installation, validate SKILL.md and tell me how to use $boluobao from the next turn.
```

安装完成后，从下一轮开始使用 `$boluobao`。如果仍未显示，请新建或重启一次 Codex 会话。

Use `$boluobao` from the next turn. If it is not listed yet, start a new Codex session once.

## Codex：手动安装 / Manual installation

### Windows PowerShell

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.codex\skills" | Out-Null
git clone --depth 1 https://github.com/xiaomiaode001/boluobao.git "$env:USERPROFILE\.codex\skills\boluobao"
python -X utf8 "$env:USERPROFILE\.codex\skills\boluobao\scripts\validate_package.py"
```

### macOS / Linux

```bash
mkdir -p "$HOME/.codex/skills"
git clone --depth 1 https://github.com/xiaomiaode001/boluobao.git "$HOME/.codex/skills/boluobao"
python3 -X utf8 "$HOME/.codex/skills/boluobao/scripts/validate_package.py"
```

如果设置了自定义 `CODEX_HOME`，请替换示例中的默认目录。目标目录已经存在时不要重复克隆。

If `CODEX_HOME` points elsewhere, replace the default path. Do not clone again when the destination already exists.

## 更新 / Update

Windows PowerShell:

```powershell
git -C "$env:USERPROFILE\.codex\skills\boluobao" pull --ff-only
python -X utf8 "$env:USERPROFILE\.codex\skills\boluobao\scripts\validate_package.py"
```

macOS / Linux:

```bash
git -C "$HOME/.codex/skills/boluobao" pull --ff-only
python3 -X utf8 "$HOME/.codex/skills/boluobao/scripts/validate_package.py"
```

## Claude Code

在仓库根目录启动 Claude Code，可直接使用项目级 `/boluobao`。如需在所有项目中使用，从仓库根目录运行：

Start Claude Code in the repository root to use project-scoped `/boluobao`. For user-wide access, run from the repository root:

```powershell
python -X utf8 scripts/sync_claude_skill.py --install-user
python -X utf8 scripts/sync_claude_skill.py --install-user --check
```

macOS / Linux 使用 `python3 -X utf8`。同步目标为 `~/.claude/skills/boluobao/`。拉取新版后重新执行第一条命令。

On macOS or Linux, use `python3 -X utf8`. The target is `~/.claude/skills/boluobao/`; re-run the first command after pulling an update.

## 依赖与权限 / Dependencies and permissions

- Skill 本身不需要 npm、pip 包或第三方字体。
- 图片像素生成需要当前 Codex 或 Claude Code 环境提供可用的图片生成或编辑工具。
- 安装器可能请求联网和写入个人 Skills 目录的权限；请确认目标是本项目仓库和预期目录。

- The Skill itself needs no npm package, pip package, or third-party font.
- Pixel output requires an image-generation or image-editing tool in the active environment.
- The installer may request network and user-Skills-directory access; verify the repository and destination before approving.

遇到问题请先查看 [FAQ](FAQ)，再提交 [Issue](https://github.com/xiaomiaode001/boluobao/issues)。
