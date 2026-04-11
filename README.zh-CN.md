<p align="center">
  <img src="logo.png" alt="anpm" width="120">
</p>

<h1 align="center">anpm</h1>

<p align="center">
  [English](README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | **中文**
</p>

<p align="center">
  <strong>AI 智能体的包管理器。</strong><br>
  一行命令安装，一条指令发布到 8+ 个 AI 工具。
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/anpm-io"><img src="https://img.shields.io/npm/v/anpm-io?color=blue&label=npm" alt="npm version"></a>
  <a href="https://www.npmjs.com/package/anpm-io"><img src="https://img.shields.io/npm/dm/anpm-io?color=green&label=downloads" alt="npm downloads"></a>
  <a href="https://github.com/anpm-io/anpm"><img src="https://img.shields.io/github/stars/anpm-io/anpm?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/anpm-io/anpm/blob/main/LICENSE"><img src="https://img.shields.io/github/license/anpm-io/anpm" alt="MIT License"></a>
</p>

<br>

## 安装并使用智能体

\`\`\`bash
npm i -g anpm-io
anpm install @acme/code-reviewer
\`\`\`

\`\`\`
  ✓ code-reviewer 已安装  v1.2.0  作者 @acme
    作用域: 全局 | 文件: 5, 符号链接: 2

    包含的命令:
      /review    — 审查代码变更
      /suggest   — 建议改进方案

  💡 用法: /review
\`\`\`

就这么简单。该智能体可在 Claude Code、Cursor、Codex、Gemini CLI 以及其他 4 个工具中运行 —— 无需额外配置。

\`\`\`bash
# 从 GitHub 安装 —— 任何包含 .claude/ 或 anpm.yaml 的仓库
anpm install github:user/repo

# 从本地目录安装
anpm install ./my-agent

# 已有 .claude 文件？用 anpm 管理它们
anpm adopt ./my-project/.claude

# 在隔离环境中运行智能体
anpm run claude --with @acme/code-reviewer

# 自动检查更新
anpm update
  ↑ @acme/code-reviewer 1.2.0 → 1.3.0
\`\`\`

## 发布并触达用户

\`\`\`bash
anpm create my-agent
anpm publish
\`\`\`

\`\`\`
  ✓ 已发布 @you/my-agent v1.0.0
  ✓ 可用平台: Claude Code、Cursor、Codex、Gemini CLI +4
\`\`\`

一次发布。任何支持工具上的用户都可以立即安装。

\`\`\`bash
# 推送更新
anpm publish --patch
  ✓ v1.0.0 → v1.0.1

# 查看安装量和版本
anpm info @you/my-agent
  @you/my-agent  v1.0.1  作者 @you
  安装量: 1,234

  近期版本:
    v1.0.1 (04/10) — 修复边界情况处理
    v1.0.0 (04/01)

# DAU、WAU、版本覆盖 → 网页仪表板
#   https://anpm.io/dashboard
\`\`\`

## 为什么选择 anpm

AI 智能体分散在各个仓库、代码片段和博客文章中。没有标准的方式来安装、共享或追踪它们。

| 没有 anpm | 使用 anpm |
|---|---|
| 克隆仓库、复制文件、手动配置 | \`anpm install @author/agent\` |
| 仅在一个工具上运行 | 可在 8+ 个 AI 工具上运行 |
| 不知道谁在使用你的智能体 | 安装统计、版本追踪、仪表板 |
| 共享 = "复制这个文件夹" | 共享 = \`anpm install @you/agent\` |
| 更新 = 重新下载并覆盖 | \`anpm update\` |
| 现有的 .claude 文件无人管理 | \`anpm adopt\` 将它们纳入管理 |

## 支持的平台

| AI 工具 | Skills | Rules | Commands | Agents |
|---|---|---|---|---|
| **Claude Code** | ✅ | ✅ | ✅ | ✅ |
| **Cursor** | ✅ | ✅ | ✅ | ✅ |
| **Codex CLI** | ✅ | ✅ | ✅ | ✅ |
| **Gemini CLI** | ✅ | ✅ | ✅ | ✅ |
| **Windsurf** | ✅ | ✅ | ✅ | ✅ |
| **Cline** | ✅ | ✅ | ✅ | ✅ |
| **RooCode** | ✅ | ✅ | ✅ | ✅ |
| **OpenCode** | ✅ | ✅ | ✅ | ✅ |

## 工作原理

\`\`\`
                     anpm install @team/agent
                             │
                  ╭──────────┴──────────╮
                  │    anpm Registry    │
                  │     (anpm.io)      │
                  ╰──────────┬──────────╯
                             │
              ┌──────────────┼──────────────┐
              │              │              │
        ╭─────┴─────╮ ╭─────┴─────╮ ╭──────┴──────╮
        │  Claude   │ │  Cursor   │ │   Codex,    │
        │  Code     │ │  Windsurf │ │   Gemini,   │
        │           │ │  Cline    │ │   Roo ...   │
        ╰───────────╯ ╰───────────╯ ╰─────────────╯
\`\`\`

一个规范。所有工具。anpm 负责连接适配。

## 环境锁定文件

按项目固定智能体版本，类似于 agents 的 \`package-lock.json\`：

\`\`\`bash
anpm install @tools/formatter --save   # 添加到 anpm.yaml
anpm install                            # 从锁定文件安装全部
anpm run claude                         # 仅使用声明的智能体启动
\`\`\`

## 所有命令

| 命令 | 说明 |
|---|---|
| \`anpm install [slug]\` | 安装智能体（registry、GitHub 或本地） |
| \`anpm publish\` | 发布到 registry |
| \`anpm create <name>\` | 创建新的智能体项目骨架 |
| \`anpm search <query>\` | 搜索市场 |
| \`anpm update <slug>\` | 更新到最新版本 |
| \`anpm info <slug>\` | 查看智能体详情和安装量 |
| \`anpm status\` | 显示环境和已安装的智能体 |
| \`anpm adopt <path>\` | 将现有的 .claude 文件纳入 anpm 管理 |
| \`anpm list\` | 列出已安装的智能体 |
| \`anpm run <tool>\` | 在隔离的智能体环境中启动 |
| \`anpm diff <slug>\` | 比较本地与 registry 版本 |
| \`anpm link\` | 链接本地智能体用于开发 |
| \`anpm deploy\` | 部署到云服务商 |

所有命令都支持 \`--json\` 输出结构化数据。

## 开源

MIT 许可证。无供应商锁定。

[anpm.io](https://anpm.io) 上的托管 registry 提供：
- 智能体市场和发现
- 组织私有智能体
- 安装和使用分析仪表板

## 链接

- [anpm.io](https://anpm.io) —— Registry 和市场
- [Getting Started](https://anpm.io/getting-started) —— 分步指南
- [npm package](https://www.npmjs.com/package/anpm-io) —— \`npm i -g anpm-io\`

---

<p align="center">
  <sub>MIT License &copy; 2025-present anpm contributors</sub>
</p>
