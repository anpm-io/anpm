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

Install, publish, and deploy AI agent packages. Works locally with Claude Code, Cursor, Codex, and 5+ other harnesses — or deploy to the cloud with Anthropic Managed Agents.

```bash
npm install -g anpm-io
anpm install @author/agent-name
```

```
  ✓ customer-support installed  v1.0.0  by @acme
    path: ~/.anpm/agents/acme/customer-support
    scope: global
    files: 8, symlinks: 3

    Included commands:
      /support — Handle customer inquiries
      /escalate — Escalate complex issues

  💡 Usage: /support
```

---

## Why anpm

AI agents are scattered across repos, gists, and docs with no standard way to discover, install, or track them.

| Problem | anpm |
|---|---|
| Agents locked to one platform | Works across 8+ local harnesses and cloud deployment |
| No distribution | `anpm install` — one command, done |
| No visibility | Built-in install counts, DAU, WAU tracking |
| No cloud option | `anpm deploy` to Anthropic Managed Agents |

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

The agent is ready immediately — skills, rules, commands, all wired up.

### Install from anywhere

```bash
# From the registry
anpm install @acme/customer-support

# From GitHub
anpm install github:user/repo

# From a local directory
anpm install ./my-agent

# Public agents — no login required
anpm install @tools/data-pipeline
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

Deploy your agent to Anthropic Managed Agents for always-on, serverless execution — no local harness needed.

```bash
anpm deploy --to anthropic
```

```yaml
# anpm.yaml — cloud deployment config
name: customer-support
slug: customer-support
description: AI-powered customer support agent
version: 1.0.0

agent:
  system: "You are a customer support agent..."
  tools:
    - computer
    - text_editor
cloud:
  anthropic:
    model: claude-sonnet-4-6
    networking: unrestricted
```

Managed Agents can handle any task — customer support, research, data analysis, content generation, workflow automation, and more.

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
              ┌──────────────┼──────────────┐
              │              │              │
        ╭─────┴─────╮ ╭─────┴─────╮ ╭──────┴──────╮
        │   Local   │ │   Local   │ │    Cloud    │
        │  Harness  │ │  Harness  │ │   Deploy    │
        │           │ │           │ │  (Managed   │
        │ Claude,   │ │ Cursor,   │ │   Agents)   │
        │ Codex,    │ │ Windsurf, │ │             │
        │ Gemini    │ │ Cline ... │ │  Anthropic  │
        ╰───────────╯ ╰───────────╯ ╰─────────────╯
```

One spec. Local or cloud. anpm handles the rest.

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
anpm search "customer support" --json | jq '.results[].slug'

# AI agent installing what it needs
anpm install @acme/support-bot --json
# → {"status":"ok","slug":"@acme/support-bot","version":"1.0.0",...}

# MCP server mode
anpm mcp
```

---

## Supported Platforms

### Local Harnesses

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

### Cloud Providers

| Provider | Deploy | Status |
|---|---|---|
| Anthropic Managed Agents | ✅ | Available |
| OpenAI | — | Planned |
| Google | — | Planned |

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
