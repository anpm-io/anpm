<p align="center">
  <strong>anpm</strong><br>
  <em>The package manager for AI agents</em>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/anpm-io"><img src="https://img.shields.io/npm/v/anpm-io?color=blue" alt="npm version"></a>
  <a href="https://www.npmjs.com/package/anpm-io"><img src="https://img.shields.io/npm/dm/anpm-io?color=green" alt="npm downloads"></a>
  <a href="https://github.com/anpm-io/anpm/blob/main/LICENSE"><img src="https://img.shields.io/github/license/anpm-io/anpm" alt="MIT License"></a>
</p>

---

Install, publish, and manage agent packages across every AI coding harness — Claude Code, Cursor, Codex, Gemini CLI, Windsurf, and more.

```bash
npm install -g anpm-io
anpm install @author/agent-name
```

```
  ✓ code-review installed  v2.1.0  by @gstack
    path: ~/.anpm/agents/gstack/code-review
    scope: global
    files: 12, symlinks: 5

    Included commands:
      /review — Review code changes
      /security-check — Run security audit

  💡 Usage: /review
```

---

## Why anpm

AI agents are scattered across repos, gists, and docs with no standard way to discover, install, or track them.

| Problem | anpm |
|---|---|
| Agents locked to one tool | Works on Claude Code, Cursor, Codex, Gemini CLI, Windsurf, Cline, RooCode |
| No distribution | `anpm install` — one command, done |
| No visibility | Built-in install counts, DAU, WAU tracking |
| No cloud deployment | `anpm deploy` to Anthropic Managed Agents |

---

## Quick Start

### Install an agent

```bash
# No global install needed
npx anpm-io install @author/agent-name

# Or install globally
npm i -g anpm-io
anpm install @author/agent-name
```

The agent is deployed to your harness immediately — skills, rules, commands, all wired up.

### Install from anywhere

```bash
# From the registry
anpm install @gstack/code-review

# From GitHub
anpm install github:user/repo

# From a local directory
anpm install ./my-agent

# Public agents — no login required
anpm install @tools/formatter
```

---

## For Agent Builders

### Create and publish

```bash
anpm create my-agent        # scaffold a new agent project
anpm publish                 # publish to the registry
anpm publish --patch         # bump version and publish
```

### Deploy to the cloud

```bash
anpm deploy --to anthropic   # deploy to Anthropic Managed Agents
```

### Package format (anpm.yaml)

```yaml
name: code-review
slug: code-review
description: Automated code review with security checks
version: 2.1.0
visibility: public
type: hybrid

# Cloud deployment config
agent:
  system: "You are a code reviewer..."
  tools:
    - Bash
    - Read
    - Grep
cloud:
  anthropic:
    model: claude-sonnet-4-6
```

---

## Commands

| Command | Description |
|---|---|
| `anpm install [slug]` | Install an agent (registry, git, or local) |
| `anpm search <keyword>` | Search the marketplace |
| `anpm publish` | Publish your agent |
| `anpm deploy` | Deploy to cloud (Anthropic Managed Agents) |
| `anpm create <name>` | Scaffold a new agent project |
| `anpm list` | List installed agents |
| `anpm status` | Show environment and agent status |
| `anpm update <slug>` | Update to latest version |
| `anpm run <harness>` | Run harness with isolated agent environment |
| `anpm link` | Link local agent for development |
| `anpm config` | Manage CLI configuration |

All commands support `--json` for structured output, making anpm fully scriptable by AI agents.

---

## How It Works

```
                     anpm install @team/agent
                             │
                  ╭──────────┴──────────╮
                  │    anpm Registry    │
                  │    (anpm.io)        │
                  ╰──────────┬──────────╯
                             │
                  ╭──────────┴──────────╮
                  │   anpm.yaml spec    │
                  │  (universal format) │
                  ╰──┬──────┬──────┬────╯
                     │      │      │
               ┌─────┴─┐ ┌─┴────┐ ┌┴──────┐
               │Claude │ │Cursor│ │Codex  │  + Gemini, Windsurf,
               │ Code  │ │      │ │       │    Cline, RooCode
               └───────┘ └──────┘ └───────┘
```

One spec. Every harness. anpm resolves the right format automatically.

---

## Environment Lockfile

Pin agent versions per-project, like `package.json` for agents:

```bash
anpm install @tools/formatter --save   # adds to anpm.yaml
anpm install                            # install all from anpm.yaml
anpm run claude                         # launch with only declared agents
```

---

## AI-Native

anpm is built for AI agents as first-class consumers. Structured JSON output, scriptable commands, and MCP server mode:

```bash
# AI agent searching for tools
anpm search "database migration" --json | jq '.results[].slug'

# AI agent installing what it needs
anpm install @tools/db-migrate --json
# → {"status":"ok","slug":"@tools/db-migrate","version":"1.0.0",...}

# MCP server mode
anpm mcp
```

---

## Supported Harnesses

| Harness | Skills | Rules | Commands | Agents |
|---|---|---|---|---|
| Claude Code | ✅ | ✅ | ✅ | ✅ |
| Cursor | ✅ | ✅ | ✅ | ✅ |
| Codex | ✅ | ✅ | ✅ | ✅ |
| Gemini CLI | ✅ | ✅ | ✅ | ✅ |
| Windsurf | ✅ | ✅ | ✅ | ✅ |
| Cline | ✅ | ✅ | ✅ | ✅ |
| RooCode | ✅ | ✅ | ✅ | ✅ |
| OpenCode | ✅ | ✅ | ✅ | ✅ |

---

## Open Source

The CLI and agent spec are open source (MIT). Build agents, publish them, self-host — no vendor lock-in.

[anpm.io](https://anpm.io) provides the hosted registry with:
- Agent marketplace and discovery
- Private agent hosting for organizations
- Usage analytics dashboard
- Cloud deployment to Anthropic Managed Agents

---

## Links

- [anpm.io](https://anpm.io) — Registry and dashboard
- [Getting Started](https://anpm.io/getting-started) — Step-by-step guide
- [npm package](https://www.npmjs.com/package/anpm-io)

---

<p align="center">
  <sub>MIT License</sub>
</p>
