# Codex EchoInk Lite

Codex EchoInk Lite is an Obsidian desktop plugin for using Codex inside a vault without the knowledge-base automation layer from the original EchoInk plugin.

It keeps the everyday agent workflow: chat in the sidebar, choose a workspace, attach notes and files, inspect process cards, queue follow-up turns, use selected-text writing actions, and generate local Agent chat reviews.

[中文说明](README_CN.md)

## What This Lite Version Includes

- Codex sidebar chat powered by the local Codex CLI app-server.
- Session-scoped workspaces, so ordinary chat turns run in the folder you choose.
- File and note attachments for per-turn context.
- Agent / Plan mode controls, reasoning effort, service tier, permissions, and model selection.
- Process timeline cards for reasoning, commands, file changes, tool calls, and touched files.
- Turn queue for ordinary chat sessions.
- Workspace resource controls for Codex plugins, MCP servers, and skills.
- Optional custom OpenAI Responses API-compatible providers.
- Selected-text writing actions: rewrite, expand, continue, and translate to English.
- Agent chat weekly review reports with Markdown and HTML output.
- Windows-friendly Codex/OpenCode executable detection.

## What Was Removed

This fork intentionally removes the knowledge-base product surface:

- No persistent Knowledge channel.
- No `/ask`, `/init`, `/check`, `/maintain`, `/outputs`, `/journal`, `/inbox`, or `/history` knowledge commands.
- No LLM Wiki initialization or maintenance workflow.
- No Raw/Wiki/Inbox dashboard.
- No knowledge-base scheduled maintenance.
- No knowledge-base weekly review.

Some internal source modules from the upstream project are still present so the codebase remains easy to compare and maintain, but the Lite plugin does not register or expose the knowledge-base UI.

## Install

Download the latest release:

[Codex EchoInk Lite v0.7.3](https://github.com/pengivy1990/codex-echoink-lite/releases/tag/v0.7.3)

Manual install:

1. Create this folder in your vault:

   `.obsidian/plugins/codex-echoink-lite/`

2. Copy these release files into that folder:

   - `main.js`
   - `manifest.json`
   - `styles.css`

3. Restart Obsidian.
4. Enable `Codex EchoInk Lite` in Community plugins.

You can also download `codex-echoink-lite-0.7.3.zip` from the release and extract it into `.obsidian/plugins/`.

## Requirements

- Obsidian desktop.
- Codex CLI installed and logged in.
- Windows, macOS, or Linux supported by Codex CLI.
- Optional: OpenCode CLI if you want to use the settings detection and OpenCode-related configuration fields.

On Windows, this Lite version prefers the real executable paths when available:

- Codex: `@openai/codex-win32-x64/.../codex.exe`
- OpenCode: `opencode-ai/bin/opencode.exe`

This avoids Electron spawning issues that can happen with npm `.cmd` shim scripts.

## Quick Start

1. Open Obsidian settings and enable `Codex EchoInk Lite`.
2. Open the Codex sidebar from the ribbon or command palette.
3. Create or select a chat session.
4. Pick a workspace folder when prompted.
5. Send a message, attach notes/files as needed, and let Codex work in that workspace.

While a turn is running, type another request and enqueue it. The queue is scoped to the current chat session and runs one item at a time.

## Writing Actions

The writing harness is available from editor commands when enabled in settings.

Supported actions:

- Rewrite selected text.
- Expand selected text.
- Continue from selected text.
- Translate selected text to English.

Quality modes:

- Fast
- Quality
- Strict

The writing actions can show an inline candidate that you accept with `Enter` or cancel with `Esc`.

## Agent Chat Review

The Review settings tab can generate Agent chat weekly reports.

Lite keeps Agent chat reviews only. Knowledge-base reviews are disabled because the knowledge-base feature set is not part of this fork.

Outputs are written to the configured `outputs` folder as Markdown and HTML.

## Privacy And Permissions

Codex EchoInk Lite runs local child processes from Obsidian:

- Codex CLI app-server for chat and agent turns.
- Optional OpenCode CLI detection/configuration.

It does not require storing an OpenAI API key by default when using Codex login. If you configure custom providers, provider settings are stored in the plugin data file inside your vault.

The plugin can ask Codex to read, edit, and run commands in the workspace you choose. Review the permission mode before sending a task.

## Development

```bash
npm install
npm run typecheck
npm run build
```

Package release files:

```bash
npm run package
```

The package script writes:

- `release/codex-echoink-lite/main.js`
- `release/codex-echoink-lite/manifest.json`
- `release/codex-echoink-lite/styles.css`
- `release/codex-echoink-lite-0.7.3.zip`

## Credits

This Lite fork is based on [AKin-lvyifang/codex-echoink](https://github.com/AKin-lvyifang/codex-echoink).

## License

MIT
