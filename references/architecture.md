# CC Agent Architecture — Core Analysis

> 基于 `/home/ares/.claude/debug/c2d5825d-d70c-4583-8e7f-0556c9669e08.txt` 日志 + `/home/ares/yyscode/opencc` 逆向源码

## 核心结论：单一递归查询循环

CC 的 Agent 系统**不是**多个独立的 agent runtime，而是**同一个 `query()` async generator 的递归调用**：

```
REPL → QueryEngine → query() → API stream → tool dispatch →
  ├─ Skill tool → 注入 system prompt 修改
  ├─ Bash tool → shell snapshot → 子进程
  └─ Agent tool → runAgent() → query() 递归 → 子 agent 的完整循环
```

Subagent 调用的是**完全相同的 `query()` 函数**，只是参数不同：过滤后的 tool set、narrowed system prompt、独立的 AbortController。

---

## 一、启动与初始化流程

日志时间线 (Session: `dcd3ad65-a801-4d7c-87d9-9e98ee59a7dc`, CC `2.1.139`):

```
+0ms    MDM settings 加载完成
+104ms  CLAUDE.md 加载: user /home/ares/.claude/CLAUDE.md (314 chars)
+161ms  开始加载 67 skills (user: 61, legacy commands: 6, bundled: 11)
+177ms  开始加载 MCP configs
+325ms  LSP Server Manager 初始化 (0 servers)
+366ms  MCP "mobai" 连接开始 (30s timeout)
+449ms  keybindings: 160 bindings loaded
+534ms  REPL mount
+609ms  FileIndex: git ls-files (22 tracked files, 480ms)
+942ms  Perfetto tracing 初始化
+968ms  Ripgrep 首次使用测试通过 (/usr/bin/rg)
+1.4s   FileIndex cache refresh 完成
+3.0s   MCP "mobai" 连接成功 (stdio, hasTools=true, hasResources=true)
+3.5s   MCP "Google Drive" 连接成功 (claudeai-proxy)
+3.9s   Sending 75 skills via attachment (initial, 75 total sent)
```

### 关键初始化模块

| 模块 | 路径 | 功能 |
|------|------|------|
| `configureGlobalAgents` | `src/query.ts` 引用的初始化 | 全局 HTTPS agent with bundled+system CA certs (145+302) |
| Skill loader | `src/commands.ts` | 从 managed/user/project 目录加载 .md skill 文件 |
| MCP connector | `src/services/mcp/client.js` | stdio/claudeai-proxy transport, 30s timeout |
| FileIndex | `src/utils/fileIndex.js` | git ls-files 索引, 背景 untracked 抓取 |
| LSP Manager | `src/services/lsp/` | 0 servers in this session |
| Plugin loader | `src/utils/plugins/pluginLoader.js` | 5 installed plugins, 0 enabled |

---

## 二、Query Loop — 核心引擎

### query.ts 状态机

```
queryLoop() {
  state = { messages, toolUseContext, autoCompactTracking,
            maxOutputTokensRecoveryCount, hasAttemptedReactiveCompact,
            turnCount, transition }

  for each iteration:
    1. preSamplingHooks + LSP diagnostics + skill refresh
    2. autoCompact check (token warning at 180000 effective window)
    3. dynamic tool loading (deferred tools from message history)
    4. API call → stream events
    5. StreamingToolExecutor processes tool_use blocks
    6. runTools() → partitionToolCalls() → concurrent/serial batches
    7. postSamplingHooks → permission suggestions
    8. continue decision (stop_reason check)
}
```

### Continue 决策表

| stop_reason | 转换 | 动作 |
|-------------|------|------|
| `tool_use` | `'tool_use'` | 执行工具，继续循环 |
| `end_turn` | `'end_turn'` | 检查 auto-compact, goal continuation, maxTurns |
| `max_output_tokens` | `'recovery'` | 降低 maxOutputTokens，重试 (最多3次) |
| `refusal` | `'refusal'` | 终止，不重试 |
| `prompt_too_long` | — | compact 后重试 |

---

## 三、StreamingToolExecutor — 工具执行引擎

### 并发模型

```
ToolUseBlock 到达 → addTool() → 按 concurrency 分类：

  Concurrent-safe (并行执行):
    Read, Grep, Glob, WebFetch, WebSearch, TaskList, TaskGet,
    ListMcpResources, ReadMcpResource, Skill, MemoryTool, ...

  Non-concurrent (串行执行，独占):
    Bash, FileWrite, FileEdit, Agent, NotebookEdit,
    TaskCreate, TaskUpdate, ChromeCDP, ...

  结果缓冲 → 按到达顺序输出 (非完成顺序)
  Progress messages → 立即输出
```

