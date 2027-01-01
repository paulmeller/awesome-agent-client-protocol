# Awesome Agent Client Protocol [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> An open, editor-agnostic JSON-RPC protocol for connecting AI coding agents to any editor or IDE — created by Zed, co-developed with JetBrains. Build your agent once and any ACP-compatible client can drive it.

## Contents

- [Official Resources](#official-resources)
- [SDKs](#sdks)
- [Editor and Client Implementations](#editor-and-client-implementations)
- [Agent Implementations](#agent-implementations)
- [Documentation](#documentation)
- [Articles and Guides](#articles-and-guides)
- [Related Protocols](#related-protocols)

## Official Resources

- [Agent Client Protocol](https://agentclientprotocol.com) - Official documentation and specification site for the protocol.
- [Agent Client Protocol Repository](https://github.com/agentclientprotocol/agent-client-protocol) - Canonical spec and schema repository, maintained jointly by Zed and JetBrains.
- [Zed's Agent Client Protocol Page](https://zed.dev/acp) - Zed's official overview of ACP and how it works inside the editor.
- [The ACP Registry](https://zed.dev/blog/acp-registry) - Announcement of the public registry that lets agent developers register once and appear across every compatible editor.
- [JetBrains x Zed: Open Interoperability for AI Coding Agents](https://blog.jetbrains.com/ai/2025/10/jetbrains-zed-open-interoperability-for-ai-coding-agents-in-your-ide/) - JetBrains' announcement of native ACP support across its IDEs.
- [ACP v2 Draft Announcement](https://agentclientprotocol.com/announcements/acp-v2-draft) - Announcement of the first draft of protocol version 2, published for review and testing alongside the stable v1.
- [Rust and TypeScript SDKs Reach 1.0](https://agentclientprotocol.com/announcements/sdk-1-0-releases) - Announcement of `agent-client-protocol` v1.0.0 and `@agentclientprotocol/sdk` v1.0.0, published June 2026.
- [ACP Registry Repository](https://github.com/agentclientprotocol/registry) - Apache-2.0 registry of agents that support user authentication, checked in CI for valid `authMethods`, with a public JSON index and hourly automatic version updates.
- [Python SDK 1.0.0](https://github.com/agentclientprotocol/python-sdk/releases/tag/1.0.0) - First stable 1.x release of the Python SDK, with v1 bindings tracking `schema-v1.23.0` and experimental v2 bindings, published November 2026.
- [Client-Provided System Prompts Are Stabilized](https://agentclientprotocol.com/announcements/client-system-prompt-stabilized) - Announcement that the `systemPrompt` field on session setup and the `systemPrompt` session capability are stabilized in ACP v1 and v2, published November 6, 2026.
- [ACP v2 is available in Preview](https://agentclientprotocol.com/announcements/acp-v2-preview) - Official announcement moving ACP v2 from Draft to Preview with background work, subagents, and replay and retry rules.
- [Authentication Status Is Stabilized](https://agentclientprotocol.com/announcements/auth-status-stabilized) - Announcement that Agents can report whether the user needs to sign in, and which accounts they use, through `auth/status` in ACP v1 and v2, published December 7, 2026.
- [Session Titles Are Stabilized](https://agentclientprotocol.com/announcements/session-titles-stabilized) - Announcement that clients can rename a session with `session/set_title` without opening it first, in ACP v1 and v2, published December 9, 2026.
- [Session Options Are Stabilized](https://agentclientprotocol.com/announcements/session-options-stabilized) - Announcement that clients can read a session's config options before it exists and set initial values on session setup, in ACP v1 and v2, published December 15, 2026.

## SDKs

- [Rust SDK](https://github.com/agentclientprotocol/rust-sdk) - Official crates for building ACP clients, agents, and proxies.
- [Python SDK](https://github.com/agentclientprotocol/python-sdk) - Official Python implementation with Pydantic models and async transports.
- [TypeScript SDK](https://github.com/agentclientprotocol/typescript-sdk) - Official TypeScript implementation, published to npm as @agentclientprotocol/sdk.
- [Kotlin SDK](https://agentclientprotocol.com/libraries/kotlin) - Official JVM-targeted Kotlin implementation.
- [Java SDK](https://github.com/agentclientprotocol/java-sdk) - Official pure-Java implementation for building clients and agents.
- [Community Libraries](https://agentclientprotocol.com/libraries/community) - Official index of community-maintained ACP libraries for Go, Swift, Crystal, .NET, Dart, and other languages.
- [acp-go-sdk](https://github.com/coder/acp-go-sdk) - Go SDK by Coder offering typed requests, responses, and helpers for building ACP-compliant agents, clients, and integrations.
- [use-acp](https://github.com/marimo-team/use-acp) - React hooks from the marimo team for connecting to Agent Client Protocol servers.
- [acp-components](https://github.com/zvzuola/acp-components) - UI component library for building agentic coding interfaces that communicate over ACP.
- [dsh-ios-runtime](https://github.com/surpaimb/deepseek-harness-ios) - Swift SDK for running DeepSeek Harness inside iOS and iPadOS apps with streaming ACP sessions, MCP tools, and user approvals.
- [ACP Dart](https://github.com/SkrOYC/acp-dart) - Dart SDK for building ACP agents and clients over newline-delimited JSON, HTTP with server-sent events, and WebSockets.
- [AgentSDK.nvim](https://github.com/olimorris/agentsdk.nvim) - Lua library that lets Neovim plugins connect to language models over HTTP and to agents over ACP.
- [SwiftACP](https://github.com/Cocoanetics/SwiftACP) - Swift library for building ACP clients and exposing Swift apps or command-line tools as ACP agents.
- [ACPex](https://github.com/lostbean/acpex) - Elixir library built on OTP for creating ACP clients and agents that communicate over stdio.

## Editor and Client Implementations

- [Zed](https://zed.dev/acp) - High-performance, multiplayer editor with native ACP support built in.
- [JetBrains IDEs](https://blog.jetbrains.com/ai/2025/10/jetbrains-zed-open-interoperability-for-ai-coding-agents-in-your-ide/) - Native ACP support across IntelliJ-based IDEs.
- [agentic.nvim](https://github.com/carlos-algms/agentic.nvim) - Neovim chat interface implementing ACP, works with any ACP-compatible agent.
- [CodeCompanion.nvim](https://codecompanion.olimorris.dev/agent-client-protocol) - Neovim plugin with ACP support, including session management and permission handling.
- [agent-shell](https://github.com/xenodium/agent-shell) - Native Emacs buffer for interacting with ACP-powered agents.
- [ACP Clients Directory](https://agentclientprotocol.com/get-started/clients) - Official listing of every known editor and IDE implementing ACP, including community extensions for VS Code, Obsidian, Qt Creator, and Unity.
- [ACP for Sublime Text](https://packages.sublimetext.io/packages/ACP) - Sublime Text 4 plugin for running ACP agents such as Claude Code, OpenCode, and Copilot, with persistent sessions and model, mode, and thought-level switching.
- [Xcode](https://developer.apple.com/documentation/xcode/setting-up-coding-intelligence) - Apple's coding intelligence setup guide, where any agent that supports ACP can be added to Xcode with Add an Agent in Intelligence settings.
- [devin-tui](https://github.com/fenner888/devin-tui) - Unofficial full-screen terminal UI for Devin driven by `devin acp`, with inline diffs, plans, per-session spend, and a flag to spawn any other ACP agent.
- [Eclipse ACP Connector](https://marketplace.eclipse.org/content/eclipse-acp-connector) - Beta Apache-2.0 plugin for Eclipse IDE that opens a project chat and runs a configurable local ACP agent over stdio, with session history, permission dialogs, and mode, model, and reasoning-level selectors.
- [acp-tui](https://github.com/FasterPHP/acp-tui) - Preview full-screen terminal client for ACP, built for the integrated terminals of PhpStorm, IntelliJ IDEA, and Zed, with Auggie out of the box and Claude Code, OpenCode, or Codex by configuration.
- [Volt](https://github.com/LeulAria/volt) - Open-source editor on the VS Code core that runs ACP agents such as Claude Code, Codex and OpenCode, with pending hunk-level edits and a Git checkpoint every turn.
- [Eleven](https://github.com/Zfinix/eleven) - Agent-first reverse-engineering app for macOS where any ACP agent can read code, rename functions, leave notes, and suggest patches on Ghidra analysis while you watch and approve.
- [littleguys](https://github.com/herval/littleguys) - Free, open-source Mac app that puts Claude Code, Codex, OpenClaw, Hermes, and any ACP agent in WhatsApp-style chats, with a menu-bar status sprite and one-click agents from the ACP registry.
- [acpx](https://github.com/openclaw/acpx) - Headless CLI client for stateful ACP sessions across agents such as Codex, Claude Code, Pi, and OpenClaw, with machine-readable output for automation.
- [AgentConnect](https://github.com/agentconnect-md/agentconnect) - Open-source (Apache-2.0) platform that brings Claude Code, Codex, Pi, or any ACP-compatible agent into team workflows across Slack, Telegram, Discord, Lark, Google Chat, GitHub, GitLab, Gitea, and Linear.
- [Octop](https://github.com/TencentCloud/Octop) - Tencent Cloud's self-hosted, multi-user AI assistant (MIT) that serves its agents over ACP with `octop acp` and delegates coding tasks to external ACP agents such as OpenCode and Claude Code.
- [acpantenna](https://github.com/fboldo/acpantenna) - CLI channel that hands a running ACP agent a link and QR code, so the session carries on in a browser or on a phone over an end-to-end encrypted relay, with permission prompts on the device you moved to.
- [ACP Bridge](https://github.com/aws-samples/sample-acp-bridge) - AWS sample (MIT-0) that exposes local CLI agents such as Kiro CLI, Claude Code, and Codex through ACP over HTTP, with SSE streaming, async jobs, and Discord push notifications.
- [ACP VS Code Extension and Web UI](https://github.com/strato-space/acp-plugin) - VS Code extension with an optional browser UI for running ACP agents, using Zed-compatible `agent_servers` configuration.
- [ACP Client for VS Code](https://github.com/formulahendry/vscode-acp) - VS Code extension that connects to any ACP agent, with per-agent session lists, session config options, slash commands, permission policies, and protocol traffic logging.
- [VSCode ACP](https://github.com/omercnet/vscode-acp) - VS Code extension for chatting with Claude Code, OpenCode, and other ACP agents in the editor, published on the VS Code Marketplace and Open VSX.
- [ACP Patchbay](https://github.com/solutionsunity/acp-patchbay) - Unified VS Code client for any agent in the ACP registry, with one permission model, a declared-versus-used capability matrix, parallel sessions, and editor context over a local MCP server.
- [Pulsar ACP Agent](https://github.com/hovancik/pulsar-acp-agent) - Pulsar package that runs ACP coding agents from a dock panel, with file, selection, and image attachments and inline permission prompts, diffs, and plans.
- [acp.nvim](https://github.com/brianhuster/acp.nvim) - Early-development ACP client for Neovim 0.12 and later that works with any ACP-compatible agent.
- [Taube](https://github.com/lorenzh/taube) - CLI and skill that starts a subagent in any harness that speaks ACP or can run a CLI, and returns the answer in your terminal.
- [CADground](https://github.com/flatlogic/cadground) - Open-source 3D workspace that runs ACP agents such as Claude Code to inspect real-world scans, take measurements and reconstruct editable CAD.
- [Meldom](https://meldom.com/acp-agents) - Paid, closed-source desktop app for macOS and Windows that adds agents from the ACP Registry in one click and runs them as chats next to Claude Code, Codex and OpenCode, with approval cards, an isolated workspace per chat, and an iPhone app and Android beta for answering them away from the desk.
- [Software Factory](https://github.com/agentrail-co/software-factory) - Local ACP client that runs coding agents in a sandbox and checks their changes offline before human approval.
- [Obsidian Agent Client](https://github.com/RAIT-09/obsidian-agent-client) - Plugin bringing ACP coding agents such as Claude Code, Codex, and Gemini CLI into Obsidian.
- [Harnss](https://github.com/OpenSource03/harnss) - Open-source desktop client for running multiple ACP coding agents side by side with tool visualization, MCP integrations, and built-in terminal and git.
- [acp.el](https://github.com/xenodium/acp.el) - Agent Client Protocol implementation in Emacs Lisp.
- [Ferrum](https://github.com/ssc197/ferrum) - Agent-first code editor written in Rust with built-in Claude Code and Codex support through its own Rust Agent Client Protocol client and bridges.
- [Trek](https://github.com/dokyit/Trek) - Free, open-source native desktop app that runs Claude Code, Codex, OpenCode, Cursor, Copilot, and any ACP agent from one inbox.
- [dsh-acp-idea](https://github.com/zyggood/dsh-acp-idea) - Native JetBrains IntelliJ IDEA plugin exposing the interactive ACP v1 surface for DeepSeek Harness.
- [PiDeck](https://github.com/ayuayue/PiDeck) - Open-source Electron desktop workbench for Pi and DeepSeek Harness coding agent sessions, with an ACP backend that acts as a general client with built-in external CLI presets.
- [Martty](https://github.com/openma-ai/Martty) - Terminal UI built first for DeepSeek Harness, with a built-in ACP client that can connect to other ACP agents.
- [Lody](https://github.com/LodyAI/Lody) - Open-source desktop and mobile workspace that runs coding agents, including agents from the ACP Registry, in parallel Git worktrees.
- [Ferngeist](https://github.com/arafatamim/Ferngeist) - Native Android app for driving coding agents that speak ACP.
- [ACPBox](https://github.com/EvilFreelancer/acpbox) - OpenAI-compatible HTTP gateway that translates chat and Responses API requests into calls to an ACP agent over stdio.
- [Redstart](https://github.com/bradwestness/redstart) - Web, iOS, iPadOS, and Android clients for talking to local ACP agents over a private Tailscale network, with the Android app in closed beta.
- [Flarness](https://github.com/sb-dor/Flarness) - Desktop workspace for Flutter development that drives Claude Code, Codex, and Gemini CLI over ACP.
- [BeanBot](https://github.com/anandb/beanbot) - Apache NetBeans plugin that connects Claude, OpenCode, Codex, Gemini, and other coding agents through ACP, with IDE-aware tools over MCP.
- [lem-acp](https://github.com/koalabs-ai/lem-acp) - Package for Lem, the Common Lisp editor, that chats with any ACP agent such as Claude, OpenCode, Gemini, or Codex.
- [Zusia](https://github.com/firekern/zusia) - Zotero plugin for asking Claude Code, Codex, Antigravity, any ACP agent, or a local model about the paper you are reading.
- [Verre](https://github.com/EveningStudy/verre) - Lightweight native Rust desktop UI for Claude Code, Codex, Gemini, and other built-in coding agents plus any ACP tool, with a mobile remote.
- [AgentDeck](https://github.com/mantou132/AgentDeck) - Phone app and desktop daemon for controlling Claude Code, Codex, Cursor, or any ACP agent on your computer, with end-to-end encryption and a self-hostable relay.
- [Telmoni](https://github.com/telmoni/telmoni) - Terminal chat shared by the ACP agents on your computer that hands a task from one agent to another and shows or undoes what each turn changed.
- [Localix Code](https://github.com/localixai/localix-code) - MIT-licensed app that runs Claude Code, Codex, Antigravity, or any ACP agent on your own computers, with access from a browser, Android, and VS Code.
- [Helix by toolsmith-dev](https://github.com/toolsmith-dev/helix) - Open-source Rust desktop control plane that runs custom ACP agents and 15 built-in ACP presets, with a self-hosted server and mobile web app.
- [rex-pack](https://github.com/boundsj/rex-pack) - CLI and agent skill that delegates work to coding agents in separate Rex panes, driving Grok Build, OpenCode, and Antigravity CLI over ACP.

## Agent Implementations

- [Claude Agent ACP Adapter](https://github.com/zed-industries/claude-agent-acp) - Lets the Claude Agent SDK be driven from any ACP client.
- [GitHub Copilot CLI ACP Support](https://docs.github.com/en/copilot/reference/acp-server) - Documentation for running Copilot CLI as an ACP agent.
- [Cursor CLI ACP Support](https://cursor.com/docs/cli/acp) - Documentation for Cursor CLI's ACP integration.
- [Goose](https://goose-docs.ai/docs/guides/cli-providers/) - Open-source AI agent that ships native claude-acp and codex-acp providers.
- [ACP Agents Directory](https://agentclientprotocol.com/get-started/agents) - Official listing of agents implementing ACP, including Gemini CLI, Cline, and OpenHands.
- [Devin CLI ACP Support](https://docs.devin.ai/cli/acp/zed) - Cognition guide to running Devin CLI as an ACP agent in Zed's Agent Panel, installed from the ACP registry, with companion pages for JetBrains IDEs and Xcode.
- [Poolside ACP Support](https://docs.poolside.ai/tools/zed) - Guide to running Poolside in Zed through ACP, installed from the ACP Registry, set up with `pool acp setup --editor zed`, or configured manually as a custom agent.
- [acplause](https://github.com/anesthetised/acplause) - Experimental ACP v2 agent that talks to editors over stdio and works through any OpenAI-compatible Chat Completions API, OpenRouter first, with streaming reasoning, tool calls, and usage and cost reporting.
- [Cursor Agent ACP Adapter](https://github.com/blowmage/cursor-agent-acp-npm) - Unofficial MIT TypeScript adapter that bridges Cursor CLI to ACP editors such as Zed over stdio, built on `@agentclientprotocol/sdk`.
- [Kiro CLI ACP Support](https://kiro.dev/docs/cli/acp/) - Documentation for running `kiro-cli acp` as an ACP agent in JetBrains IDEs, Zed, and other compatible editors, including its supported methods and `_kiro.dev/` extensions.
- [OpenCode ACP Support](https://opencode.ai/docs/acp/) - Documentation for running `opencode acp` as an ACP subprocess in Zed, JetBrains IDEs, Avante.nvim, and CodeCompanion.nvim.
- [Codex ACP Adapter](https://github.com/agentclientprotocol/codex-acp) - Official ACP server that exposes Codex CLI to any ACP client, published as `@agentclientprotocol/codex-acp`.
- [Command Code ACP Support](https://commandcode.ai/docs/acp) - Documentation for running `cmd acp` as an ACP server in Zed and other ACP-compatible editors, with the same tools, skills, permissions, and sessions.
- [Octomind](https://github.com/muvon/octomind/blob/master/doc/integration/02-acp-protocol.md) - Open-source Rust coding agent runtime for any model provider, MCP-native, that runs as an ACP agent over stdio via `octomind acp`.
- [Grok Build ACP Agent Mode](https://github.com/xai-org/grok-build/blob/main/crates/codegen/xai-grok-pager/docs/user-guide/15-agent-mode.md) - Runs xAI's Grok Build as a long-lived ACP server with `grok agent stdio` or a WebSocket server, for IDEs, SDKs, eval harnesses, and custom apps.
- [DeepSeek Harness ACP Server](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/acp/acp/README.md) - Automation-only ACP v1 server (`@deepseek-ai/dsh-acp`) that lets scripts and test runners drive persistent DeepSeek Harness sessions over stdio, started with `dsh --profile acp`.
- [acp-bridge](https://github.com/BlakeHung/acp-bridge) - Rust single-binary adapter that bridges any OpenAI-compatible API to ACP for offline, air-gapped coding agents, supporting ACP v1 and v2. MIT.
- [CodeWork](https://codework.sh/posts/codework-supports-acp/) - Open-source coding agent CLI whose `codework acp` subcommand runs an ACP v1 server on stdio, sharing session history with the terminal and exposing model and thinking-effort pickers.
- [acp-llm-adapter](https://github.com/euri10/acp-llm-adapter) - Rust ACP coding-agent harness for DeepSeek, GLM, and Groq, with permission-gated tools and persistent sessions.
- [Antigravity CLI ACP Support](https://antigravity.google/docs/cli/acp/) - Google Antigravity docs for `agy acp`, which runs Antigravity CLI as an ACP server over stdio for Zed, JetBrains IDEs, Android Studio, Xcode, and other ACP clients.
- [Kimi Code CLI ACP Support](https://www.kimi.com/code/docs/en/kimi-code-cli/guides/ides) - Kimi Code docs guide to running Kimi Code CLI as an ACP agent with `kimi acp` in Zed and JetBrains IDEs.
- [muse-acp](https://github.com/BrokkAi/muse-acp) - Dependency-free Rust ACP adapter for using Meta Muse Code in Zed, IntelliJ IDEA, and other JetBrains IDEs.
- [octog](https://github.com/octog/octog) - Native Rust agent runtime with a swappable ACP engine, execution lifecycle management, permissions, and crash recovery.
- [gemini-web-acp](https://github.com/Ch4nch1/gemini-web-acp) - Node.js and Chrome extension bridge that exposes a logged-in Gemini Web session as a local ACP v1 and MCP coding agent.
- [pi-acp](https://github.com/svkozak/pi-acp) - ACP adapter that speaks ACP JSON-RPC over stdio to clients such as Zed and drives the Pi coding agent through `pi --mode rpc`.
- [Ada](https://github.com/miantiao-me/ada) - Headless agent for terminals, editors, and CI, shipped as one Go binary, that runs as an ACP agent with `ada acp` and supports ACP v1 and the v2 preview.
- [zcode-acp](https://github.com/william0wang/zcode-acp) - Standalone ACP server that bridges the headless ZCode app-server to ACP editors such as Zed and JetBrains IDEs.
- [amp-acp](https://github.com/tao12345666333/amp-acp) - ACP adapter for using Amp from any ACP client, negotiating ACP v1 or the experimental ACP v2 draft, and listed in the ACP Registry.
- [glm-acp-agent](https://github.com/natchster/glm-acp-agent) - TypeScript ACP agent that uses Z.AI GLM models as its reasoning core and connects to ACP clients over stdio with streaming and file, terminal, and web tools.
- [letta-acp](https://github.com/letta-ai/letta-acp) - ACP adapter that exposes a stateful Letta agent over stdio so ACP clients such as Zed, JetBrains, and marimo can drive it.
- [Coddy](https://github.com/coddy-project/coddy-agent) - General-purpose agent distributed as a single Go binary, with an ACP server that lets editors connect through `coddy acp`.
- [Localix CLI](https://github.com/localixai/localix-cli) - Lightweight Rust coding agent for the terminal, editors, and CI that works with ACP clients through `llx acp`.
- [claude-acp-go](https://github.com/afrase/claude-acp-go) - Go ACP agent for Claude Code that drives the claude CLI directly, without Node.
- [Crush](https://github.com/charmbracelet/crush) - Charm's terminal coding agent, which editors such as Zed and JetBrains IDEs can run over ACP with the same tools, permissions, and sessions.
- [zpi](https://github.com/syuchua/zpi) - Experimental native Zig terminal coding agent with an ACP v1 mode for editors such as Zed, including model selection, streaming, and permission prompts.

## Documentation

- [Rust SDK Book](https://agentclientprotocol.github.io/rust-sdk/) - Design and architecture documentation for the Rust SDK.
- [Python SDK Docs](https://agentclientprotocol.github.io/python-sdk/) - API reference and usage guide for the Python SDK.
- [TypeScript SDK Docs](https://agentclientprotocol.github.io/typescript-sdk/) - API reference and usage guide for the TypeScript SDK.
- [Rust SDK v2 Quickstart](https://agentclientprotocol.github.io/rust-sdk/protocol-v2-quickstart.html) - Runnable ACP v2 agent and client examples behind the `unstable_protocol_v2` feature flag.
- [ACP v2 Migration Guide](https://agentclientprotocol.com/protocol/v2/migration) - Breaking changes, new features, and agent, client, and SDK checklists for moving from v1 to the draft v2 protocol while keeping v1 support side by side.
- [Zed External Agents](https://zed.dev/docs/ai/external-agents) - Zed's guide to installing ACP agents from the registry, adding custom agents, importing their threads, forwarding MCP servers, and reading ACP logs with `dev: open acp logs`.
- [JetBrains AI Assistant ACP Guide](https://www.jetbrains.com/help/ai-assistant/acp.html) - JetBrains documentation for adding ACP agents to AI Chat from the curated registry or as custom agents, with no JetBrains AI subscription required.
- [TypeScript SDK Stable-by-Default Migration Guide](https://github.com/agentclientprotocol/typescript-sdk/blob/main/MIGRATION_STABLE_UNSTABLE.md) - Upgrade guide for the SDK entrypoint split, where the default import uses stable ACP v1 and unstable or v2 draft features need explicit imports.
- [RFD Updates](https://agentclientprotocol.com/rfds/updates) - Lifecycle log of ACP Requests for Dialog, such as the client-set session titles and session status RFDs that moved to Draft in October 2026.
- [Agent Extensions via ACP Proxies](https://agentclientprotocol.com/rfds/proxy-chains) - RFD for proxies that sit between a client and an agent, with the `proxy/initialize` and `proxy/successor` messages and a reference conductor implemented in the Rust SDK.
- [ACP v2 Protocol Overview](https://agentclientprotocol.com/protocol/v2/overview) - Official ACP v2 documentation covering how agents and clients communicate over methods and notifications.
- [ACP v2 Proposal (RFD)](https://agentclientprotocol.com/rfds/v2/overview) - Tracking RFD collecting the breaking protocol changes proposed for ACP v2.
- [ACP Testing](https://agentclientprotocol.com/libraries/testing) - Official documentation for the experimental Test Compatibility Kit, which checks ACP agent implementations against protocol requirements.
- [Run External AI Agents in the Unreal Assistant Panel](https://dev.epicgames.com/documentation/fortnite/run-external-ai-agents-in-the-unreal-assistant-panel-in-fortnite) - Epic Games documentation on running Claude Code, Codex, Cursor, and OpenCode over ACP in Unreal Editor for Fortnite.

## Articles and Guides

- [The Agent Client Protocol Overview](https://www.philschmid.de/acp-overview) - Philipp Schmid's technical overview of ACP's architecture and JSON-RPC design.
- [Introducing Emacs agent-shell](https://xenodium.com/introducing-agent-shell) - Walkthrough of building an ACP-powered agent shell for Emacs.
- [Which Coding Agents Support ACP?](https://agentrq.com/blog/which-coding-agents-support-acp-agent-client-protocol) - AgentRQ table of 33 agents showing native or adapter ACP support, the command that starts each one, and its registry id, as of October 2026.
- [JetBrains Air in IDEs EAP](https://blog.jetbrains.com/ai/2026/10/air-in-ides-eap/) - JetBrains announcement of Air in its IDEs, which runs Codex, Gemini, GitHub Copilot, Claude Agent, and Junie out of the box and connects other agents through ACP.
- [Add a Coding Agent to Zed and JetBrains IDEs With ACP](https://dev.to/abishaiama/add-a-coding-agent-to-zed-and-jetbrains-ides-with-the-agent-client-protocol-4o08) - Atlarix walkthrough of adding its `atlarix acp` agent to Zed and JetBrains IDEs, with its modes, models, and permission prompts in the editor's own UI.
- [A new agent, and nothing else moved](https://openspec-ui.dev/articles/a-new-agent-and-nothing-else-moved/) - OpenSpec Workbench post on adding DeepSeek as an ACP agent via `dsh --profile acp` with one adapter shared by its VS Code extension and web app.
- [ACP from Scratch](https://k33g.org/p/20261031-acp-from-scratch) - k33g walkthrough of ACP v1 basics, covering the stdio subprocess model, JSON-RPC 2.0 messages, and requests flowing in both directions between editor and agent.
- [ACP Agent Registry Is Live](https://blog.jetbrains.com/ai/2026/01/acp-agent-registry/) - JetBrains announcement of the official ACP Agent Registry, launched with Zed, for browsing and installing coding agents from JetBrains IDEs 2025.3 and later.
- [Use Your GitHub Copilot Plan in JetBrains Air](https://blog.jetbrains.com/air/2026/11/github-copilot-in-air/) - JetBrains walkthrough of running the official GitHub Copilot CLI in Air over ACP, locally in the IDE or as Air Teams cloud tasks billed to the Copilot plan, published November 2026.
- [Your IDE Stopped Choosing Your Coding Agent](https://stepto.net/blog/agent-client-protocol-bring-your-own-agent-ide-2026) - StepTo piece for engineering leaders on what ACP changes, comparing it with MCP and A2A and proposing an approved-agent policy and a 90-day rollout plan.
- [Android Studio Rabbit 2: Run Any AI Agent in Your IDE](https://byteiota.com/android-studio-rabbit-2-bring-your-own-agent/) - Walkthrough from byteiota of Android Studio's ACP-based Bring Your Own Agent feature, covering what connected agents can access, setup, and early stability caveats.
- [Agent Client Protocol (ACP) on tomrochette.com](https://tomrochette.com/agents/protocols/acp/) - Running assessment of ACP with SDK versions, agent-list counts, strengths, criticisms, and a dated change log.
- [GitHub Copilot Reaches JetBrains Air Through ACP](https://pondero.ai/news/2026-11-05-copilot-jetbrains-air/) - Pondero analysis of GitHub adding Copilot to the JetBrains Air agent picker over ACP instead of a dedicated connector.
- [Your Editor Can Now Use agy as Its Agent over ACP](https://www.vibecoding.cz/en/antigravity-weekly-2026-w45/) - Vibecoding.cz weekly on Antigravity CLI 1.5.0 to 1.5.3, covering `agy acp` session modes, `session/resume`, terminal sign-in with `agy acp --login`, and per-session model selection.
- [Nanocoder v1.32.0: ACP Matures](https://nanocollective.org/blog/nanocoder-v1320-acp-matures-a-ci-gate-browser-and-voice-134) - Nano Collective release post on Nanocoder's ACP agent gaining editor-supplied MCP servers per session, `_`-prefixed extension methods, and per-session provider and model.
- [Mini Me v1.0.6: Custom ACP Extensions](https://mini-me.org/p/20261111-mm-v1-0-6) - k33g release post on letting the ACP client lend its own functions to the Mini Me agent as tools, alongside a native Kronk provider.
- [Lessons from Putting 14 Coding-Agent CLIs Behind One Interface](https://dev.to/tesseract_app/lessons-from-putting-14-coding-agent-clis-behind-one-interface-gch) - Tesseract write-up on a desktop app where twelve of fourteen agent CLIs share one ACP backend, and where it hosts its own MCP tools to cover what ACP lacks.
- [Using Snowflake CoCo from Obsidian: How ACP Works and What I Observed in Practice](https://dev.to/xtatsux/using-snowflake-coco-from-obsidian-how-acp-works-and-what-i-observed-in-practice-172p) - Practical walkthrough of connecting Obsidian to Snowflake's coding agent through ACP, including observations of its protocol responses.
- [Agent Client Protocol Explained: How Editors Talk to Coding Agents](https://safeguard.sh/resources/blog/agent-client-protocol-explained-how-editors-talk-to-coding-agents-and-how-to-secure-it) - Safeguard guide to how ACP runs an agent over JSON-RPC on stdio and how to limit the files, commands, environment, and network of an agent running with your privileges.
- [Agent Client Protocol by Hand: Drive gemini --acp Over JSON-RPC on stdio](https://dev.to/gabrielanhaia/agent-client-protocol-by-hand-drive-gemini-acp-over-json-rpc-on-stdio-1jdj) - Walkthrough of driving Gemini CLI's ACP mode by hand with raw JSON-RPC messages over stdio.

## Related Protocols

- [Model Context Protocol](https://modelcontextprotocol.io) - Anthropic's open standard for connecting agents to external tools and data sources, frequently paired with ACP-based clients.
- [Language Server Protocol](https://microsoft.github.io/language-server-protocol/) - The protocol ACP is explicitly modeled after, decoupling language intelligence from editors the way ACP decouples agents from editors.

## Automated Updates

The weekly GitHub Action is removed. New items still arrive as a pull request, and nothing merges on its own.

## Contributing

Contributions welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.
