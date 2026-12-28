---
title: LLM frontends
tags:
  - bookmarks
created: 2026-12-26, 16:19:50
modified: 2026-12-28, 11:38:01
---

# LLM frontends

> Chat, general tasks, and coding agents

- [Hermes agent](https://hermes-agent.nousresearch.com/)
- [Lemonade](https://lemonade-server.ai/)
- [Linger](https://github.com/simplexai-labs/linger): Linger is An Open-Source Personal Agent That Runs Fully on Your PC.
- [OpenLumara](https://github.com/Rose22/openlumara): OpenLumara is a modular, token-efficient AI harness/UI written from scratch in Python.
- [OpenWebUI](https://github.com/open-webui/open-webui) : User-friendly AI Interface supporting multiple backends.
  - [oikb](https://github.com/open-webui/oikb) : Keep your Open WebUI Knowledge Bases in sync.
- [TinyWebUI](https://github.com/TinySuiteHQ/TinyWebUI): A small, local-first chat workspace for any OpenAI-compatible model, with MCP tools.
- [Unsloth desktop](https://unsloth.ai/docs/desktop): Unsloth Desktop is a free, open-source app for running and training AI models on your own local hardware.

## Coding agents

- [Codewhale](https://codewhale.net/): open-source agent for terminal, web, and desktop.
- [mini swe agent](https://mini-swe-agent.com/): a minimalist agent for coding
- [Minimax code](https://github.com/MiniMax-AI/minimax-code) by Minimax
- [GitHub Copilot](https://github.com/features/copilot) by GitHub / Microsoft
- [OpenCode](https://opencode.ai/) and [OpenChamber](https://openchamber.dev/)
- [pi coding agent](https://pi.dev/): a minimalist agent. See also [oh-my-pi](https://github.com/can1357/oh-my-pi) for a preconfigured pi agent
- [Qwen code](https://github.com/qwenLM/qwen-code) by Qwen

### Deepseek harness

[Deepseek harness (DSH)](https://www.deepseek.com/harness/) is the official harness for Deepseek and supports other backends.

- [Deepseek plugins](https://deepseekplugin.com/)
- [Open Plugin Market](https://dshopen.org/)

---

- [dsh-context](https://github.com/bowenliang123/dsh-context) : context insight and management
- [dsh-deep-whale](https://github.com/Small-tailqwq/dsh-deep-whale) : Whale-chan theme
- [dsh-market](https://github.com/dsh-market/dsh-market) : Plugin market inside DeepSeek Harness
- [dsh-pet](https://github.com/PC2005-cloud/dsh-pet) : Desktop companion
- [dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI) : DSH's officially top-recommended TUI plugin

## MCP servers

> The [Model Context Protocol](https://en.wikipedia.org/wiki/Model_Context_Protocol) (MCP) is an open standard and open-source framework introduced by Anthropic in November 2024 to standardize the way artificial intelligence (AI) systems like large language models (LLMs) integrate and share data with external tools, systems, and data sources.

- [Awesome MCP Servers](https://mcpservers.org/)
- [DuckDuckGo MCP server](https://github.com/nickclyde/duckduckgo-mcp-server)
- [Julia mcp](https://github.com/aplavin/julia-mcp) : MCP server for persistent Julia sessions
- [Kaimon.jl](https://github.com/kahliburke/Kaimon.jl) : MCP server giving AI agents full access to Julia's runtime via a live Gate.
- [xerj](https://github.com/xerj-org/xerj) : AI search engine and MCP server for bots and agents.

## Skills

> [Agent skills](https://agentskills.io/) are a lightweight, open format for extending AI agent capabilities with specialized knowledge and workflows. Skills are contextual and auto-loaded based on your conversation. When a request matches a skill's triggers, the agent loads and applies the relevant skill to provide accurate, up-to-date guidance.

You can find a skill via `npx skills find <name>` and install it via `npx skills add <name>`

- [figures4papers](https://github.com/ChenLiu-1996/figures4papers) : Agent skills with Python scripts to make high-quality figures for publications
- [obsidian-skills](https://github.com/obsidianmd/obsidian-skills) : Teach your agent to use [Obsidian](../obsidian.md) CLI.
- [inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill) : Agent skill for hill-climbing local LLM serving speed (decode, speculative decoding, prefill, KV, startup, TTFT) on any hardware and quantization.
- [cloudflare skills](https://github.com/cloudflare/skills): telling AI agents how to use cloudflare tools ans services.

### Julia

Running Julia code in with persistent Julia session(s) (with `Revise.jl`) to save package loading and JIT compilation time.

- [JuliaDaemon.jl](https://github.com/KristofferC/JuliaDaemon.jl): installs a `jld` skill for AI agents.
- [repld](https://github.com/Beforerr/repld) : stateful and persistent REPL-like kernel for fast incremental iteration.
