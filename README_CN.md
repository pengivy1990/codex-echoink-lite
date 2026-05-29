# Codex EchoInk Lite

Codex EchoInk Lite 是一个 Obsidian 桌面端插件，用来在 vault 内使用 Codex，但移除了原版 EchoInk 的知识库自动化功能。

Lite 版本保留日常 Agent 工作流：侧栏聊天、选择工作区、附加笔记和文件、查看过程卡片、排队后续任务、对选中文字执行写作动作，以及生成本地 Agent 对话复盘。

[English README](README.md)

## Lite 版本包含什么

- 基于本机 Codex CLI app-server 的 Obsidian 侧栏聊天。
- 会话级工作区：普通聊天只在你选择的文件夹里运行。
- 支持给单轮任务附加笔记和文件。
- 支持 Agent / Plan 模式、思考强度、速度、权限和模型选择。
- 过程时间线：展示思考、命令、文件改动、工具调用和被处理文件。
- 普通聊天会话的任务队列。
- 当前 vault 的 Codex 插件、MCP server、Skill 开关管理。
- 可选配置 OpenAI Responses API 兼容 Provider。
- 选中文字写作动作：改写、扩写、续写、翻译成英文。
- Agent 对话周报，输出 Markdown 和 HTML。
- 更适合 Windows 的 Codex/OpenCode 可执行文件检测。

## 已移除什么

这个 fork 明确移除了知识库产品界面：

- 没有常驻“知识库”频道。
- 没有 `/ask`、`/init`、`/check`、`/maintain`、`/outputs`、`/journal`、`/inbox`、`/history` 等知识库命令。
- 没有 LLM Wiki 初始化和维护流程。
- 没有 Raw/Wiki/Inbox 仪表盘。
- 没有知识库定时维护。
- 没有知识库周报。

为了方便和上游代码比较、后续维护，源码里仍保留了一些内部模块；但 Lite 插件不会注册或展示知识库 UI。

## 安装

下载最新版本：

[Codex EchoInk Lite v0.7.2](https://github.com/pengivy1990/codex-echoink-lite/releases/tag/v0.7.2)

手动安装：

1. 在你的 vault 里创建目录：

   `.obsidian/plugins/codex-echoink-lite/`

2. 把 release 里的这三个文件复制进去：

   - `main.js`
   - `manifest.json`
   - `styles.css`

3. 重启 Obsidian。
4. 在第三方插件里启用 `Codex EchoInk Lite`。

也可以下载 release 里的 `codex-echoink-lite-0.7.2.zip`，解压到 `.obsidian/plugins/`。

## 使用要求

- Obsidian 桌面端。
- 已安装并登录 Codex CLI。
- Codex CLI 支持的 Windows、macOS 或 Linux。
- 可选：如果需要 OpenCode 相关检测和配置字段，可安装 OpenCode CLI。

在 Windows 上，Lite 版本会优先寻找真实 exe：

- Codex: `@openai/codex-win32-x64/.../codex.exe`
- OpenCode: `opencode-ai/bin/opencode.exe`

这样可以避开 Obsidian/Electron 里启动 npm `.cmd` shim 时可能出现的 `spawn EINVAL`。

## 快速开始

1. 在 Obsidian 设置里启用 `Codex EchoInk Lite`。
2. 从左侧 ribbon 或命令面板打开 Codex 侧栏。
3. 新建或选择一个聊天会话。
4. 按提示选择工作区文件夹。
5. 发送消息，按需要附加笔记或文件，让 Codex 在该工作区内执行任务。

当前任务运行时，可以继续输入下一条并加入队列。队列按当前聊天会话隔离，并且一次只运行一个任务。

## 写作动作

在设置里启用写作功能后，可以通过编辑器命令处理选中文字。

支持动作：

- 改写选中文字。
- 扩写选中文字。
- 基于选中文字续写。
- 翻译选中文字为英文。

质量模式：

- 快速
- 质量
- 严格

写作动作可以显示行内候选文本，按 `Enter` 接受，按 `Esc` 取消。

## Agent 对话复盘

设置页里的“复盘”可以生成 Agent 对话周报。

Lite 只保留 Agent 对话复盘。由于知识库功能不属于这个 fork，知识库周报已禁用。

输出会写入配置的 `outputs` 目录，同时生成 Markdown 和 HTML。

## 隐私与权限

Codex EchoInk Lite 会从 Obsidian 启动本地子进程：

- Codex CLI app-server 用于聊天和 Agent 任务。
- 可选 OpenCode CLI 检测和配置。

使用 Codex 登录态时，默认不需要在插件里保存 OpenAI API key。如果你配置自定义 Provider，相关信息会保存在当前 vault 的插件数据文件中。

插件可以让 Codex 在你选择的工作区内读取、编辑和执行命令。发送任务前请确认权限模式。

## 本地开发

```bash
npm install
npm run typecheck
npm run build
```

生成发布文件：

```bash
npm run package
```

打包脚本会生成：

- `release/codex-echoink-lite/main.js`
- `release/codex-echoink-lite/manifest.json`
- `release/codex-echoink-lite/styles.css`
- `release/codex-echoink-lite-0.7.2.zip`

## 致谢

这个 Lite fork 基于 [AKin-lvyifang/codex-echoink](https://github.com/AKin-lvyifang/codex-echoink)。

## 许可证

MIT