### 日志中的 Stall 检测

每个 tool dispatch 都有精确的计时：
```
[Stall] tool_dispatch_start tool=Skill toolUseId=toolu_xxx permissionDecisionMs=3
[Stall] tool_dispatch_end   tool=Skill toolUseId=toolu_xxx outcome=ok durationMs=24
```

观察到的工具执行耗时：
- **Skill tool**: ~24ms (仅 system prompt 注入)
- **ToolSearch**: ~9ms (缓存命中)
- **Bash (shell snapshot)**: ~3508ms (首次，需要创建 shell snapshot)
- **Bash (no snapshot)**: ~98ms (后续调用)
- **Bash (permission persist)**: ~2179ms (包含权限持久化 I/O)

---

## 四、Tool 系统架构

### assembleToolPool() 组装层次

```
assembleToolPool()
  ├─ 核心工具 (~35个，始终包含)
  │   ├─ File Ops: Bash, Read, Write, Edit, Glob, Grep, NotebookEdit
  │   ├─ Web: WebFetch, WebSearch, ChromeCDP
  │   ├─ Agent: Agent(Task), Skill, TaskCreate/Get/Update/List, TaskStop, TaskOutput
  │   ├─ UI: AskUserQuestion, EnterPlanMode, ExitPlanModeV2, EnterWorktree, ExitWorktree
  │   ├─ Memory: MemoryTool, TodoWrite
  │   ├─ MCP: ListMcpResources, ReadMcpResource, McpFs*
  │   ├─ Config: ConfigTool, BriefTool
  │   └─ Search: ToolSearch
  │
  ├─ Feature-gated (feature() === true 才加载)
  │   ├─ SleepTool (PROACTIVE/KAIROS)
  │   ├─ CronTools (AGENT_TRIGGERS)
  │   ├─ WorkflowTool (WORKFLOW_SCRIPTS)
  │   ├─ WebBrowserTool (WEB_BROWSER_TOOL)
  │   ├─ SnipTool (HISTORY_SNIP)
  │   └─ ...
  │
  ├─ Ant-only (USER_TYPE === 'ant')
  │   ├─ REPLTool
  │   └─ SuggestBackgroundPRTool
  │
  ├─ Env-gated
  │   ├─ VerifyPlanExecutionTool (CLAUDE_CODE_VERIFY_PLAN=true)
  │   └─ PowerShellTool (isPowerShellToolEnabled)
  │
  └─ MCP tools (动态注入)
      └─ 从已连接的 MCP servers fetchToolsForClient()
```

### Deferred Tools (延迟加载)

51 个 deferred tools 通过 `ToolSearchTool` 按需发现。日志显示每次 API 调用后检查 "discovered tools in message history"，当有发现时 "1/51 deferred tools included"。

---

## 五、AgentTool — Subagent 系统

### 输入 Schema

```typescript
{
  description: string       // 3-5 word task description
  prompt: string            // full task specification
  subagent_type?: string    // specialized agent type
  model?: 'sonnet'|'opus'|'haiku'  // model override
  run_in_background?: boolean      // async execution
  // Multi-agent extensions (feature-gated):
  name?: string             // addressable via SendMessage
  team_name?: string
  mode?: PermissionMode     // e.g., "plan" for plan approval
  isolation?: 'worktree'    // git worktree isolation
  cwd?: string              // working directory override
}
```

### Built-in Agent Types

| Agent Type | When to Use | Tools |
|------------|-------------|-------|
| `general-purpose` | 默认，通用任务 | All tools |
| `explore` | 代码库探索 (feature-gated) | Read/Grep/Glob (read-only) |
| `plan` | 实现规划 (feature-gated) | Read/Grep/Glob + ExitPlanMode |
| `statusline-setup` | 配置 status line | ConfigTool |
| `viral-writer` | 中文爆款文章写作 | All tools |
| `claude-code-guide` | CC 使用帮助 (non-SDK) | Read/WebFetch/WebSearch |
| `verification` | Plan 验证 (VERIFICATION_AGENT gate) | Read/Grep/Glob |

### runAgent() 执行流程

