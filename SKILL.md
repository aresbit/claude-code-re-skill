# claude-code-re-skill

Claude Code reverse-engineering domain expertise. Teaches the internal agent architecture of Claude Code CLI — the query loop, tool orchestration, AgentTool subagent spawning, streaming execution, and permission system — grounded in the decompiled source at /home/ares/yyscode/opencc. Use when analyzing CC internals, debugging agent behavior, or comparing re-implementations against the real architecture.

## System Prompt & Context Injection (Pre-Query Phase)

The agent loop starts with building the system prompt and user/system context layers:

1. **CLAUDE.md loading** (`src/utils/claudemd.ts`) — Discovers CLAUDE.md files from the project hierarchy (user-level `/home/ares/.claude/CLAUDE.md`, project-level, managed `/etc/claude-code/`). Loaded at startup and watched for changes.
2. **Context assembly** (`src/context.ts`) — `getGitStatus()` (memoized), `getSystemContext()`, `getUserContext()` inject git branch, date, OS info, and CLAUDE.md content via `getClaudeMds()`.
3. **Skills injection** — 67+ user skills loaded from `~/.claude/skills/`, sent as attachment messages. 11 "bundled" skills (the built-in CLI commands). Skills are mutable files watched for changes at runtime.
4. **Memory system** — `MemoryTool` reads/writes to `/home/ares/.claude/projects/<encoded-path>/memory/` with 4-layer memory (temporary, working, long-term, active). Auto-rehearse brings relevant memories to context end for recency bias.
5. **Dynamic tool loading** — 51 deferred tools (from MCP servers, ToolSearch-discovered tools) loaded lazily. Only 0–1 actually included per turn in typical sessions; the system tracks "discovered tools in message history" to decide which deferred tools to activate. `ToolSearchTool` invalidates caches and dynamically reveals tools like `WebFetch` on demand.
6. **FileIndex** — `git ls-files` for tracked files (22 in this session, 480ms), background untracked fetch. Rebuilds index on changes; suppressed echo of own writes within 5s window.

## The Query Loop (Core Agent Engine)

Entry: `src/entrypoints/cli.tsx` → `src/main.tsx` (Commander.js CLI) → `src/screens/REPL.tsx` (Ink React component) → `src/QueryEngine.ts` → `src/query.ts`.

### query.ts — The Main Loop (`query()` + `queryLoop()`)

The heart of the agent. An async generator that yields `StreamEvent | RequestStartEvent | Message | TombstoneMessage` and returns `Terminal`.

**Loop State** (`State` type, line 204–217):
```
messages, toolUseContext, autoCompactTracking, maxOutputTokensRecoveryCount,
hasAttemptedReactiveCompact, stopHookActive, turnCount, transition, pendingToolUseSummary
```

**Per-Iteration Flow** (each iteration ≈ one API call + tool execution round):

1. **Pre-API hooks**: LSP diagnostics (0 servers in this session), Hooks registry (0 hooks), `executePreSamplingHooks()`, Skill attachment refresh.
2. **Auto-compact check**: `calculateTokenWarningState()` — checks if token usage exceeds 180000 effective window. `isAutoCompactEnabled` → `reactiveCompact` or standard compact.
3. **Tool discovery refresh**: `extractDiscoveredToolNames()` from message history → dynamic tool loading delta injection.
4. **API call** (`src/services/api/claude.ts`):
   - Builds `BetaMessageStreamParams` with system prompt, messages, tools, betas, thinking config.
   - Supports Anthropic direct, AWS Bedrock, Google Vertex, Azure via provider abstraction (`src/utils/model/providers.ts`).
   - OAuth token check per request.
   - Attribution header: `cc_version=2.1.139.c43; cc_entrypoint=cli; cch=00000`.
   - Streams via Anthropic SDK `BetaRawMessageStreamEvent`.
   - First chunk latency measured (log: "Stream started - received first chunk").
5. **Tool dispatch**: As chunks arrive, `StreamingToolExecutor` (in `src/services/tools/StreamingToolExecutor.ts`) processes tool_use blocks:
   - **Concurrency model**: Concurrent-safe tools (Read, Grep, Glob, WebFetch, etc.) run in parallel batches. Non-concurrent tools (Bash, FileEdit, FileWrite, Agent) run serially with exclusive access.
   - **`runTools()`** in `src/services/tools/toolOrchestration.ts` — partitions tool calls into batches, runs read-only concurrently, mutating tools serially.
   - Each tool dispatch goes through: `tool_dispatch_start` → permission check → execution → `tool_dispatch_end`.
   - The `[Stall]` instrumentation tracks `permissionDecisionMs` and total `durationMs`.
