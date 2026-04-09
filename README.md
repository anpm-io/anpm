<p align="center">
  <img src="logo.png" alt="anpm" width="120">
</p>

<h1 align="center">anpm</h1>

<p align="center">
  <strong>The package manager for AI agents.</strong><br>
  Install, publish, and deploy agents across Claude Code, Cursor, Codex, Gemini CLI, and more — in one command.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/anpm-io"><img src="https://img.shields.io/npm/v/anpm-io?color=blue&label=npm" alt="npm version"></a>
  <a href="https://www.npmjs.com/package/anpm-io"><img src="https://img.shields.io/npm/dm/anpm-io?color=green&label=downloads" alt="npm downloads"></a>
  <a href="https://github.com/anpm-io/anpm"><img src="https://img.shields.io/github/stars/anpm-io/anpm?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/anpm-io/anpm/blob/main/LICENSE"><img src="https://img.shields.io/github/license/anpm-io/anpm" alt="MIT License"></a>
</p>

<br>

```bash
npm install -g anpm-io
anpm install @author/agent-name
```

```
  ✓ customer-support installed  v1.0.0  by @acme
    scope: global | files: 8, symlinks: 3

    Included commands:
      /support   — Handle customer inquiries
      /escalate  — Escalate complex issues

  💡 Usage: /support
```

<br>

## The Problem

AI agents are the new building blocks of software — but there's no standard way to share them.

Skills, rules, and agent configs are scattered across repos, gists, and blog posts. Every team reinvents the wheel. There's no `npm install` for agents.

**anpm fixes this.** One registry. One install command. Works everywhere.

## Features

**Cross-platform agent packages** — One `anpm.yaml` spec works across 8+ AI coding tools. Write once, install anywhere.

**One-command install** — `anpm install @team/agent` pulls skills, rules, slash commands, and configs. No manual copy-paste.

**Registry & discovery** — Search and browse agents at [anpm.io](https://anpm.io). Install counts, version history, org scoping.

**Cloud deployment** — `anpm deploy --to anthropic` ships your agent to Anthropic Managed Agents. Serverless, always-on.

**Version locking** — Pin agent versions per-project in `anpm.yaml`, like `package.json` for agents.

**AI-native CLI** — Every command supports `--json` output. Agents can search, install, and manage other agents programmatically.

## Quick Start

### Use an agent

```bash
# No global install needed
npx anpm-io install @author/agent-name

# Or install globally
npm i -g anpm-io
anpm install @author/agent-name
```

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

### Build and publish an agent

```bash
anpm create my-agent        # scaffold a new agent project
anpm publish                 # publish to the registry
anpm publish --patch         # bump version and publish
```

## Supported Platforms

### Local AI Coding Tools

| Harness | Skills | Rules | Commands | Agents |
|---|---|---|---|---|
| **Claude Code** | ✅ | ✅ | ✅ | ✅ |
| **Cursor** | ✅ | ✅ | ✅ | ✅ |
| **Codex CLI** | ✅ | ✅ | ✅ | ✅ |
| **Gemini CLI** | ✅ | ✅ | ✅ | ✅ |
| **Windsurf** | ✅ | ✅ | ✅ | ✅ |
| **Cline** | ✅ | ✅ | ✅ | ✅ |
| **RooCode** | ✅ | ✅ | ✅ | ✅ |
| **OpenCode** | ✅ | ✅ | ✅ | ✅ |

### Cloud Deployment

| Provider | Status |
|---|---|
| **Anthropic Managed Agents** | Available |
| OpenAI | Planned |
| Google | Planned |

## How It Works

```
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
        │   Local   │ │   Local   │ │    Cloud    │
        │  Harness  │ │  Harness  │ │   Deploy    │
        │           │ │           │ │             │
        │ Claude,   │ │ Cursor,   │ │  Anthropic  │
        │ Codex,    │ │ Windsurf, │ │  Managed    │
        │ Gemini    │ │ Cline ... │ │  Agents     │
        ╰───────────╯ ╰───────────╯ ╰─────────────╯
```

One agent spec. Local or cloud. anpm handles the wiring.

## Cloud Deployment

Deploy your agent to Anthropic Managed Agents for always-on, serverless execution:

```bash
anpm deploy --to anthropic
```

```yaml
# anpm.yaml
name: customer-support
slug: customer-support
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

## Environment Lockfile

Pin agent versions per-project, like `package-lock.json` for agents:

```bash
anpm install @tools/formatter --save   # adds to anpm.yaml
anpm install                            # install all from lockfile
anpm run claude                         # launch with only declared agents
```

## AI-Native

anpm is built for AI agents as first-class consumers — structured output, scriptable commands, and MCP server mode:

```bash
# Search programmatically
anpm search "customer support" --json | jq '.results[].slug'

# Install with structured response
anpm install @acme/support-bot --json
# → {"status":"ok","slug":"@acme/support-bot","version":"1.0.0",...}

# Run as MCP server
anpm mcp
```

## All Commands

| Command | Description |
|---|---|
| `anpm install [slug]` | Install an agent (registry, GitHub, or local) |
| `anpm search <query>` | Search the agent marketplace |
| `anpm publish` | Publish your agent to the registry |
| `anpm deploy` | Deploy to Anthropic Managed Agents |
| `anpm create <name>` | Scaffold a new agent project |
| `anpm list` | List installed agents |
| `anpm update <slug>` | Update an agent to latest version |
| `anpm status` | Show environment and agent status |
| `anpm run <harness>` | Launch harness with isolated agent env |
| `anpm info <slug>` | View agent details and metadata |
| `anpm diff <slug>` | Compare local vs registry version |
| `anpm link` | Link local agent for development |
| `anpm config` | Manage CLI configuration |

All commands support `--json` for structured output.

## Open Source

The CLI and agent spec are fully open source under the MIT license. No vendor lock-in.

The hosted registry at [anpm.io](https://anpm.io) provides:
- Agent marketplace and discovery
- Private agents for organizations
- Install and usage analytics
- Cloud deployment management

## Links

- [anpm.io](https://anpm.io) — Registry and marketplace
- [Getting Started](https://anpm.io/getting-started) — Step-by-step guide
- [npm package](https://www.npmjs.com/package/anpm-io) — `npm i -g anpm-io`

---

<p align="center">
  <sub>MIT License &copy; 2025-present anpm contributors</sub>
</p>
