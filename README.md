# Claude Code Source Map

> [!WARNING]
> **Unofficial** reconstructed source code from npm package source maps. For research purposes only.

## 来源 | Source

- **npm 包**: [@anthropic-ai/claude-code](https://www.npmjs.com/package/@anthropic-ai/claude-code)
- **版本**: 2.1.88
- **源文件**: 1884 个 `.ts`/`.tsx` 文件
- **还原方式**: 从 `cli.js.map` 的 `sourcesContent` 字段提取

## 项目结构 | Structure

```
claude-code-sourcemap/
├── src/                    # TypeScript 源代码
│   ├── main.tsx            # CLI 主入口 (808KB)
│   ├── tools/              # 工具实现 (30+)
│   ├── commands/           # 命令实现 (40+)
│   ├── services/           # 服务层
│   ├── components/         # React UI 组件
│   ├── hooks/              # 自定义 Hooks
│   ├── context/            # React Context
│   ├── coordinator/        # 多 Agent 协调
│   ├── assistant/         # KAIROS 助手模式
│   ├── plugins/           # 插件系统
│   ├── skills/            # 技能系统
│   ├── screens/           # 界面屏幕
│   ├── cli/               # CLI 处理
│   └── [other]            # utils, constants, keybindings, etc.
├── package/               # 打包的 npm 包 (含编译后的 cli.js)
└── README.md
```

## 核心模块 | Core Modules

### 工具层 (tools/)
Claude Code 的核心工具集，基于 Anthropic Tool 协议:

| 类别 | 工具 |
|------|------|
| **文件操作** | `BashTool`, `FileEditTool`, `FileReadTool`, `FileWriteTool`, `GlobTool`, `GrepTool` |
| **Web** | `WebFetchTool`, `WebSearchTool` |
| **任务管理** | `TaskCreateTool`, `TaskListTool`, `TaskGetTool`, `TaskOutputTool`, `TaskStopTool`, `TaskUpdateTool` |
| **Agent 协作** | `TeamCreateTool`, `TeamDeleteTool`, `SendMessageTool` |
| **MCP** | `MCPTool`, `McpAuthTool`, `ListMcpResourcesTool`, `ReadMcpResourceTool` |
| **开发辅助** | `LSPTool`, `NotebookEditTool`, `REPLTool` |
| **工作流** | `EnterPlanModeTool`, `ExitPlanModeTool`, `EnterWorktreeTool`, `ExitWorktreeTool` |

### 命令层 (commands/)
40+ CLI 命令，包括:

- `commit`, `commit-push-pr` - Git 提交
- `review` - 代码审查
- `config` - 配置管理
- `mcp` - MCP 服务器
- `session`, `resume`, `rewind` - 会话管理
- `login`, `logout` - 认证
- `plan`, `ultraplan` - 计划模式
- `diff`, `branch`, `tag` - Git 操作
- `skills`, `plugins` - 扩展系统
- `stats`, `usage`, `cost` - 统计
- `voice`, `theme`, `keybindings` - 体验定制

### 服务层 (services/)
- `analytics` - 分析
- `lsp` - Language Server Protocol
- `mcp` - MCP 核心
- `oauth` - 认证
- `rateLimit*` - 限流处理
- `SessionMemory`, `extractMemories` - 记忆系统
- `voice*` - 语音服务
- `tokenEstimation` - Token 估算

### Agent 系统
- **coordinator/** - 多 Agent 协调模式
- **assistant/** - KAIROS 助手 (companion AI)
- **buddy/** - AI 伴侣 UI

### 特殊功能
- **vim/** - Vim 模式实现 (motions, operators, textObjects)
- **voice/** - 语音交互
- **remote/** - 远程会话 (WebSocket)
- **plugins/** - 插件系统
- **skills/** - 技能系统

## 关键文件 | Key Files

| 文件 | 大小 | 说明 |
|------|------|------|
| `src/main.tsx` | 808KB | CLI 主入口，最核心 |
| `src/query.ts` | 70KB | 查询引擎 |
| `src/QueryEngine.ts` | 48KB | 查询引擎核心 |
| `src/Tool.ts` | 30KB | 工具基类 |
| `src/interactiveHelpers.tsx` | 58KB | 交互助手 |

## 技术栈 | Tech Stack

- **语言**: TypeScript (99.9%)
- **UI**: React + Ink (CLI 渲染)
- **协议**: MCP (Model Context Protocol)
- **通信**: WebSocket, NDJSON

## 声明 | Disclaimer

- 源码版权归 [Anthropic](https://www.anthropic.com) 所有
- 仅用于技术研究与学习，请勿用于商业用途