```
AgentTool.call()
  ├─ resolveAgentTools() → 组装 agent 专属 tool pool
  │   ├─ 按 agent.tools (allowlist) 过滤
  │   ├─ 按 agent.disallowedTools (denylist) 排除
  │   └─ 添加 agent 专属 MCP tools
  │
  ├─ initializeAgentMcpServers() → 连接 agent 专属 MCP
  │   ├─ string ref → 复用父级的 memoized client
  │   └─ inline def → 新建 + 标记为需清理
  │
  ├─ runAgent() → query() 递归调用
  │   ├─ buildEffectiveSystemPrompt() → agent 专属 system prompt
  │   ├─ 独立的 AbortController 树
  │   ├─ 独立的 FileHistory / FileStateCache
  │   ├─ 独立的 permission mode
  │   └─ Transcript 记录到 sessionStorage
  │
  └─ finalizeAgentTool() → 结果回传父级
      └─ cleanup: kill shell tasks, disconnect MCP, remove worktree
```

### 隔离模式

- **无隔离 (默认)**: Subagent 共享父进程工作目录，文件变更直接可见
- **Worktree 隔离**: `createAgentWorktree()` 创建临时 git worktree，agent 运行在其中。完成后 `removeAgentWorktree()` 清理。如果 worktree 有变更则保留。
- **Remote 隔离 (ant-only)**: `teleportToRemote()` 将任务发送到远程 CCR 环境执行

---

## 六、权限系统

### 6 层规则优先级

```
managedSettings  (管理员强制，不可覆盖)
  ↓
policySettings   (策略设置)
  ↓
flagSettings     (GrowthBook feature flags)
  ↓
localSettings    (项目本地 .claude/settings.local.json)
  ↓
projectSettings  (项目 .claude/settings.json)
  ↓
userSettings     (用户 ~/.claude/settings.json)
```

### 权限决策流程

```
canUseTool(toolName, input)
  ├─ deny rules check (任一 deny → 拒绝)
  ├─ allow rules check (任一 allow → 允许)
  ├─ ask rules check (需要用户确认)
  └─ default: ask (需要用户确认)
```

### 权限持久化

日志中的原子写入模式：
```
Writing to temp file: .claude.json.tmp.<pid>.<rand>
→ Renaming temp to .claude.json (atomic rename)
→ Settings changed from localSettings, updating app state
→ Replacing all allow rules for destination 'localSettings' with N rule(s)
→ Cleared CA/mTLS/proxy caches
```

---

## 七、MCP 集成

### Transport 类型

| Transport | 连接方式 | 典型耗时 |
|-----------|---------|---------|
| stdio | posix_spawn 子进程 | 3021ms (mobai) |
| claudeai-proxy | https://mcp-proxy.anthropic.com/v1/mcp/... | 3459ms (Google Drive) |
| needs-auth | 需要 OAuth 认证 | skipped (Gmail, Calendar) |

### Agent MCP 继承

Subagent 继承父级的所有 MCP clients，并可添加自己的：
- **String reference**: `"mobai"` → 复用父级 memoized client
- **Inline definition**: `{"my_server": {...config}}` → 新建 client，agent 结束时清理

---

## 八、日志 Session 统计

```
Session ID:    dcd3ad65-a801-4d7c-87d9-9e98ee59a7dc
CC Version:    2.1.139.c43
Entrypoint:    cli
Model:         claude-sonnet-4-6
API calls:     70+ (stream started events)
Skills:        67 loaded, c-skill activated
MCP:           mobai (stdio), Google Drive (proxy)
Agents:        NONE (this session did not spawn subagents)
Key tools:     Skill, ToolSearch, Bash (×多次)
```

---

## 九、与 opencc 逆向代码的对应关系

| 日志行为 | 源文件 | 关键行号 |
|----------|--------|---------|
| `[Stall] tool_dispatch_start/end` | `src/services/tools/toolOrchestration.ts` | 19-82 |
| `Stream started - received first chunk` | `src/services/api/claude.ts` | stream loop |
| `Dynamic tool loading: N/51 deferred tools` | `src/query.ts` | token budget section |
| `FileHistory: Added snapshot for <uuid>` | `src/utils/fileHistory.ts` | fileHistoryMakeSnapshot |
| `autocompact: tokens=[REDACTED] level=ok` | `src/services/compact/autoCompact.ts` | calculateTokenWarningState |
| `[API REQUEST] /v1/messages` | `src/services/api/claude.ts` | API request builder |
| `ToolSearchTool: selected WebFetch` | `src/tools/ToolSearchTool/` | tool discovery |
| `Shell snapshot created` | `src/tools/BashTool/` | shell snapshot |
| `Settings changed from localSettings` | `src/utils/permissions/` | permission update |