6. **Permission system**: `canUseTool` hook → permission rules from 6 destinations (userSettings, projectSettings, localSettings, flagSettings, policySettings, managedSettings). Rules can be allow/deny/ask. Permission suggestions auto-generated post-execution.
7. **Post-tool hooks**: Permission suggestions, `executePostSamplingHooks()`, `executeStopFailureHooks()`.
8. **Continue decision**: If stop_reason is `end_turn`, check `maxTurns`, token budget, goal budget, continuation candidate → potentially auto-continue.

**Recovery paths** (the `Continue` type tracks which was taken):
- `max_output_tokens` → reduce `maxOutputTokensOverride`, retry up to `MAX_OUTPUT_TOKENS_RECOVERY_LIMIT` (3).
- `refusal` → model refused; no retry.
- `prompt_too_long` → compact then retry.
- `tool_use` → continue with tool results.
- `end_turn` → check auto-compact, goal continuation.

### QueryEngine.ts — Higher-Level Orchestrator

Wraps `query()` for the REPL. Manages:
- **Turn lifecycle**: `markTurnStart` / `markTurnEnd` (for goal accounting).
- **FileHistory snapshots**: Before each assistant message, takes a snapshot of tracked files for attribution (`fileHistoryMakeSnapshot`). The log shows "Added snapshot for <uuid>, tracking N files".
- **Compaction**: `buildPostCompactMessages()`, microcompact boundary messages.
- **Goal system**: `checkGoalBudget()`, `getContinuationCandidate()`, auto-continue for long-running tasks.
- **Message normalization**: `normalizeMessagesForAPI()`, strip signature blocks, create tool use summaries.
- **Token tracking**: `count_tokens` API calls interleaved for budget management. Multiple parallel token count requests observed in log (3–4 at once).

## The AgentTool Subagent System

### AgentTool.tsx — The Agent Spawner

`AgentTool` is defined in `src/tools/AgentTool/AgentTool.tsx`. It's the `Agent` tool (legacy wire name: `Task`) that appears in the tool list sent to the model.

**Input Schema** (base):
- `description`: Short (3–5 word) task description
- `prompt`: The task for the agent
- `subagent_type`: Optional specialized agent type
- `model`: Optional override (sonnet/opus/haiku)
- `run_in_background`: Async execution flag

**Extended Schema** (multi-agent, gated behind feature flags):
- `name`, `team_name`, `mode` (spawn teammate params)
- `isolation`: `"worktree"` (git worktree isolation) or `"remote"` (CCR remote, ant-only)
- `cwd`: Override working directory

### Built-in Agent Types (`builtInAgents.ts`)

Always available:
- `general-purpose` — Default catch-all agent
- `statusline-setup` — Configures status line
- `viral-writer` — Chinese viral content writer

Feature-gated:
- `explore` (BUILTIN_EXPLORE_PLAN_AGENTS) — Codebase exploration
- `plan` (BUILTIN_EXPLORE_PLAN_AGENTS) — Implementation planning
- `claude-code-guide` — Claude Code usage help (non-SDK entrypoints only)
- `verification` (VERIFICATION_AGENT) — Plan verification

Plus dynamically loaded agents from `~/.claude/agents/` directory.

### runAgent.ts — The Agent Runtime

`runAgent()` executes the subagent by calling `query()` recursively with its own:
- **System prompt**: Built from `DEFAULT_AGENT_PROMPT` + agent-specific frontmatter + `enhanceSystemPromptWithEnvDetails`. The prompt includes the agent's `whenToUse` description, available tools list, and behavioral constraints.
- **Tool pool**: Assembled by `resolveAgentTools()` — filters the parent tool pool based on agent's `tools` allowlist and `disallowedTools` denylist. Agents can have restricted tool sets (e.g., explore agent: read-only tools + Grep + Glob).
- **MCP servers**: Agent-specific MCP servers from frontmatter are connected additively to parent MCP clients. Cleaned up when agent finishes.
- **Isolation**: Optional git worktree via `createAgentWorktree()` / `removeAgentWorktree()`.
- **Async execution**: `LocalAgentTask` / `RemoteAgentTask` wrap the agent lifecycle for background execution with progress tracking.

### The Subagent Query Loop

When a subagent runs, it goes through the **same `query()` loop** as the parent, but with:
1. A narrowed system prompt (agent-specific instructions).
2. A filtered tool set (based on agent definition's allowlist/denylist).
3. Its own `AbortController` tree.
4. Permission mode that can differ from the parent (e.g., plan mode).
5. Its own FileHistory snapshots and file state cache.
6. Transcript recording to `sessionStorage` for auditability.

The subagent yields messages back to the parent AgentTool, which renders them as nested tool results. The parent sees the subagent's work as a single `tool_result` block (possibly with progress updates for async agents).

### Worktree Isolation

When `isolation: "worktree"` is specified:
- `createAgentWorktree()` creates a temporary git worktree in `.claude/worktrees/`.
- The agent runs with CWD set to the worktree.
- On completion, `removeAgentWorktree()` cleans up (or keeps it if changes were made).
- `hasWorktreeChanges()` checks for uncommitted modifications.

## The Tool System

### Tool Registry (`src/tools.ts`)

`assembleToolPool()` builds the complete tool list from:
1. **Core tools** (always included): Bash, FileRead, FileWrite, FileEdit, Glob, Grep, WebFetch, WebSearch, NotebookEdit, TaskCreate/Get/Update/List, AskUserQuestion, EnterPlanMode, ExitPlanModeV2, EnterWorktree/ExitWorktree, Skill, MemoryTool, Agent, TodoWrite, TaskStop, TaskOutput, ToolSearch, McpFs*, ChromeCDP, BriefTool, ConfigTool, etc.
2. **Feature-gated tools**: SleepTool (PROACTIVE/KAIROS), CronTools (AGENT_TRIGGERS), RemoteTriggerTool, MonitorTool, SendUserFileTool, PushNotificationTool, SubscribePRTool, VerifyPlanExecutionTool, OverflowTestTool, CtxInspectTool, TerminalCaptureTool, WebBrowserTool, SnipTool, WorkflowTool, REPLTool, SuggestBackgroundPRTool.
3. **Ant-only tools** (`USER_TYPE === 'ant'`): REPLTool, SuggestBackgroundPRTool, SleepTool, cronTools, etc.
4. **MCP tools**: Dynamically loaded from connected MCP servers.
5. **Deferred tools**: 51 tools loaded lazily via `isDeferredTool()`. `ToolSearchTool` reveals them on demand.
6. **PowerShell tool**: Conditionally loaded when PowerShell is detected.

### Tool Execution Model (`StreamingToolExecutor`)

```
ToolUseBlock arrives → addTool() → queue/execute based on concurrency:
  - Concurrent-safe: Execute immediately in parallel with other concurrent tools
  - Non-concurrent: Queue until all running tools complete, then execute alone
Results buffered → emitted in arrival order (not completion order)
Progress messages yielded immediately (not buffered)
```

Concurrency is determined by `isConcurrencySafe` on `inputSchema.safeParse()` — tools that mutate state (Bash, Write, Edit) are NOT concurrency-safe.

### Permission Flow

Each tool execution:
1. `tool_dispatch_start` — check permission rules from all destinations.
2. If denied → `tool_dispatch_end outcome=denied`.
3. If needs approval → show permission prompt to user (REPL).
4. If allowed → execute `tool.call()`.
5. Post-execution: generate permission suggestions (e.g., "Allow Bash(gh api *) for this session?").
6. `tool_dispatch_end outcome=ok`.

## MCP Integration

From the log, we see:
- **mobai**: stdio transport, connected in 3021ms, has tools + resources, no prompts. Failed to fetch resources (-32601 Method not found).
- **claude.ai Google Drive**: claudeai-proxy transport, connected in 3459ms, has tools + prompts.
- **claude.ai Google Calendar / Gmail**: Skipped (cached needs-auth).
- **pyghidra**: Failed to connect (ENOENT, binary missing).

MCP tools are federated into the main tool pool and available to both parent and subagents (subject to agent tool restrictions).

## Ink UI Rendering

The REPL uses a custom Ink (React-for-terminal) framework:
- `src/ink.ts` — Ink render wrapper with ThemeProvider.
- `src/components/` — React components: App.tsx (root), Messages.tsx/MessageRow.tsx (conversation), PromptInput/ (user input), permissions/ (tool approval UI).
- Uses React Compiler runtime (decompiled `_c()` memoization calls throughout).
- "High write ratio" debug messages track terminal I/O efficiency (blit vs write operations).

## Key Architectural Insights

1. **Single recursive loop**: Subagents call the same `query()` as the parent. No separate "agent runtime" — agents are recursive invocations of the query loop with filtered context.
2. **Tool-first design**: Everything is a tool. Skills are tools that inject system prompt modifications. Agents are tools that spawn sub-query-loops. MCP servers are tool factories.
3. **Streaming throughout**: API responses stream, tool results stream, subagent output streams. The `AsyncGenerator` pattern (`function*`) propagates streaming from API → tool dispatch → UI.
4. **Permission at every boundary**: Tools, agents, MCP clients, file reads, bash commands — all gated through the permission system with 6-tier rule precedence.
5. **File tracking for attribution**: `FileHistory` snapshots before each assistant message capture which files were modified, enabling `git blame`-style attribution of AI-generated changes.
6. **Aggressive caching**: CA certs, mTLS config, proxy agents, file index, git status — all memoized and cache-busted on config changes.
7. **Feature flag architecture**: `feature()` (from `bun:bundle`, polyfilled to always `false`) controls dead code elimination at build time. Ant-internal features compile away entirely for external builds.
