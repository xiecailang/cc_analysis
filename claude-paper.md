# Claude Code 全面分析

> 从应用逻辑推导大模型推理引擎的负载特征、挑战和优化方向

---

## 目录

1. [应用架构与启动流程](#1-应用架构与启动流程)
2. [上下文组织与管理](#2-上下文组织与管理)
3. [工具系统深度分析](#3-工具系统深度分析)
4. [多 Agent 逻辑](#4-多-agent-逻辑)
5. [任务执行典型流程](#5-任务执行典型流程)
6. [桥接与远程通信](#6-桥接与远程通信)
7. [插件与扩展系统](#7-插件与扩展系统)
8. [安全与权限模型](#8-安全与权限模型)
9. [性能与成本](#9-性能与成本)
10. [状态管理与持久化](#10-状态管理与持久化)
11. [其他关键模块](#11-其他关键模块)
12. [大模型推理引擎负载分析](#12-大模型推理引擎负载分析)
13. [记忆管理模块](#13-记忆管理模块)
- [附录：关键文件索引](#附录关键文件索引)

---

## 1. 应用架构与启动流程

### 1.1 入口与启动链路

**真正的进程入口：** `src/entrypoints/cli.tsx`

采用**快速路径分派**模式 — 在加载重型模块前就检查常用标志：

```
进程启动 (cli.tsx)
  │
  ├─ 快速路径检查
  │   ├─ --version → 直接输出版本号 (零模块加载)
  │   ├─ --dump-system-prompt → 渲染系统提示词后退出
  │   ├─ daemon → 启动守护进程
  │   ├─ bridge/remote-control → 进入桥接模式
  │   ├─ --bare → 设置 CLAUDE_CODE_SIMPLE=1
  │   └─ ... 更多快速路径
  │
  └─ 正常路径
      ├─ startCapturingEarlyInput() (早期输入捕获)
      ├─ 动态导入 main.tsx
      └─ main() 函数
          ├─ Windows 安全加固 (NoDefaultCurrentDirectoryInExePath)
          ├─ 信号处理器注册
          ├─ URL/协议重写 (cc://, ssh, assistant)
          ├─ 交互模式检测 (TTY / -p / --print)
          ├─ 客户端类型确定
          ├─ eagerLoadSettings() (CLI 设置解析)
          └─ run()
```

**main.tsx 顶部副作用（火后即忘）：**
1. `startMdmRawRead()` — macOS/Windows MDM 子进程读取
2. `startKeychainPrefetch()` — macOS Keychain 读取（OAuth + API Key）
3. `profileCheckpoint()` — 启动性能分析打点

这些操作在 ~135ms 的模块导入期间并行完成。

### 1.2 初始化流程 (init + setup)

**`init()` — 全局初始化（`src/entrypoints/init.ts`，memoized 仅运行一次）：**
1. `enableConfigs()` — 启用配置读取系统
2. `applySafeConfigEnvironmentVariables()` — 应用安全环境变量
3. `applyExtraCACertsFromConfig()` — 自定义 CA 证书（必须在 TLS 连接前）
4. `setupGracefulShutdown()` — 优雅退出处理器
5. 即发即忘：`initialize1PEventLogging()` + `initializeGrowthBook()`
6. 即发即忘：`populateOAuthAccountInfoIfNeeded()`
7. 即发即忘：`initJetBrainsDetection()`
8. 即发即忘：`detectCurrentRepository()`
9. `initializeRemoteManagedSettingsLoadingPromise()`
10. `initializePolicyLimitsLoadingPromise()`
11. `recordFirstStartTime()`
12. `configureGlobalMTLS()` — mTLS 配置
13. `configureGlobalAgents()` — HTTP 代理 Agent 配置
14. `preconnectAnthropicApi()` — 预热 Anthropic API TCP+TLS 连接（代理/mTLS/unix 时跳过）
15. `setShellIfWindows()` — Windows git-bash 设置
16. 注册 LSP 管理器清理
17. 注册会话团队清理

> **重要**：遥测初始化 (`initializeTelemetryAfterTrust()`) **不在** `init()` 中，而是在信任对话框接受后才调用（`main.tsx` line 247）。这是为了确保在用户信任工作空间后才启用遥测。

**`setup()` — 会话级设置（`src/setup.ts`）：**
1. Node.js 版本检查 (>= 18)
2. UDS 消息服务器启动
3. 终端备份恢复 (macOS)
4. 工作目录设置
5. 钩子配置快照
6. 文件变更监视器
7. Worktree 创建（如果 --worktree）
8. 后台任务：记忆初始化、上下文折叠、版本锁定
9. 预取：命令列表、钩子、Attribution
10. `logEvent('tengu_started')` — "进程已启动"信标

### 1.3 迁移系统

**当前迁移版本：11**。启动时检查并执行：

| # | 迁移内容 | 条件 |
|---|----------|------|
| 1 | 自动更新设置迁移 | 始终 |
| 2 | 绕过权限接受迁移 | 始终 |
| 3 | 项目 MCP 服务器启用迁移 | 始终 |
| 4 | Pro → Opus 默认模型重置 | 始终 |
| 5 | Sonnet 1m → Sonnet 4.5 | 始终 |
| 6 | 传统 Opus → 当前版本 | 始终 |
| 7 | Sonnet 4.5 → Sonnet 4.6 | 始终 |
| 8 | Opus → Opus 1m | 始终 |
| 9 | REPL 桥接 → 远程控启动 | 始终 |
| 10 | Auto Mode 选择重置 | `TRANSCRIPT_CLASSIFIER` 功能门 |
| 11 | Fennec → Opus | ant-only |
| 12 | Changelog 迁移 | 始终（异步，即发即忘） |

### 1.4 交互流程：设置屏幕 → REPL

```
启动完成
  │
  ├─ Ink Root 创建 (React TUI)
  ├─ 设置屏幕序列
  │   ├─ 引导页面（首次使用）
  │   ├─ 信任对话框（工作空间信任边界）
  │   ├─ MCP 服务器审批
  │   ├─ CLAUDE.md 外部包含审批
  │   ├─ API 密钥审批
  │   └─ 其他确认对话框
  │
  ├─ 应用完整配置环境变量
  ├─ 初始化遥测（信任建立后）
  ├─ 后台预取（配额、引导、快速模式）
  ├─ MCP 服务器连接（异步）
  ├─ 会话启动钩子
  │
  └─ 分支
      ├─ --continue → 加载上次对话 → launchRepl()
      ├─ connect → 创建直连会话 → launchRepl()
      ├─ ssh → SSH 远程 → launchRepl()
      ├─ assistant → 远程助手 → launchRepl()
      └─ 新会话 → launchRepl()
```

### 1.5 架构分层全景

```
┌─────────────────────────────────────────────────────────────────┐
│                        TUI 层 (Ink/React)                        │
│  REPL 输入 ─ 状态栏 ─ 成本显示 ─ 进度条 ─ 通知 ─ 对话框           │
├─────────────────────────────────────────────────────────────────┤
│                        命令层 (Commands)                          │
│  /help  /commit  /compact  /model  /config  /plugins  ...        │
├─────────────────────────────────────────────────────────────────┤
│                    协调层 (Coordinator / Query Loop)              │
│  query() ─ queryLoop() ─ 消息构建 ─ 上下文管理 ─ 推理循环          │
├─────────────────────────────────────────────────────────────────┤
│                     工具层 (Tool System)                          │
│  Bash/Read/Edit/Grep/Glob/Agent/WebSearch/WebFetch/MCP...        │
│  权限检查 → 钩子 → 执行 → 结果处理 → 上下文更新                   │
├─────────────────────────────────────────────────────────────────┤
│                     服务层 (Services)                             │
│  上下文压缩 │ Token估算 │ 成本追踪 │ 限流 │ MCP │ LSP │ 语音    │
├─────────────────────────────────────────────────────────────────┤
│                     桥接层 (Bridge)                               │
│  SSE/WebSocket/HTTP ─ JWT认证 ─ 消息批处理 ─ 会话管理             │
├─────────────────────────────────────────────────────────────────┤
│                     基础设施层                                    │
│  配置系统 │ 状态管理 │ 插件 │ 技能 │ 钩子 │ 迁移 │ 遥测          │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 上下文组织与管理

### 2.1 上下文注入层级

Claude Code 的上下文按以下方式注入到每次 API 调用中：

**系统提示词构建流程（`queryEngine.ts`）：**

1. **fetchSystemPromptParts**：
   - 若设置 `customSystemPrompt`：**完全替换**默认系统提示词和系统上下文（不是叠加）
   - 否则：调用 `getSystemPrompt()` 获取默认系统提示词 + `getSystemContext()` 获取系统上下文
   - 始终调用 `getUserContext()` 获取用户上下文

2. **协调器模式合并**：`getCoordinatorUserContext()` 合并到 userContext

3. **记忆机制提示词**：若设置了自定义提示词且有自动记忆路径：注入 `loadMemoryPrompt()` 的记忆机制说明

4. **最终组装**：
```
systemPrompt = asSystemPrompt([
  customPrompt ?? defaultSystemPrompt,
  memoryMechanicsPrompt (如有),
  appendSystemPrompt (如有),
])
fullSystemPrompt = asSystemPrompt(
  appendSystemContext(systemPrompt, systemContext),
)
```

```
系统提示词 (System Prompt)
├── 内置系统指令（Claude Code 行为定义）
├── 追加系统提示词 (appendSystemPrompt，独立配置项)
├── 协调器模式提示词（仅协调器模式）
└── 计划模式指令（仅计划模式）

系统上下文 (System Context) — memoized，会话级缓存
├── Git 状态快照（分支、主分支、用户名、状态≤2000字符、最近5次提交）
└── Cache Breaker（ant-only 缓存破窗注入）

用户上下文 (User Context) — 每次 API 调用前置，memoized
├── CLAUDE.md 聚合内容
│   ├── 托管级: /etc/claude-code/CLAUDE.md
│   ├── 用户级: ~/.claude/CLAUDE.md + ~/.claude/rules/*.md
│   ├── 项目级: CLAUDE.md, .claude/CLAUDE.md, .claude/rules/*.md
│   ├── 本地级: CLAUDE.local.md（不入库）
│   ├── 额外目录: --add-dir 指定路径
│   ├── 团队级: <autoMemPath>/team/MEMORY.md
│   └── 自动记忆: <autoMemPath>/MEMORY.md
└── 当前日期字符串

对话消息 (Messages)
├── 历史对话消息（user/assistant/attachment 类型）
├── 工具使用块 (tool_use) — 模型输出
├── 工具结果块 (tool_result) — 工具返回值
├── 任务通知 (task-notification) — 子 Agent 状态
├── 文件变更通知
└── 记忆检索结果
```

### 2.2 系统提示词的内部结构

**`buildEffectiveSystemPrompt`（`systemPrompt.ts`）的优先级链：**
```
overrideSystemPrompt (如 --dump-system-prompt) → 完全替换
    ↓
CLAUDE_CODE_COORDINATOR_MODE → 协调器专用提示词
    ↓
mainThreadAgentDefinition → Agent 提示词（替换或追加）
    ↓
--system-prompt CLI 参数 → 自定义提示词
    ↓
getSystemPrompt() → 默认 Claude Code 提示词
    ↓
appendSystemPrompt → 始终追加（除非设置了 override）
```

**默认提示词的分段结构（`prompts.ts`）：**

提示词被明确分为**静态可缓存**和**动态变化**两部分，由 `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__` 分隔：

**静态段（API 缓存前缀，字节相同则命中）：**
- `getSimpleIntroSection()` — "You are an interactive agent..."
- `getSimpleSystemSection()` — 格式化、权限、钩子、压缩说明
- `getSimpleDoingTasksSection()` — 代码风格、安全、验证
- `getActionsSection()` — 可逆性、爆炸半径
- `getUsingYourToolsSection()` — 优先使用专用工具
- `getSimpleToneAndStyleSection()` — 无 emoji、简洁
- `getOutputEfficiencySection()` — 输出效率

**`__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__`** ← 缓存边界标记

**动态段（每轮可能重新计算，破坏缓存）：**
| 段名 | 内容 | 变化频率 |
|------|------|----------|
| `session_guidance` | AskUserQuestion、Fork 子 Agent、技能、验证 | 会话级 |
| `memory` | 加载的记忆提示词 | 会话级 |
| `ant_model_override` | Ant 专用模型覆盖后缀 | 会话级 |
| `env_info_simple` | CWD、git、平台、OS、模型名 | 会话级 |
| `language` | 用户语言偏好 | 会话级 |
| `output_style` | 输出风格配置 | 会话级 |
| `mcp_instructions` | MCP 服务器指令 | **每轮**（服务器可能变化） |
| `scratchpad` | 临时目录说明 | 会话级 |
| `frc` | 函数结果清除（微压缩后） | 按需 |
| `summarize_tool_results` | 旧工具结果可能被清除提醒 | 按需 |
| `token_budget` | Token 预算指令 | 按需 |

**提示词段缓存机制（`systemPromptSections.ts`）：**
- `systemPromptSection(name, compute)` — 记忆化，计算一次后缓存，直到 `/clear` 或 `/compact`
- `DANGEROUS_uncachedSystemPromptSection(name, compute, reason)` — 每轮重新计算，破坏提示词缓存
- `resolveSystemPromptSections(sections)` — 评估所有段，使用缓存值
- `clearSystemPromptSections()` — `/clear` 和 `/compact` 时调用，同时重置 Beta 头闩锁

### 2.3 CLAUDE.md 加载机制

CLAUDE.md 的加载是 **自根目录向 CWD 逐层聚合** 的（`getMemoryFiles` 函数，`claudemd.ts`）：

**完整加载顺序（从先到后，后加载的模型注意力更高）：**
1. 托管级 CLAUDE.md (`/etc/claude-code/CLAUDE.md`)
2. 托管级规则 (`/etc/claude-code/.claude/rules/*.md`)
3. 用户级 CLAUDE.md (`~/.claude/CLAUDE.md`)
4. 用户级规则 (`~/.claude/rules/*.md`)
5. 项目级 — 从根到 CWD 逐层：`CLAUDE.md`、`.claude/CLAUDE.md`、`.claude/rules/*.md`
6. 本地级 — 从根到 CWD 逐层：`CLAUDE.local.md`
7. 额外目录级 — `--add-dir` 指定路径的 CLAUDE.md
8. 自动记忆入口点 — `<autoMemPath>/MEMORY.md`
9. 团队记忆入口点 — `<autoMemPath>/team/MEMORY.md`

**关键机制：**
- `@include` 指令：支持文件包含（最大深度5层）
- 条件规则：`.claude/rules/` 中的 `paths:` 前缀匹配，仅在操作匹配文件时注入
- 二进制过滤：100+ 文本扩展名白名单
- 符号链接解析与循环检测（`processedPaths` + `visitedDirs` 集合）
- Git worktree 处理：避免主仓库与工作树重复
- MEMORY.md 截断：先按行（200行），再按字节（25KB）截断
- **特征门控**：`tengu_paper_halyard` 可跳过项目/本地文件；`tengu_moth_copse` 激活时通过附件而非系统提示词注入记忆
- 每条文件标注来源描述："(project instructions, checked into the codebase)" 等
- `MEMORY_INSTRUCTION_PROMPT` 前缀："These instructions OVERRIDE any default behavior."

### 2.3 上下文窗口管理

**有效上下文窗口计算：**
```
effectiveWindowSize = model.contextWindow - min(model.maxOutputTokens, 20000)
```
其中 20000 是摘要输出的最大预留空间。

**多层级上下文防御体系（由轻到重）：**

| 层级 | 触发条件 | 操作 | 代价 |
|------|----------|------|------|
| 微压缩（时间驱动） | 空闲≥60分钟 (GrowthBook) | 直接修改消息内容，清除旧工具结果 | 极低 |
| 微压缩（缓存驱动） | 主线程 + 支持模型 | `cache_edits` API 删除工具结果，不使缓存失效 | 极低 |
| 会话记忆压缩 | 自动压缩首选 | 使用预提取记忆摘要，无 LLM 调用 | 低 |
| 自动压缩 | 超过阈值 | LLM 全对话摘要 | 中（1次摘要调用） |
| 手动压缩 | 用户触发 | 可自定义指令摘要 | 中 |
| 部分压缩 | 用户选择范围 | 仅压缩指定范围（from/up_to 两个方向） | 中 |
| 上下文折叠 | `CONTEXT_COLLAPSE` 功能门 | 90%/95% 阈值管理，替代自动压缩 | 中 |
| 响应式压缩 | API 报错 prompt_too_long | 从尾部逐轮剥离（413 恢复机制） | 高 |

**微压缩的三种路径（`microCompact.ts`）：**

1. **时间驱动微压缩** (`maybeTimeBasedMicrocompact`)：
   - 触发条件：距上次助手响应超过阈值（默认60分钟，GrowthBook `tengu_slate_heron` 控制，默认关闭）
   - 保留最近的 N 个可压缩工具结果（默认5个）
   - **直接修改消息内容**：替换为 `[Old tool result content cleared]`
   - 重置缓存微压缩状态（服务器缓存已冷）

2. **缓存驱动微压缩** (`cachedMicrocompactPath`)：
   - 利用 Anthropic `cache_edits` API 删除工具结果
   - **不修改本地消息内容** — cache_reference 和 cache_edits 在 API 层添加
   - 仅主线程 + 支持模型可用，受 GrowthBook 配置控制
   - 按计数阈值触发，保留最近 N 个

3. **遗留路径**：注释说明 "Legacy microcompact path removed" — 当缓存微压缩不可用时（外部构建、非 ant 用户、不支持的模型、子 Agent），**不执行微压缩**，由自动压缩处理上下文压力

**可压缩工具集合 (COMPACTABLE_TOOLS)**：FileRead、Bash、Grep、Glob、WebSearch、WebFetch、FileEdit、FileWrite 共8种工具的结果可被微压缩清除。

**响应式压缩（`compact.ts`）— 413 错误恢复机制：**
- 不属于预 API 防御，而是 **API 调用失败后的恢复链路**
- `truncateHeadForPTLRetry()`：按 20% 增量丢弃最老的 API-round 组
- 最多重试3次 (`MAX_PTL_RETRIES = 3`)
- 图片/文档块在压缩前被替换为文本标记（`[image]`、`[document]`）
- 压缩时使用 fork agent + `promptCacheSharingEnabled` 复用主线程缓存前缀
- 流式压缩失败时可重试2次（`tengu_compact_streaming_retry`）

**上下文折叠（Context Collapse）— 替代自动压缩的系统：**
- 功能门控：`CONTEXT_COLLAPSE` / `CLAUDE_CONTEXT_COLLAPSE`
- 当启用时，**自动压缩被完全禁用**（避免竞态）
- 在 90% 提交阈值 / 95% 阻塞生成阈值管理上下文
- `REACTIVE_COMPACT` 激活时，主动自动压缩被抑制，响应式压缩作为 413 回退

**自动压缩熔断器**：`MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3`，连续3次失败后停止重试（曾发现1,279个会话各50+次连续失败，浪费~250K API 调用/天）。

**压缩后清理（`postCompactCleanup.ts`）：**
- 重置：微压缩状态、上下文折叠存储、getUserContext 缓存、getMemoryFiles 缓存
- 重置：系统提示词片段、分类器审批、投机检查、Beta 追踪状态
- **不清理**：已调用技能内容（技能必须跨压缩存活）
- 仅主线程压缩运行，避免破坏共享模块状态

**API 级上下文管理（`apiMicrocompact.ts`，仅 ant）：**
- `clear_thinking_20251015`：清除前几轮的思考块，缓存未命中/空闲>1h时仅保留最后1轮
- `clear_tool_uses_20250919`：工具结果/使用超过180K tokens时清除，保留最后40K
- 由 `USE_API_CLEAR_TOOL_RESULTS` 和 `USE_API_CLEAR_TOOL_USES` 环境变量控制

**压缩提示词结构（`prompt.ts`）：**
- 9段结构化摘要：Primary Request、Technical Concepts、Files/Code、Errors/Fixes、Problem Solving、All User Messages、Pending Tasks、Current Work、Optional Next Step
- 包含 `<analysis>` 草稿块（`formatCompactSummary` 会剥离）和 `<summary>` XML
- 所有提示词包裹 `NO_TOOLS_PREAMBLE` + `NO_TOOLS_TRAILER`（禁止压缩时调用工具）
- 部分压缩有两个方向变体：`from`（保留前面，缓存有效）和 `up_to`（保留后面，缓存失效）

**会话记忆压缩（`sessionMemoryCompact.ts`，实验性）：**
- 使用预提取的会话记忆作为摘要，无需 LLM 调用
- `calculateMessagesToKeepIndex()`：从 `lastSummarizedMessageId` 向后扩展，满足最小值（10K tokens, 5文本消息，最大40K）
- `adjustIndexToPreserveAPIInvariants()`：确保 tool_use/tool_result 对和共享 message.id 的思考块不被拆分
- GrowthBook `tengu_sm_compact_config` 配置阈值

### 2.4 Token 估算系统

三层估算策略：

1. **API 精确计数**：调用 `beta.messages.countTokens`，金标准
2. **Haiku 回退**：用 Haiku 4.5 小模型估算，求和 `input_tokens + cache_creation + cache_read`
3. **字节启发式**：文本 4 bytes/token，JSON 2 bytes/token，图片 2000 tokens 固定值

**自动压缩阈值计算（`autoCompact.ts`）：**
```
autoCompactThreshold = effectiveWindowSize - 13000   // 13K 缓冲区
warningThreshold = effectiveWindowSize - 20000       // 20K 警告阈值
errorThreshold = effectiveWindowSize - 20000         // 20K 错误阈值（与warning同值）
blockingLimit = effectiveWindowSize - 3000           // 3K 硬限制（MANUAL_COMPACT_BUFFER_TOKENS）
```

### 2.5 记忆系统 (Auto Memory)

**目录结构：**
```
~/.claude/projects/<sanitized-git-root>/memory/
├── MEMORY.md              # 记忆索引（最多200行/25KB）
├── user_role.md           # 用户记忆
├── feedback_testing.md    # 反馈记忆
├── project_decisions.md   # 项目记忆
├── reference_links.md     # 参考记忆
└── logs/                  # KAIROS 模式日志
    └── YYYY/MM/YYYY-MM-DD.md
```

**四种记忆类型：**

| 类型 | 作用域 | 内容 |
|------|--------|------|
| `user` | 私有 | 角色、目标、偏好 |
| `feedback` | 默认私有 | 纠正与确认的指导 |
| `project` | 私有/团队 | 进行中的工作、决策 |
| `reference` | 通常团队 | 外部系统指针 |

**记忆检索流程：**
1. 扫描最多200个记忆文件头（按时间倒序，排除 MEMORY.md）
2. 通过 Sonnet + JSON Schema 筛选最相关的5个记忆（`sideQuery`）
3. 过滤已展示路径和最近使用工具，避免误报
4. 使用年龄追踪标记（`memoryFreshnessText`）提醒模型记忆可能过时
5. **TRUSTING_RECALL_SECTION**：指导模型在推荐前对照当前状态验证记忆声明
6. 团队记忆需经过符号链接逃逸检测（安全加固 PSR M22186）
7. **KAIROS 模式**：记忆以追加方式写入 `logs/YYYY/MM/YYYY-MM-DD.md`，不维护 MEMORY.md 索引，夜间 `/dream` 技能蒸馏为话题文件
8. **`tengu_moth_copse` 功能门**：激活时通过附件而非系统提示词注入记忆
9. 记忆文件截断：`truncateEntrypointContent` 先按行（200行）截断，再在最后一个换行处按字节（25KB）截断

### 2.6 上下文结构图

```
                    ┌─────────────────────┐
                    │   用户输入消息       │
                    └────────┬────────────┘
                             │
                    ┌────────▼────────────┐
                    │   上下文预处理       │
                    │  - 工具结果预算      │
                    │  - 微压缩           │
                    │  - 上下文折叠       │
                    │  - 自动压缩         │
                    └────────┬────────────┘
                             │
           ┌─────────────────▼──────────────────┐
           │        API 请求消息体               │
           │                                     │
           │  [User Context]                     │
           │    Git 状态 + CLAUDE.md + 记忆      │
           │                                     │
           │  [System Prompt]                    │
           │    内置指令 + 模式提示词             │
           │                                     │
           │  [Messages...]                      │
           │    ┌─ Round 1 ─────────────┐        │
           │    │  User: 初始请求        │        │
           │    │  Asst: 思考 + 工具调用 │        │
           │    │  Tool: 执行结果        │        │
           │    └───────────────────────┘        │
           │    ┌─ Round 2 ─────────────┐        │
           │    │  Asst: 思考 + 工具调用 │        │
           │    │  Tool: 执行结果        │        │
           │    └───────────────────────┘        │
           │    ┌─ Round N ─────────────┐        │
           │    │  Asst: 最终回复        │        │
           │    └───────────────────────┘        │
           └─────────────────┬──────────────────┘
                             │
                    ┌────────▼────────────┐
                    │   Anthropic API     │
                    │   (流式响应)        │
                    └────────┬────────────┘
                             │
                    ┌────────▼────────────┐
                    │   响应解析           │
                    │  - 提取 tool_use    │
                    │  - 设置 needsFollowUp│
                    └────────┬────────────┘
                             │
              ┌──────────────┴──────────────┐
              │                             │
     ┌────────▼────────┐          ┌─────────▼────────┐
     │ 有工具调用       │          │ 无工具调用        │
     │ 执行工具 → 结果  │          │ 返回最终回复      │
     │ 注入消息 → 下一轮│          │ 循环结束          │
     └────────┬────────┘          └──────────────────┘
              │
              ▼
        (回到上下文预处理)
```

---

## 3. 工具系统深度分析

### 3.1 工具注册架构

工具定义为 **纯对象**（非类继承），通过 `buildTool()` 工厂函数创建：

```typescript
interface Tool {
  name: string              // 唯一标识
  inputSchema: z.ZodType    // Zod 输入校验
  outputSchema?: z.ZodType  // Zod 输出校验
  call(...)                  // 执行函数
  description(...)           // 生成模型可见描述
  prompt(...)                // 生成工具提示词
  checkPermissions(...)      // 权限检查钩子
  isEnabled()                // 是否启用
  isConcurrencySafe()        // 是否并发安全
  isReadOnly()               // 是否只读
  isDestructive()            // 是否破坏性操作
  validateInput()            // 语义验证
  // ... 约50个属性/方法

  // 架构重要属性（论文原版缺失）：
  toAutoClassifierInput(...)  // 为 Auto 模式分类器提供输入，默认返回 ''（跳过）
  shouldDefer                // 延迟加载：工具随 ToolSearch 动态发现
  alwaysLoad                 // 始终加载：不延迟
  searchHint                 // 3-10 词能力短语，用于 ToolSearch 关键词匹配
  interruptBehavior          // 用户中断时行为：'cancel'（终止）或 'block'（阻塞）
  backfillObservableInput    // 在钩子/观察者可见前回填输入浅克隆
  isSearchOrReadCommand      // UI 折叠标记（grep/find/glob/cat 等操作）
  isOpenWorld                // 是否开放式行为
  requiresUserInteraction    // 是否强制交互式 canUseTool 路径
  preparePermissionMatcher   // 预编译权限匹配器（如 Bash(git *) 子命令模式）
  getPath                    // 文件路径工具的路径提取
  mcpInfo / isMcp / isLsp   // MCP/LSP 工具标记
  aliases                    // 向后兼容别名
  maxResultSizeChars         // 结果大小限制（超出则持久化到磁盘）
  strict                     // 启用严格 API 模式
  renderGroupedToolUse       // 并行实例的分组渲染
  inputJSONSchema            // MCP 工具的 JSON Schema 替代方案
}
```

**核心工具清单（始终启用）：**

| 工具 | 只读 | 并发安全 | 典型权限 |
|------|------|----------|----------|
| FileReadTool | ✅ | ✅ | 自动允许 |
| WebSearchTool | ✅ | ✅ | 自动允许 |
| WebFetchTool | ✅ | ✅ | 自动允许 |
| FileEditTool | ❌ | ❌ | 默认询问 / acceptEdits 自动 |
| FileWriteTool | ❌ | ❌ | 默认询问 / acceptEdits 自动 |
| BashTool | ❌ | ❌ | 大多数命令需询问 |
| AgentTool | ❌ | ❌ | 需询问 |
| NotebookEditTool | ❌ | ❌ | 默认询问 |
| TodoWriteTool | ❌ | ✅ | 自动允许 |
| BriefTool | ❌ | ❌ | 自动允许 |
| AskUserQuestionTool | ❌ | ❌ | 需用户交互 |
| SkillTool | ❌ | ❌ | 自动允许 |
| EnterPlanModeTool | ❌ | ❌ | 自动允许 |
| ExitPlanModeV2Tool | ❌ | ❌ | 自动允许 |
| TaskStopTool | ❌ | ❌ | 自动允许 |
| ListMcpResourcesTool | ✅ | ✅ | 特殊工具（getTools 中过滤） |
| ReadMcpResourceTool | ✅ | ✅ | 特殊工具（getTools 中过滤） |

> **注意**：GlobTool 和 GrepTool 并非始终启用 — 当 `hasEmbeddedSearchTools()` 为 true 时（Ant 原生构建嵌入 bfs/ugrep），这两个工具被排除，由 shell 别名替代。

**条件启用的工具：**
- GlobTool / GrepTool — 当 `hasEmbeddedSearchTools()` 为 false 时启用
- TaskCreate/Get/Update/List — TodoV2 功能门 (`isTodoV2Enabled()`)
- EnterWorktreeTool / ExitWorktreeTool — Worktree 模式 (`isWorktreeModeEnabled()`)
- TeamCreateTool / TeamDeleteTool — Agent Swarm 功能门
- LSPTool — 需 `ENABLE_LSP_TOOL` 环境变量
- PowerShellTool — Windows 特定（`isPowerShellToolEnabled()`）
- ToolSearchTool — `isToolSearchEnabledOptimistic()`
- ConfigTool / TungstenTool / REPLTool — Ant-only (`USER_TYPE === 'ant'`)
- TestingPermissionTool — 仅测试模式 (`NODE_ENV === 'test'`)
- 其他功能门控工具：SleepTool, cronTools, RemoteTriggerTool, OverflowTestTool, CtxInspectTool, TerminalCaptureTool, WebBrowserTool, SnipTool, WorkflowTool, PushNotificationTool, SendUserFileTool, SubscribePRTool, MonitorTool 等

### 3.2 权限模型

**工具注册与过滤补充（`tools.ts`）：**
- **简单模式** (`CLAUDE_CODE_SIMPLE`)：仅返回 `[BashTool, FileReadTool, FileEditTool]`（协调器模式额外加 AgentTool/TaskStopTool/SendMessageTool）
- **REPL 模式**：REPL 启用时过滤掉 `REPL_ONLY_TOOLS`（原始包装器）
- **MCP 工具合并** (`assembleToolPool`)：内置工具与 MCP 工具分别按 deny 规则过滤后，各自按名称排序（保证缓存断点稳定），再合并去重（内置工具优先）
- **工具排序**：内置工具和 MCP 工具分别按名称排序后拼接，服务器缓存断点期望内置工具为连续前缀
- **延迟加载工具**：部分工具通过 `shouldDefer` + `ToolSearchTool` 动态发现，不初始发送

**六级权限模式：**

| 模式 | 行为 |
|------|------|
| `default` | 写入/破坏性操作需用户确认 |
| `acceptEdits` | 工作目录内的文件编辑自动允许，Shell 命令需询问 |
| `bypassPermissions` | 全部允许 |
| `dontAsk` | 全部拒绝（不询问） |
| `plan` | 仅规划，不执行 |
| `auto` | AI 分类器决定允许/拒绝 |

**修正后的权限检查流水线（`toolExecution.ts`）：**

```
工具调用 (ToolUseBlock)
  │
  ▼
┌──────────────────────────────────────────────────────┐
│ 1. Zod Schema 验证                                    │
│    输入类型校验 → 失败返回 InputValidationError         │
│    延迟工具未发 schema 时含 ToolSearch 提示              │
└───────────────────────┬──────────────────────────────┘
                        │
┌───────────────────────▼──────────────────────────────┐
│ 2. 工具语义验证 (validateInput)                        │
│    文件存在性、字符串匹配、文件大小等                    │
└───────────────────────┬──────────────────────────────┘
                        │
┌───────────────────────▼──────────────────────────────┐
│ 3. [Bash 专用] 投机分类器检查                          │
│    startSpeculativeClassifierCheck                    │
│    与 PreToolUse 钩子并行运行 Bash 允许分类器           │
│    不阻塞主流程                                         │
└───────────────────────┬──────────────────────────────┘
                        │
┌───────────────────────▼──────────────────────────────┐
│ 4. _simulatedSedEdit 剥离                             │
│    从模型提供的 Bash 输入中移除内部字段                  │
│    纵深防御机制                                         │
└───────────────────────┬──────────────────────────────┘
                        │
┌───────────────────────▼──────────────────────────────┐
│ 5. backfillObservableInput                            │
│    创建浅克隆供钩子/观察者使用                           │
│    保留原始输入用于 tool.call()（稳定结果字符串）         │
└───────────────────────┬──────────────────────────────┘
                        │
┌───────────────────────▼──────────────────────────────┐
│ 6. PreToolUse 钩子                                    │
│    可返回多种结果：message, hookPermissionResult,      │
│    hookUpdatedInput, preventContinuation, stop 等      │
└───────────────────────┬──────────────────────────────┘
                        │
┌───────────────────────▼──────────────────────────────┐
│ 7. resolveHookPermissionDecision                      │
│    和解钩子决策与正常权限管线：                          │
│    钩子 allow ≠ 绕过 deny/ask 规则                     │
│    钩子 deny = 最终拒绝                                │
│    钩子 ask = 强制对话框                               │
└───────────────────────┬──────────────────────────────┘
                        │
              ┌─────────┴─────────┐
              ▼                   ▼
        拒绝                    允许
          │                     │
┌─────────▼─────────┐  ┌────────▼──────────────┐
│ [Auto Mode]       │  │ 8. 工具执行 (tool.call)│
│ PermissionDenied  │  │    实际工作执行         │
│ 钩子 → 返回 retry  │  └────────┬──────────────┘
│ 提示给模型         │           │
└───────────────────┘  ┌────────▼──────────────┐
                       │ 9. PostToolUse 钩子    │
                       │    修改 MCP 输出等      │
                       │    (非MCP: 结果先添加    │
                       │     MCP: 结果后添加)     │
                       └────────┬──────────────┘
                                │
                       ┌────────▼──────────────┐
                       │ 10. 结果处理            │
                       │    - 大小限制检查        │
                       │    - contextModifier    │
                       │    - acceptFeedback     │
                       │    - OTel span 结束     │
                       └───────────────────────┘
```

**Auto 模式 AI 分类器（修正描述）：**
- 分类器**主要针对 BashTool**，不是通用工具分类器
- **投机并行启动**：BashTool 的 `startSpeculativeClassifierCheck` 在 PreToolUse 钩子之前并行运行
- **Per-Tool 选择加入**：通过 `toAutoClassifierInput()` 方法，默认返回 `''`（跳过分类），工具必须显式覆盖
- **PermissionDenied 钩子重试**：分类器拒绝时运行 `executePermissionDeniedHooks()`，钩子返回 `{retry: true}` 时给模型提示可重试
- **慢权限日志**：Auto 模式下权限决策 >= 2000ms 时输出调试日志
- 快速路径：`acceptEdits` 模式允许的文件编辑跳过分类器
- 白名单：部分工具在 `isAutoModeAllowlistedTool` 列表上
- PowerShell 需显式授权（除非 `POWERSHELL_AUTO_MODE`）
- 连续拒绝过多后回退到用户询问

### 3.3 工具执行管线

**执行管线中的关键补充细节：**

- **别名回退**：在可用工具中找不到时，回退到 `getAllBaseTools()` 并按别名匹配（如旧转录调用 "KillShell"，现为 TaskStop 的别名）
- **延迟工具 Schema 提示**：延迟工具的 schema 未发送时，Zod 错误包含提示：建议模型先调用 ToolSearch
- **输入收敛**：权限判定后， reconcile 使用回填克隆还是钩子提供的输入；`file_path` 特殊处理以保持 transcript/VCR 哈希稳定
- **Accept 反馈注入**：用户带反馈批准时，`acceptFeedback` 追加到工具结果内容块
- **MCP 与非 MCP 工具结果处理不对称**：非 MCP 工具在 PostToolUse 钩子前添加结果；MCP 工具在钩子后添加（允许钩子修改 `toolOutput`）
- **OTel Span 生命周期**：`startToolSpan` → `startToolBlockedOnUserSpan` → `endToolBlockedOnUserSpan` → `startToolExecutionSpan` → `endToolExecutionSpan` → `endToolSpan`，结构化嵌套用于精确遥测
- **工具决策追踪**：`toolDecisions` map 追踪每次工具调用的决策（接受/拒绝、来源、时间戳），用于 OTel 日志和清理
- **进度事件流**：通过 Stream 包装器桥接 `checkPermissionsAndCallTool` 的 Promise 与异步生成器接口

```
工具调用 (ToolUseBlock)
  │
  ▼
┌──────────────────────────────────┐
│ 1. 工具查找 (findToolByName)     │
│    支持名称 + 别名匹配            │
└───────────────┬──────────────────┘
                │
┌───────────────▼──────────────────┐
│ 2. Zod Schema 验证               │
│    输入类型校验                    │
│    失败 → InputValidationError    │
└───────────────┬──────────────────┘
                │
┌───────────────▼──────────────────┐
│ 3. 工具语义验证 (validateInput)   │
│    文件存在性、字符串匹配等         │
└───────────────┬──────────────────┘
                │
┌───────────────▼──────────────────┐
│ 4. PreToolUse 钩子               │
│    可阻塞、修改输入、提供权限决策   │
└───────────────┬──────────────────┘
                │
┌───────────────▼──────────────────┐
│ 5. 权限决策 (permission check)   │
│    不通过 → 记录拒绝、返回错误      │
└───────────────┬──────────────────┘
                │
┌───────────────▼──────────────────┐
│ 6. 工具执行 (tool.call)           │
│    实际工作执行                   │
└───────────────┬──────────────────┘
                │
┌───────────────▼──────────────────┐
│ 7. PostToolUse 钩子              │
│    可修改输出、添加上下文           │
└───────────────┬──────────────────┘
                │
┌───────────────▼──────────────────┐
│ 8. 结果处理                       │
│    - 大小限制检查 (持久化到磁盘)    │
│    - 上下文更新 (contextModifier) │
│    - 反馈注入                     │
└──────────────────────────────────┘
```

### 3.4 工具并行执行

**分区算法：**
```
工具调用列表
  │
  ├─ 遍历每个工具
  │   ├─ 解析输入
  │   ├─ 检查 isConcurrencySafe(parsedInput)
  │   └─ 如果是并发安全 + 上一批也是并发安全
  │       → 加入当前批次
  │     否则
  │       → 开始新批次
  │
  ├─ 并发批次 (runToolsConcurrently)
  │   └─ 最多 10 个并发 (CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY)
  │      使用 generators.js 的 all() 函数
  │
  └─ 串行批次 (runToolsSerially)
      └─ 逐个执行，工具间可应用上下文修改器
```

**并发安全工具可并行执行，非安全工具独占执行。**

### 3.4.1 流式工具执行器（StreamingToolExecutor）

**重要**：存在 **两套工具执行路径**，论文原版仅描述了批处理 `runTools` 路径。

**流式工具执行路径** (`StreamingToolExecutor.ts`)：
- **启用条件**：Statsig 功能门 `tengu_streaming_tool_execution2`
- **工作方式**：工具在模型流式输出中**到达即执行**，不等流式完成
  - 每个工具追踪状态：`queued` → `executing` → `completed` → `yielded`
  - 并发安全工具可并行执行；非安全工具独占执行
  - 进度消息立即产出
  - 结果按接收顺序产出（保序）
- **兄弟错误级联**（line 357-363）：Bash 工具出错时，`siblingAbortController` 触发 `sibling_error` 原因，取消所有并行工具。Read/WebFetch 等非 Bash 工具不触发级联
- **中断行为**：工具声明 `cancel`（用户中断时终止）或 `block`（不被中断）
- **子 AbortController 层级**：每个工具独立子控制器，兄弟错误只取消兄弟控制器，权限对话框拒绝冒泡到 query 控制器
- **丢弃机制**：流式回退时调用 `discard()` 放弃所有待处理和进行中的工具

**批处理执行路径** (`runTools` + `partitionToolCalls`)：
- 流式执行器禁用时的回退路径
- 分区算法：连续并发安全工具分组，非安全工具各自成组
- 最大并发数：`CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY`（默认 10）

**执行路径选择**（`query.ts` line 1366-1408）：
```typescript
const toolUpdates = streamingToolExecutor
  ? streamingToolExecutor.getRemainingResults()   // 流式路径
  : runTools(toolUseBlocks, ...)                  // 批处理路径
```

### 3.5 关键工具实现细节

**FileEditTool — 字符串替换：**
- 秘密扫描（团队记忆文件保护）
- 文件大小限制（最大 1 GiB）
- **先读后写强制**：文件必须已读过
- 文件修改陈旧检测（mtime + 内容对比）
- 重复匹配检测（需使用 `replace_all` 标志）
- Jupyter Notebook 重定向到 NotebookEditTool
- 临界区保护（防并发修改交错）
- LSP 集成（didChange + didSave 通知）
- 引号规范化（弯引号/直引号差异处理）

**FileReadTool — 多格式读取：**
- 文本文件：支持 offset/limit 范围读取
- 图片：单读、缩放、压缩
- PDF：完整读取或页提取
- Jupyter Notebooks：单元格解析
- **去重优化**：相同文件/范围未修改时返回 `file_unchanged` 占位
- 块设备保护（禁止读 /dev/zero, /dev/random 等）
- UNC 路径安全（NTLM 凭据泄漏防护）

**BashTool — Shell 执行：**
- 沙箱模式（`shouldUseSandbox()`）
- 前台/后台执行切换
- 进度显示（2秒阈值后显示）
- 助手模式自动后台化（15秒阈值）
- AST 级命令解析（tree-sitter）
- 子命令级权限规则（如 `Bash(npm publish:*)`）
- 破坏性命令警告
- 静默命令集（mv, cp, rm, mkdir 等无输出命令）

### 3.5.1 ToolSearch 与延迟加载工具

**延迟加载机制**：
- 部分工具标记 `shouldDefer: true`，初始发送时带 `defer_loading: true`
- 模型需要时调用 `ToolSearchTool` 动态发现工具
- ToolSearch 根据 `searchHint`（3-10 词能力短语）关键词匹配
- 发现后工具的 schema 被注入到可用工具集
- `alwaysLoad: true` 的工具从不延迟，始终初始发送
- Schema 未发送时的 Zod 错误含提示："请先调用 ToolSearch 发现此工具"

### 3.6 工具钩子系统

```
PreToolUse 钩子
  ├─ 执行时机：权限检查之前
  ├─ 能力：提供 permissionBehavior、修改输入、阻塞错误、阻止继续
  └─ 结果协调：与正常权限管线和解 (resolveHookPermissionDecision)

PostToolUse 钩子
  ├─ 执行时机：成功执行之后
  ├─ 能力：修改 MCP 输出、添加上下文、阻止继续
  └─ 典型用例：代码格式化、测试运行

PostToolUseFailure 钩子
  ├─ 执行时机：工具执行失败后
  └─ 典型用例：错误诊断、自动修复尝试
```

---

## 4. 多 Agent 逻辑

### 4.1 Agent 类型架构

Agent 不是独立进程，而是在 **同一个 `query()` 循环** 中以不同上下文运行的实例。

**Agent 类型定义：**

| 类型 | 前缀 | 描述 |
|------|------|------|
| `local_agent` | `a` | 本地子 Agent，spawn 子进程 |
| `local_bash` | `b` | 本地 Shell 任务 |
| `remote_agent` | `r` | 远程 Agent |
| `in_process_teammate` | `t` | 进程内队友 |
| `local_workflow` | `w` | 本地工作流 |
| `monitor_mcp` | `m` | MCP 监控 |
| `dream` | `d` | KAIROS 模式 |

**Agent 属性：**
- **模型选择**：可为子 Agent 指定 `sonnet`、`opus`、`haiku`
- **执行模式**：同步（阻塞）或异步（`run_in_background: true`）
- **隔离级别**：
  - `worktree`：Git worktree 隔离
  - `remote`：远程隔离
- **Fork 子 Agent**：支持从父 Agent 的上下文 fork，携带 forked messages

### 4.2 Agent 生命周期

```
Agent 创建 (AgentTool / TaskCreateTool)
  │
  ├─ 注册 (registerAsyncAgent / registerAgentForeground)
  │   ├─ 创建 AbortController
  │   ├─ 创建输出符号链接
  │   ├─ 设置清理回调
  │   └─ 发出 task_started SDK 事件
  │
  ├─ 上下文隔离
  │   ├─ 独立 AbortController
  │   ├─ 独立文件状态缓存
  │   ├─ 独立工具池
  │   └─ 独立权限模式
  │
  ├─ 执行 (runAgent → query())
  │   ├─ 使用 Agent 专属系统提示词
  │   ├─ 注入工具上下文
  │   └─ 运行标准 query() 循环
  │
  ├─ 消息传递 (SendMessageTool)
  │   ├─ 运行中 → 队列到 pendingMessages
  │   │         → 在工具轮次边界排空
  │   └─ 已停止 → 从 transcript 恢复
  │
  ├─ 完成 (completeAgentTask)
  │   ├─ 状态设为 completed
  │   ├─ 清除输出
  │   └─ 发出 task_completed SDK 事件
  │
  └─ 通知 (enqueueAgentNotification)
      ├─ 生成 XML <task-notification> 消息
      ├─ 排入通知队列
      └─ 在父 query 循环中作为附件消息消费
```

### 4.3 Agent 通信模式

```
父 Agent                      子 Agent
─────────                     ─────────
   │                             │
   ├─ AgentTool 创建 ──────────►  │
   │                             │
   │                  (执行任务...) │
   │                             │
   ├─ SendMessageTool ─────────►  │  运行中消息
   │                  pendingMsgs│
   │                             │
   │◄─── task-notification ─────┤  完成通知
   │   (XML 附件消息)            │
   │                             │
   ├─ 作为附件注入下一轮          │
   │  query() 继续                │
   │                             │
   │◄─── 输出文件轮询 ──────────┤  进度更新
   │   (pollTasks)              │
```

### 4.4 多 Agent 上下文组织与可重用性深度分析

#### 4.4.1 Agent 模式的三个正交维度

Agent 的上下文由三个正交维度组合而成：

**维度一：执行模式**

| 模式 | 上下文来源 | AbortController | 结果返回 |
|------|-----------|-----------------|----------|
| **同步（sync）** | 新构建 | 子控制器（链接到父） | 直接返回 tool_result |
| **异步（async）** | 新构建 | 独立新控制器 | `<task-notification>` XML |
| **中途后台化** | 新构建 | 同步启动后切换为异步 | 先返回 async_launched，后通知 |
| **强制异步** | 新构建 | 独立新控制器 | 同异步 |

> 强制异步触发条件：`isForkSubagentEnabled()` = true、`kairosEnabled` = true、或主动模块活跃时

**维度二：架构模式**

| 模式 | 触发条件 | 系统提示词 | 消息来源 | 工具集 |
|------|----------|-----------|----------|--------|
| **Fresh Subagent** | 显式指定 `subagent_type` | Agent 自带 + 环境增强 | 仅用户提示词 | 过滤后的工具池 |
| **Fork Subagent** | 未指定类型 + Fork 功能门开启 | **父的已渲染字节**（透传） | **父完整对话** + fork 指令 | **父的精确工具集** |
| **Teammate** | 设置 `team_name` + `name` | 独立进程启动 | 邮箱系统 | 独立进程工具池 |
| **Remote Agent** | `isolation: "remote"`（仅 ant） | 远程运行时 | CCR 委托 | 远程可用工具 |
| **Coordinator** | `CLAUDE_CODE_COORDINATOR_MODE=1` | 协调器专用提示词 | REPL 全对话 | 仅 4 个工具 |

**维度三：隔离级别**

| 隔离级别 | 文件系统 | Git | CWD | CLAUDE.md | 内存系统 |
|----------|----------|-----|-----|-----------|----------|
| 无隔离 | 共享 | 共享 | 共享 | 共享 | 共享 |
| Worktree | 隔离（独立 worktree） | 独立分支 | 切换到 worktree | 从 worktree 重新发现 | 共享（同项目根） |
| Remote | 远程 | 远程仓库 | 远程路径 | 远程路径 | 远程独立 |

#### 4.4.2 上下文共享与隔离矩阵

**所有子 Agent 共享的内容（`createSubagentContext`）：**

| 字段 | 行为 | 原因 |
|------|------|------|
| `readFileState` | **克隆**自父 | Fork 路径保持缓存一致性，支持缓存共享 |
| `contentReplacementState` | **克隆**自父 | 确保缓存命中时替换决策一致 |
| `updateAttributionState` | **共享**引用 | 函数式 prev→next，并发安全 |
| `setAppStateForTasks` | **共享**引用 | 任务注册/终止必须到达根存储 |

**所有子 Agent 隔离的内容：**

| 字段 | 行为 | 原因 |
|------|------|------|
| `setAppState` | **空操作** (`() => {}`) | 防止子 Agent 突变共享状态 |
| `setInProgressToolUseIDs` | **空操作** | 隔离工具使用追踪 |
| `updateFileHistoryState` | **空操作** | 隔离文件历史 |
| `nestedMemoryAttachmentTriggers` | **全新**空集合 | 隔离记忆附件触发 |
| `toolDecisions` | **全新**空集合 | 隔离权限决策追踪 |
| `localDenialTracking` | **全新**（除非 shareSetAppState） | 隔离拒绝记录 |
| `queryTracking.chainId` | **新** UUID | 独立分析链追踪 |
| `queryTracking.depth` | **父 depth + 1** | 嵌套深度计数 |

**可选共享标志（`SubagentContextOverrides`）：**

| 标志 | 共享内容 | 使用场景 |
|------|----------|----------|
| `shareSetAppState: true` | 共享 `setAppState`、`localDenialTracking` | 同步 Agent（`!isAsync` 时自动启用） |
| `shareSetResponseLength: true` | 共享 `setResponseLength`、`pushApiMetricsEntry` | 同步和异步 Agent 都启用，贡献响应指标 |
| `shareAbortController: true` | 直接使用父 AbortController（不创建子链） | 需要完全同步终止的场景 |

#### 4.4.3 各模式上下文构建详情

**A. Fresh Subagent（全新子 Agent）**

```
系统提示词构建：
  agentDefinition.getSystemPrompt({ toolUseContext })
    → enhanceSystemPromptWithEnvDetails()
      → [agentPrompt] + 项目根绝对路径 + 可用工具名 + 环境详情

消息构建：
  [createUserMessage({ content: prompt })]  ← 仅一条用户消息

工具池：
  assembleToolPool() → filterToolsForAgent()
    → 移除 ALL_AGENT_DISALLOWED_TOOLS（TaskOutput, ExitPlanMode,
       EnterPlanMode, AskUserQuestion, TaskStop, Agent[非ant]）
    → 移除 CUSTOM_AGENT_DISALLOWED_TOOLS（自定义 Agent）
    → 异步 Agent 进一步限制为 ASYNC_AGENT_ALLOWED_TOOLS
    → + MCP 工具（始终允许）
```

**B. Fork Subagent（Fork 子 Agent）— 缓存共享的核心机制**

```
系统提示词：
  父的已渲染系统提示词字节 → override.systemPrompt（不重新生成）
  原因：
    - 重新生成可能因 GrowthBook 冷热状态变化而偏离
    - 字节级一致性是 Anthropic Prompt Cache 命中前提

消息构建：
  1. 克隆父完整 assistant 消息（所有 tool_use 块、thinking、text），分配新 UUID
  2. 为每个 tool_use 块构建 tool_result，内容统一为：
     "Fork started -- processing in background"
  3. 附加 per-child 指令（<fork-boilerplate> 标签，10 条规则）
  4. forkContextMessages = 父的完整 toolUseContext.messages

  关键点：
    - 除最后一条用户消息的指令文本外，所有前缀字节完全一致
    - 这意味着 Fork 子 Agent 的 API 请求前缀 100% 缓存命中

工具池：
  useExactTools: true → 使用父的精确工具数组（不经过 filterToolsForAgent）

模型：
  model: 'inherit' → 继承父的模型（保证上下文长度一致）

思考配置：
  继承父的 thinking_config

文件状态缓存：
  克隆自父的 readFileState（保持缓存身份）

内容替换状态：
  克隆自父的 contentReplacementState
```

**Fork 的 10 条非协商规则：**
1. "你是 fork，不要 spawn 子 Agent"
2. 不重复父已完成的工作
3. 翻译路径（如果在 worktree 中）
4. 直接使用工具
5. 修改文件前先提交
6. 从父的对话中推断意图
7. 不重复读取父已读文件
8. 注意 worktree 中文件可能不同
9. 响应必须以 "Scope:" 开头
10. 完成后向父报告

**Fork 防护机制：**
- Fork 内再 spawn Fork 被禁止：扫描 `<fork-boilerplate>` 标签检测
- Fork 与 Coordinator 模式互斥：`isCoordinatorMode()` → 返回 false

**C. Coordinator 模式**

```
系统提示词（coordinatorMode.ts lines 111-368）：
  ├─ 身份定义："你是 Claude Code 的协调器..."
  ├─ 工具说明：Agent、TaskStop、SendMessage (+ PR 订阅工具)
  ├─ Agent 结果格式：<task-notification> XML 格式文档
  ├─ 使用示例：多轮并行 Agent 示例
  ├─ Worker 能力描述（通过 workerCapabilities 注入）
  ├─ 任务工作流：Research → Synthesis → Implementation → Verification
  ├─ 编写 Worker 提示词指南：自包含、反合成模式、继续 vs 新建决策表
  └─ 完整会话演练：auth bug 示例全流程

工具集（高度受限）：
  COORDINATOR_MODE_ALLOWED_TOOLS = { Agent, TaskStop, SendMessage, SyntheticOutput }
    + PR 活动订阅工具（subscribe_pr_activity / unsubscribe_pr_activity）
  过滤器：applyCoordinatorToolFilter()

用户上下文增强（getCoordinatorUserContext）：
  └─ workerToolsContext：
      ├─ 简单模式：Bash, Read, Edit
      └─ 完整模式：ASYNC_AGENT_ALLOWED_TOOLS - {TeamCreate, TeamDelete, SendMessage, SyntheticOutput}
      + MCP 服务器名称列表
      + 暂存目录（tengu_scratch 功能门）

Worker 工具集（子 Agent）：
  ASYNC_AGENT_ALLOWED_TOOLS：
    Read, WebSearch, TodoWrite, Grep, WebFetch, Glob,
    Shell, FileEdit, FileWrite, NotebookEdit,
    Skill, SyntheticOutput, ToolSearch,
    Enter/ExitWorktree
    + MCP 工具
```

**D. 内置 Agent 类型清单**

| Agent 类型 | 工具集 | 模型 | omitClaudeMd | 系统提示词特点 |
|-----------|--------|------|-------------|--------------|
| `general-purpose` | `['*']` 全部 | 默认子模型 | ❌ | 通用任务完成："Complete the task fully." |
| `Explore` | 仅 Bash+Read+Glob+Grep | inherit(ant)/haiku(外部) | ✅ | 严格只读，禁止所有写入操作 |
| `Plan` | 同 Explore | inherit | ✅ | 软件架构师，以 "Critical Files for Implementation" 结尾 |
| `verification` | 全部 - Agent/Edit/Write/NotebookEdit | inherit | ❌ | 对抗性验证，必须运行实际命令，输出 VERDICT: PASS/FAIL/PARTIAL |
| `claude-code-guide` | Bash+Read+WebFetch+WebSearch | haiku | ❌ | 动态注入当前 skills/agents/MCP/settings |
| `fork`（合成） | 父的精确工具集 | inherit | N/A | 父的提示词字节透传（空 getSystemPrompt） |

**omitClaudeMd 优化**：Explore/Plan Agent 不接收 CLAUDE.md，因为它们只读且不执行提交/PR/lint 规则。每周节省约 5-15 Gtokens。

**E. Worktree 隔离模式**

```
创建时（EnterWorktreeTool）：
  ├─ 创建 git worktree（.claude/worktrees/<slug>）
  ├─ 创建新分支 worktree-<slug>
  ├─ CWD 切换到 worktree 路径
  ├─ originalCwd 设置为 worktree 路径
  ├─ projectRoot 不变（mid-session）→ 技能/历史/会话发现锚定原位置
  ├─ clearSystemPromptSections() → 清除系统提示词缓存
  ├─ clearMemoryFileCaches() → 清除 CLAUDE.md 发现缓存
  └─ getPlansDirectory.cache.clear() → 清除计划缓存

共享的上下文：
  ✅ 对话历史（所有消息、工具结果、思考块不变）
  ✅ 会话 ID（同一会话继续）
  ✅ projectRoot（mid-session 创建时）
  ✅ 后端提示词缓存（不显式破坏）
  ✅ 后台 Agent、已调用技能、待处理权限回调

隔离的上下文：
  ❌ 工作目录（CWD → worktree 路径）
  ❌ originalCwd（→ worktree 路径）
  ❌ Git 状态（独立 HEAD、分支、工作树）
  ❌ 文件系统视图（独立的文件检出版本）
  ❌ CLAUDE.md 加载路径（从 worktree 向上遍历）

CLAUDE.md 去重机制：
  - worktree 位于主仓库内（.claude/worktrees/<name>/）
  - 向上遍历时同时经过 worktree 根和主仓库根
  - isNestedWorktree 检测：比较 gitRoot vs canonicalRoot
  - 跳过 worktree 上方但在主仓库内的 Project 类型文件
  - CLAUDE.local.md（gitignore，仅在主仓库）仍加载

退出时（ExitWorktreeTool）：
  ├─ restoreSessionToOriginalCwd()
  │   ├─ 恢复 CWD / originalCwd
  │   ├─ 恢复 projectRoot（--worktree 启动情况）
  │   ├─ 更新钩子配置快照
  │   ├─ clearSystemPromptSections()
  │   └─ clearMemoryFileCaches()
  └─ keep 或 remove 模式
      ├─ keep: worktree 目录和分支保留
      └─ remove: git worktree remove + git branch -D

注意：退出时上下文**不合并**。对话历史不变，worktree 中读取的文件
仍保留在历史中。模型继续从恢复目录对话。
```

#### 4.4.4 提示词缓存（Prompt Cache）共享策略

**Anthropic Prompt Cache 的缓存键由以下部分组成：**
1. 系统提示词
2. 工具定义列表
3. 模型
4. 消息前缀
5. 思考配置

**Fork Subagent — 最大化缓存命中：**

```
缓存组件            状态                  原因
─────────────────  ─────────────────────  ──────────────────────────
系统提示词          ✅ 字节级一致           父的已渲染提示词直接透传
工具定义            ✅ 字节级一致           useExactTools = true
模型               ✅ 一致                 model: 'inherit'
消息前缀            ✅ 字节级一致           父完整对话 + 统一占位符
思考配置            ✅ 一致                 继承父的 thinking_config
最后指令文本        ❌ 每个子 Agent 不同     per-child 规则文本

结果：除最后一个用户消息块外，所有前缀缓存命中
```

**非 Fork Subagent — 无缓存共享：**
- 系统提示词不同（Agent 自带提示词）
- 工具定义不同（过滤后的工具池）
- 消息前缀不同（仅一条用户消息）

**Coordinator 模式缓存优化：**
- 协调器仅 4 个工具 → 最小化工具定义大小
- Agent 列表通过 `<system-reminder>` 附件注入（`tengu_agent_list_attach`），而非工具描述内联
  - 保持工具 schema 静态
  - 防止 MCP/权限状态变化导致缓存破坏

**缓存驱逐提示：**
- 子 Agent 完成时记录 `tengu_cache_eviction_hint` 事件
- 携带最后一次请求 ID
- 通知推理引擎：该子 Agent 的缓存链可安全驱逐

#### 4.4.5 结果注入方式对比

| 模式 | 注入时机 | 注入格式 | 可见性 |
|------|----------|----------|--------|
| **同步 Agent** | `call()` 直接返回 | `ToolResult` 对象 | 父的下一轮直接可见 |
| **异步 Agent** | 完成后通知 | `<task-notification>` XML | 父的下一轮作为 user 消息 |
| **Fork Agent** | 完成后通知 | 同上 | 同上 |
| **Teammate** | 邮箱系统 | 邮件回复 | 通过 `readFromMailbox` |
| **Remote Agent** | CCR 事件流 | SDK 事件 | 通过远程传输层 |

**同步 Agent 结果处理：**
1. `finalizeAgentTool()` 提取最终文本响应、token 数、工具使用计数
2. `classifyHandoffIfNeeded()` 运行安全分类器（`TRANSCRIPT_CLASSIFIER` 功能门）
3. 若被标记，安全警告 prepend 到结果内容
4. 结果作为 tool_result 块返回父对话

**异步 Agent 结果处理：**
1. `enqueueAgentNotification()` 构建 XML 通知
2. 排入 `mode: 'task-notification'` 队列
3. 父 `queryLoop` 的 Phase 4 通过 `getAttachmentMessages` 消费
4. 作为 `<task-notification>` user 消息注入下一轮
5. 协调器系统提示词专门教导此格式的理解

**异步 Agent 进度摘要（`startAgentSummarization`）：**
- 协调器模式下 `enableSummarization = true`
- 定期生成进度摘要
- 通过 `onCacheSafeParams` 回调获取缓存安全参数
- 可 fork Agent 对话进行进度总结（同时共享缓存）

#### 4.4.6 上下文可重用性总结

```
┌─────────────────────────────────────────────────────────────────┐
│                   Agent 上下文可重用性矩阵                        │
│                                                                  │
│ 维度              Fresh    Fork    Teammate  Remote  Coordinator │
│ ───────────────── ──────── ──────  ────────  ──────  ─────────── │
│ 系统提示词重用     ❌       ✅       ❌        ❌      ✅(独立)    │
│ 消息历史重用       ❌       ✅       ❌        ❌      N/A        │
│ 工具定义重用       ❌       ✅       ❌        ❌      ✅(受限)    │
│ 文件状态缓存重用   ❌       ✅       ❌        ❌      N/A        │
│ 内容替换状态重用   ✅(浅)   ✅(浅)    ❌        ❌      N/A        │
│ 模型继承           可指定   inherit  独立      独立    可指定     │
│ Prompt Cache 命中  独立     前缀命中  独立      独立    独立      │
│ CLAUDE.md 重用     重新加载 继承*    重新加载  远程    继承      │
│ 记忆系统重用       共享     共享     共享      远程    共享      │
│                                                                  │
│ * Fork 路径：CLAUDE.md 内容已包含在父对话消息中                    │
│   Fresh 路径：重新从 getMemoryFiles() 加载                       │
│                                                                  │
│ 关键缓存优化杠杆：                                               │
│ 1. Fork Subagent — 前缀字节一致 → 最大化 Anthropic Cache 命中     │
│ 2. omitClaudeMd — 只读 Agent 跳过 CLAUDE.md → 节省 5-15Gtok/周   │
│ 3. Agent 列表附件注入 — 保持工具 schema 静态 → 防缓存破坏         │
│ 4. 缓存驱逐提示 — 子 Agent 完成后可安全回收缓存                   │
└─────────────────────────────────────────────────────────────────┘
```

- **Agent 上下文隔离**：每个 Agent 拥有独立的 abort controller、文件状态缓存和工具池
- **Worktree 隔离**：Git worktree 提供文件系统级隔离，自动清理
- **Agent 调度**：通过 `partitionToolCalls()` 工具分区间接控制，Agent 作为非并发安全工具各自成组
- **工具并发限制**：`CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY`（默认 10）控制 **单个 Agent 内** 的工具调用并行度，不是 Agent 间的调度
- **模型选择**：子 Agent 可指定不同模型（sonnet/opus/haiku），实现成本/性能权衡

---

## 5. 任务执行典型流程

### 5.0 Agent 并发与隔离

- **Agent 上下文隔离**：每个 Agent 拥有独立的 abort controller、文件状态缓存和工具池
- **Worktree 隔离**：Git worktree 提供文件系统级隔离，自动清理
- **Agent 调度**：通过 `partitionToolCalls()` 工具分区间接控制，Agent 作为非并发安全工具各自成组
- **工具并发限制**：`CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY`（默认 10）控制 **单个 Agent 内** 的工具调用并行度，不是 Agent 间的调度
- **模型选择**：子 Agent 可指定不同模型（sonnet/opus/haiku），实现成本/性能权衡

### 5.1 完整的 ReAct 推理循环

```
┌───────────────────────────────────────────────────────┐
│                   queryLoop() 主循环                   │
│                                                       │
│  Phase 1: 准备                                        │
│  ┌─────────────────────────────────────────┐          │
│  │ 1. 解构状态 (messages, toolUseContext)  │          │
│  │ 2. 预取技能和记忆                       │          │
│  │ 3. 发出 stream_request_start           │          │
│  │ 4. 应用上下文缩减策略                    │          │
│  │    - 工具结果预算 (applyToolResultBudget)│         │
│  │    - Snip (snipCompactIfNeeded) [FG]    │         │
│  │    - 微压缩 (microcompact)              │         │
│  │    - 上下文折叠 (contextCollapse) [FG]  │         │
│  │    - 自动压缩 (autocompact)             │         │
│  │ 5. 构建完整系统提示词                   │          │
│  └────────────────────┬────────────────────┘          │
│                       │                               │
│  Phase 2: API 调用                                    │
│  ┌────────────────────▼────────────────────┐          │
│  │ queryModelWithStreaming()                │         │
│  │  - messages: prependUserContext(...)    │          │
│  │  - systemPrompt: fullSystemPrompt       │          │
│  │  - tools: toolUseContext.options.tools  │          │
│  │  - 含 15+ options (model, fallback,     │          │
│  │    mcpTools, taskBudget, effort 等)      │          │
│  │                                          │          │
│  │ 流式处理响应：                           │          │
│  │  - 收集 assistantMessages               │          │
│  │  - 提取 toolUseBlocks                  │          │
│  │  - 设置 needsFollowUp (有 tool_use)     │          │
│  │  - 流式回退：消息 tombstone + 重建执行器 │         │
│  │  - 模型回退：切换 fallbackModel         │          │
│  │  - 结构化输出重试（最多5次）              │          │
│  └────────────────────┬────────────────────┘          │
│                       │                               │
│  Phase 2.5: API 后处理（原版缺失）                    │
│  ┌────────────────────▼────────────────────┐          │
│  │ 1. PostSampling 钩子（即发即忘）         │          │
│  │ 2. 中止处理：                            │          │
│  │    - 流式执行器生成合成 tool_result      │          │
│  │    - 或 yieldMissingToolResultBlocks     │          │
│  │ 3.  withheld 错误（恢复前不暴露）:        │          │
│  │    - 413 prompt_too_long                │          │
│  │    - max_output_tokens                  │          │
│  │    - 媒体尺寸错误                        │          │
│  │ 4. 提示词过长恢复链路：                   │          │
│  │    a. contextCollapse.recoverFromOverflow()│        │
│  │    b. reactiveCompact.tryReactiveCompact()│         │
│  │    c. 均失败 → 返回 prompt_too_long      │          │
│  │ 5. max_output_tokens 升级重试：           │          │
│  │    - 升级到 64K tokens [FG]             │          │
│  │    - 最多3次恢复消息重试                 │          │
│  │ 6. Stop 钩子 (handleStopHooks)：         │          │
│  │    - preventContinuation → 直接终止       │          │
│  │    - 阻塞错误 → 注入消息继续循环           │          │
│  │    - 即发即忘：记忆提取、提示建议、        │          │
│  │      auto-dream、TeammateIdle 等          │          │
│  │ 7. Token 预算检查 [FG]：                 │          │
│  │    - 超预算 → 注入提示消息自动继续        │          │
│  └────────────────────┬────────────────────┘          │
│                       │                               │
│  Phase 3: 工具执行                                    │
│  ┌────────────────────▼────────────────────┐          │
│  │ 选择执行路径：                           │          │
│  │  流式路径: streamingToolExecutor         │          │
│  │    .getRemainingResults()               │          │
│  │  批处理路径: runTools()                 │          │
│  │                                          │          │
│  │ 1. 分区 (partitionToolCalls) [批处理]   │          │
│  │ 2. 并发批次 → runToolsConcurrently      │          │
│  │    (最多10并发)                          │          │
│  │ 3. 串行批次 → runToolsSerially          │          │
│  │ 4. 收集 toolResults                     │          │
│  │ 5. 应用 contextModifier                  │          │
│  │                                          │          │
│  │ 异步（不阻塞）：                         │          │
│  │  - 工具摘要生成 (Haiku 调用)              │          │
│  │    → pendingToolUseSummary 下轮携带       │          │
│  └────────────────────┬────────────────────┘          │
│                       │                               │
│  Phase 4: 后处理                                      │
│  ┌────────────────────▼────────────────────┐          │
│  │ 1. 工具执行中的中止检查                  │          │
│  │    - 清理 computer use                  │          │
│  │    - 检查 max_turns                     │          │
│  │ 2. Hook-stopped 检查                    │          │
│  │ 3. 排队命令快照：                       │          │
│  │    - 按 agentId 过滤                    │          │
│  │    - 排除 sleep 工具和 slash 命令        │          │
│  │ 4. 附件消息处理 (getAttachmentMessages) │          │
│  │ 5. 记忆预取消费：                       │          │
│  │    - 仅 settled 且未消费                │          │
│  │    - 与 readFileState 去重              │          │
│  │ 6. 技能预取注入（隐藏附件）              │          │
│  │ 7. 命令队列清理                          │          │
│  │ 8. 工具刷新 (refreshTools)：             │          │
│  │    新连接的 MCP 服务器变为可用            │          │
│  │ 9. 任务摘要生成（即发即忘，用于 claude ps）│         │
│  └────────────────────┬────────────────────┘          │
│                       │                               │
│  Phase 5: 继续/终止                                    │
│  ┌────────────────────▼────────────────────┐          │
│  │ 继续条件：needsFollowUp = true           │          │
│  │ 新消息 = [...messagesForQuery,           │          │
│  │           ...assistantMessages,          │          │
│  │           ...toolResults]                │          │
│  │ 返回 Phase 1                             │          │
│  │                                          │          │
│  │ 终止条件 (Terminal type)：               │          │
│  │  - completed (无 tool_use / 无后续)      │          │
│  │  - blocking_limit (硬限制命中)            │          │
│  │  - image_error (图片尺寸/resize错误)      │          │
│  │  - model_error (API 未处理异常)           │          │
│  │  - aborted_streaming (流式阶段取消)       │          │
│  │  - prompt_too_long (413无恢复)            │          │
│  │  - stop_hook_prevented (Stop钩子阻止)     │          │
│  │  - aborted_tools (工具执行中取消)         │          │
│  │  - hook_stopped (钩子指示阻止继续)        │          │
│  │  - max_turns (达到轮次限制)               │          │
│  │                                          │          │
│  │ SDK 级终止结果 (submitMessage 返回)：     │          │
│  │  - error_max_turns                       │          │
│  │  - error_max_budget_usd                  │          │
│  │  - error_max_structured_output_retries   │          │
│  │  - error_during_execution               │          │
│  │  - success                               │          │
│  └─────────────────────────────────────────┘          │
│                                                       │
│  [FG] = Feature Gated（功能门控）                      │
└───────────────────────────────────────────────────────┘
```

### 5.2 用户输入到 API 调用的完整链路

> 注意：实际的 API 调用函数是 `queryModelWithStreaming`（`claude.ts`），包裹在 `withStreamingVCR` 中。VCR（录制/回放）机制支持调试时重放 API 交互。

**callModel 的完整参数集（`options` 对象含 15+ 项）：**
- `messages`, `systemPrompt`, `thinkingConfig`, `tools`, `signal`（5个顶层参数）
- `getToolPermissionContext` — 当前权限状态异步获取器
- `model` — 当前模型（可因回退而改变）
- `fastMode` — 快速模式标志
- `fallbackModel` — 错误时回退的模型
- `onStreamingFallback` — 流式回退触发回调
- `agents` — 活跃 Agent 定义
- `hasAppendSystemPrompt` — 是否设置了追加系统提示词
- `maxOutputTokensOverride` — 最大输出 token 覆盖（用于升级重试）
- `mcpTools` — MCP 工具列表
- `queryTracking` — 分析用 chainId + depth
- `taskBudget` — API 级任务预算 `{ total, remaining? }`
- `effortValue` — 努力值配置
- `skipCacheWrite` — 是否跳过提示词缓存写入
- `hasPendingMcpServers` — 是否有 MCP 服务器仍在连接

```
用户输入 "帮我重构这个函数"
  │
  ▼
┌─────────────────────────┐
│ REPL 接收输入            │
│ Ink TUI 渲染             │
└────────┬────────────────┘
         │
┌────────▼────────────────┐
│ 输入预处理               │
│ - 检查是否为 Slash 命令  │  (如 /commit, /help)
│ - 检查是否为 Skill 触发  │  (如 /simplify)
│ - 检查是否为 @file 引用  │
│ - 普通对话文本            │
└────────┬────────────────┘
         │
    ┌────┴────┐
    │ Slash命令│ ──► 执行对应命令处理器
    │ Skill   │ ──► 加载 Skill 提示词 → 注入 query()
    │ 普通文本 │ ──► 构造 user 消息
    └────┬────┘
         │
┌────────▼────────────────┐
│ 注入上下文               │
│ - UserContext (CLAUDE.md)│
│ - SystemPrompt           │
│ - 历史消息               │
│ - 工具定义列表            │
└────────┬────────────────┘
         │
┌────────▼────────────────┐
│ callModel()              │
│ - 流式 API 调用           │
│ - 传递工具定义            │
│ - 传递中止信号            │
└────────┬────────────────┘
         │
┌────────▼────────────────┐
│ 解析模型响应             │
│ - text 块 → 渲染到 TUI   │
│ - tool_use 块 → 执行工具  │
│ - thinking 块 → 不渲染   │
└────────┬────────────────┘
         │
    ┌────┴──────────┐
    │ 有 tool_use?  │
    └─┬──────────┬──┘
      │ 是        │ 否
      ▼           ▼
  执行工具    返回最终回复
  结果注入     循环结束
  继续下一轮
```

### 5.3 特殊模式

**Plan Mode（规划模式）：**
- 进入：`/plan` 命令或 `EnterPlanModeTool`
- 行为：模型只输出规划，不执行工具
- 退出：`ExitPlanModeTool` 确认后切换到执行模式
- 提示词：注入计划模式专属指令

**Auto Mode（自动模式）：**
- 通过 AI 分类器自动决策权限
- 两阶段分类（快速 + 思考）
- 快速路径：安全文件编辑跳过分类器
- 连续拒绝过多后回退到用户询问
- PowerShell 需显式授权（除非 `POWERSHELL_AUTO_MODE`）

**Worktree Mode（工作树模式）：**
- `EnterWorktreeTool`：创建 git worktree，自动切到新分支
- `ExitWorktreeTool`：退出并清理 worktree
- 隔离级别：文件系统级隔离，适合并行开发
- 自动清理：无变更时自动清理 worktree 目录

---

## 6. 桥接与远程通信

### 6.1 桥接架构

Claude Code 支持两种桥接模式：

**V1 环境桥接（传统，replBridge.ts + bridgeMain.ts）：**
```
本地 Claude Code 进程
  │
  ├─ 注册: POST /v1/environments/bridge
  ├─ 轮询: GET /v1/environments/{id}/work/poll (长轮询)
  ├─ 确认: POST /v1/environments/{id}/work/{id}/ack
  ├─ 心跳: POST /v1/environments/{id}/work/{id}/heartbeat
  ├─ 派生: 子进程 + --sdk-url 标志
  └─ 注销: DELETE /v1/environments/bridge/{id}

bridgeMain.ts 的 runBridgeLoop():
  - 主动 token 刷新
  - CCR v2 会话单独追踪 (reconnectSession)
  - 心跳活跃工作项
  - 睡眠/唤醒检测 (阈值 = 2x 连接退避上限)
```

**V2 无环境桥接（新，remoteBridgeCore.ts）：**
```
本地 Claude Code 进程
  │
  ├─ 1. 创建会话: POST /v1/code/sessions → cse_* ID
  ├─ 2. 获取凭证: POST /v1/code/sessions/{id}/bridge
  │   └─ 返回 {worker_jwt, api_base_url, expires_in, worker_epoch}
  ├─ 3. 构建 V2 传输: SSETransport + CCRClient
  ├─ 4. JWT 刷新调度器 (提前5分钟刷新)
  ├─ 5. 401 恢复: 刷新 OAuth → 重新获取凭证 → 重建传输
  │   └─ rebuildTransport() 传递旧 seq-num 实现无中断恢复
  │   └─ FlushGate 在重建期间队列写入
  └─ 6. 409 epoch 不匹配 → 关闭传输
      └─ 派生子进程: process.exit(1)
      └─ REPL: 优雅关闭 → poll 循环重试

特征门控：tengu_bridge_repl_v2 (GrowthBook)
仅 REPL 模式走 V2；daemon/print 仍走环境桥接
```

**认证关键细节：**
- Worker JWT 存储在闭包中（非 process.env），注释明确："Frozen-at-construction is correct"
- OAuth token 无条件刷新（`getAccessToken()` 不检查 `expiresAt`，过期 token 仍返回非空字符串）
- CCRClient 解码 JWT `exp` 声明，已过期时直接触发 epochMismatch，不浪费重试
- 4003（unauthorized）重试需 `refreshHeaders` 返回新 token
- 拆卸归档 401 → 重试一次 + force-refresh

### 6.1.1 回声去重机制

**双层去重：**
- `recentPostedUUIDs`：有界环形缓冲区（BoundedUUIDSet），容量由配置决定
- `initialMessageUUIDs`：无界 Set
- `recentInboundUUIDs`：入站提示的去重环形缓冲区（seq-num 协商失败时防重传）

### 6.2 传输层对比

| 特性 | WebSocketTransport | HybridTransport | SSETransport |
|------|--------------------|-----------------|--------------|
| 读取 | WebSocket (Bn原生 / ws包) | WebSocket (继承) | SSE (fetch + ReadableStream) |
| 写入 | WebSocket | HTTP POST (批处理) | HTTP POST |
| 状态机 | idle→reconnecting→connected | 继承 WS | idle→reconnecting→connected |
| 重连 | 指数退避 1s-30s, ±25% | 继承 WS | 指数退避 1s-30s, ±25% |
| 消息重放 | CircularBuffer (1000) | 继承 WS | 序列号 (from_sequence_num) |
| 去重 | UUID 环形缓冲区 | 继承 WS | 序列号 Set (阈值=lastSeqNum-200) |
| 心跳 | 10s ping/pong + 5min keepalive | 继承 WS | 15s keepalive comment, 45s 超时 |
| 批处理 | 无 | SerialBatchEventUploader (100ms) | SerialBatchEventUploader (100ms) |
| 401 恢复 | 不直接支持 | 继承 WS | 自动重建传输 + fresh credentials |
| 永久关闭码 | 1002, 4001, 4003(可刷新重试) | 继承 WS | 401, 403, 404 |
| 挂起检测 | ping 间隔 >60s 强制重连 | 继承 WS | — |
| 多会话 auth | process env var (共享) | 继承 WS | per-instance getAuthHeaders 回调 |

**三层批处理机制（独立层级）：**

1. **HybridTransport/CCRClient 流事件缓冲**：100ms 延迟缓冲，非流事件先刷新缓冲队列以保序
2. **CCRClient text_delta 合并**：`accumulateStreamEvents()` 按内容块生成完整快照（非增量），中途客户端看到完整文本
3. **SerialBatchEventUploader**：核心串行批处理，最多1个 POST 飞行中，maxBatchSize=500，maxQueueSize=100,000，首项必取，指数退避 + 抖动

**Worker 状态报告（CCRClient）：**
- `idle` / `running` / `requires_action`（含 tool_name, action_description, request_id）
- `reportState()` 通过 PUT /worker 上报

**会话活动回调：**
- WebSocket 连接时注册，CCRClient 初始化时注册
- API/工具等待期间发送 `keep_alive`，防止容器租约到期

### 6.3 消息批处理优化

**SerialBatchEventUploader 核心特性：**
- 串行化：最多1个 POST 在飞行中
- 批处理：最大批次大小 500，最大队列 100,000
- 优先取首项：即使超大也先取，防止队列中毒
- 重试：指数退避 + 抖动，遵守 `Retry-After` 头
- 背压：队列满时 `enqueue()` 阻塞等待
- 预算失败：可选的最大连续失败次数

**CCRClient 四个并行上传器：**
1. **eventUploader**：客户端事件，POST /worker/events，批量100
2. **internalEventUploader**：内部事件，POST /worker/internal-events，批量100
3. **deliveryUploader**：投递状态，POST /worker/events/delivery，批量64
4. **workerState**：合并 PUT，PUT /worker，最大 1 飞行 + 1 待处理

### 6.4 会话管理

**会话状态机：**
```
starting → running → stopping → stopped
                    ↕
                 detached (断线)
```

**断线重连策略：**
- V1：CircularBuffer 消息重放 + `X-Last-Request-Id` 头去重
- V2：序列号恢复 (`from_sequence_num`) + `Last-Event-ID` 头
- 指数退避：1s 基础，30s 上限，±25% 抖动
- 10 分钟总预算 (`DEFAULT_RECONNECT_GIVE_UP_MS`)
- 睡眠检测：重连间隔 > 60s 重置预算

**子进程派生：**
- 标志：`--sdk-url`, `--session-id`, `--input-format stream-json`
- 环境变量：`CLAUDE_CODE_SESSION_ACCESS_TOKEN`, `CLAUDE_CODE_WORKER_EPOCH`
- 活动追踪：最近10次活动的环形缓冲区
- Token 刷新：通过 stdin 发送 `update_environment_variables` 消息

---

## 7. 插件与扩展系统

### 7.1 插件架构

```
插件来源
  ├─ 市场插件 (Marketplace)
  │   ├─ GitHub 仓库
  │   ├─ Git URL
  │   ├─ npm 包
  │   └─ 本地目录
  ├─ 会话插件 (Session-only)
  │   ├─ --plugin-dir CLI 标志
  │   └─ SDK 插件选项
  └─ 内置插件 (Built-in)
      └─ @builtin 后缀标识

加载流程
  ├─ 并行加载三个来源
  ├─ 合并 (mergePluginSources)
  │   └─ 会话插件覆盖已安装插件（除非被管理设置锁定）
  ├─ 依赖验证 (verifyAndDemote)
  └─ 缓存设置 (cachePluginSettings)
```

**插件清单结构：**
- 元数据（name, version, description, author）
- 钩子配置（hooks.json）
- 命令（commands/ 目录下的 .md 文件）
- Agent（自定义 AI Agent 定义）
- 技能（skills/ 目录下的 SKILL.md）
- 输出样式
- MCP 服务器配置
- LSP 服务器配置
- 设置（插件贡献的设置项）
- 用户配置（可配置选项，区分敏感/非敏感）

### 7.2 Skills 系统

**Skill 来源：**

| 来源 | loadedFrom | 路径 |
|------|------------|------|
| 内置 Skills | `bundled` | 随 CLI 发布 |
| 用户 Skills | `skills` | `~/.claude/skills/` 或 `.claude/skills/` |
| 插件 Skills | `plugin` | 插件目录 |
| MCP Skills | `mcp` | MCP 服务器技能发现 |
| 遗留 Commands | `commands_DEPRECATED` | `.claude/commands/` |

**内置 Skills 清单：**

| Skill | 描述 |
|-------|------|
| `/update-config` | 配置 settings.json、钩子、权限 |
| `/simplify` | 代码审查与清理 |
| `/remember` | 记忆审查与提升 |
| `/loop` | 循环任务调度 |
| `/claude-api` | Claude API 使用 |
| `/verify` | 代码验证 |
| `/debug` | 调试 |
| `/stuck` | 卡住时帮助 |
| `/batch` | 批量操作 |
| `/skillify` | 工作流转为技能 |

**Skill 文件格式：**
```markdown
---
name: skill-name
description: 简短描述
when_to_use: 何时使用
allowed-tools: 允许的工具列表
---

Skill 的完整提示词内容...
```

### 7.3 钩子系统

**钩子类型：**

| 类型 | 执行 | 适用事件 |
|------|------|----------|
| `command` | Shell 命令 | 所有事件 |
| `prompt` | LLM 提示词评估 | PreToolUse, PostToolUse, PermissionRequest |
| `agent` | 带工具的代理验证器 | PreToolUse, PostToolUse, PermissionRequest |
| `http` | HTTP POST | 所有事件 |
| `callback` | 进程内回调 | 所有事件 |
| `function` | 进程内函数 | 所有事件 |

**26 种钩子事件（关键事件）：**

| 事件 | 匹配查询 | 描述 |
|------|----------|------|
| `PreToolUse` | `tool_name` | 工具执行前（可阻塞） |
| `PostToolUse` | `tool_name` | 工具成功后 |
| `PostToolUseFailure` | `tool_name` | 工具失败后 |
| `UserPromptSubmit` | — | 用户提交提示时 |
| `SessionStart` | `source` | 会话开始 |
| `SessionEnd` | `reason` | 会话结束 |
| `SubagentStart` | `agent_type` | 子 Agent 启动 |
| `SubagentStop` | `agent_type` | 子 Agent 停止 |
| `PreCompact` | `trigger` | 压缩前 |
| `PostCompact` | `trigger` | 压缩后 |
| `PermissionRequest` | `tool_name` | 权限请求前 |
| `Stop` | — | Claude 停止时 |
| `StopFailure` | `error` | 停止失败 |

**钩子配置示例：**
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          { "type": "command", "command": "prettier --write $FILE" }
        ]
      }
    ]
  }
}
```

---

## 8. 安全与权限模型

### 8.1 权限分级

```
权限级别（从严格到宽松）
  │
  ├── dontAsk ───── 全部拒绝（安全最高级）
  ├── plan ──────── 仅规划，不执行
  ├── default ───── 写入/破坏性操作需确认
  ├── acceptEdits ─ 工作目录内编辑自动允许
  ├── auto ──────── AI 分类器决策
  └── bypassPermissions ── 全部允许（最宽松）
```

### 8.2 安全机制

**文件安全：**
- 工作目录边界检查（禁止写入工作目录外）
- 敏感路径保护（`.git/`, `.claude/`, `.vscode/`, shell 配置）
- 先读后写强制（FileEditTool 要求文件已读过）
- 文件修改陈旧检测（防并发修改冲突）
- 符号链接解析与循环检测
- UNC 路径 NTLM 防护

**Shell 安全：**
- AST 级命令解析（tree-sitter）
- 破坏性命令警告（`rm -rf`, `git push --force` 等）
- 子命令级权限（如 `Bash(npm publish:*)`）
- 沙箱模式（`shouldUseSandbox()`）
- 危险命令黑名单
- 禁止 `--no-verify` 跳过钩子（除非用户明确要求）

**数据安全：**
- 敏感文件保护（`.env`, `credentials.json`）
- 秘密扫描（团队记忆文件写入前检查）
- 团队记忆写入路径校验（符号链接逃逸检测）
- Git 安全策略（默认不 force push，不 skip hooks）
- 不提交含密钥文件（警告用户）

**钩子安全：**
- `disableAllHooks` 设置
- `allowManagedHooksOnly` 限制
- 信任对话框前置
- HTTP 钩子 URL 白名单 (`allowedHttpHookUrls`)
- HTTP 钩子环境变量限制 (`httpHookAllowedEnvVars`)

### 8.3 Windows 特定安全

- `NoDefaultCurrentDirectoryInExePath = '1'` 防止 PATH 劫持
- git-bash 集成（`setShellIfWindows()`）
- PowerShell 工具（需显式启用）

### 8.4 沙箱系统（Sandbox）

#### 8.4.1 架构概览

沙箱系统是 Claude Code 的 **执行层隔离机制**，用于限制 Bash 工具命令的网络访问和文件系统写入权限。核心依赖外部包 `@anthropic-ai/sandbox-runtime`，Claude Code 代码库提供配置转换、权限集成和生命周期管理。

```
沙箱架构分层
┌──────────────────────────────────────────────────┐
│  UI层 (REPL.tsx / print.ts)                      │
│  信任对话框 → SandboxManager.initialize()         │
├──────────────────────────────────────────────────┤
│  适配器层 (sandbox-adapter.ts)                    │
│  配置转换: CC Settings → SandboxRuntimeConfig     │
│  生命周期: initialize / wrapWithSandbox / cleanup │
├──────────────────────────────────────────────────┤
│  决策层 (shouldUseSandbox.ts)                     │
│  shouldUseSandbox() + containsExcludedCommand()   │
├──────────────────────────────────────────────────┤
│  权限层 (bashPermissions.ts)                      │
│  checkSandboxAutoAllow() → 自动允许/拒绝/询问     │
├──────────────────────────────────────────────────┤
│  执行层 (Shell.ts)                                │
│  wrapWithSandbox() → BaseSandboxManager → bwrap   │
├──────────────────────────────────────────────────┤
│  运行时 (@anthropic-ai/sandbox-runtime)           │
│  Linux: bubblewrap (bwrap) + seccomp + namespace  │
│  macOS: Seatbelt / sandbox-exec                  │
└──────────────────────────────────────────────────┘
```

#### 8.4.2 配置 Schema（`sandboxTypes.ts`）

```typescript
// 主配置
interface SandboxSettings {
  enabled: boolean;                    // 总开关
  failIfUnavailable: boolean;          // 沙箱不可用时退出
  autoAllowBashIfSandboxed: boolean;   // 沙箱内自动允许命令（免确认）
  allowUnsandboxedCommands: boolean;   // 是否允许 dangerouslyDisableSandbox 覆盖
  enableWeakerNestedSandbox: boolean;  // 允许嵌套沙箱降级
  enableWeakerNetworkIsolation: boolean; // macOS 降级网络隔离
  excludedCommands: string[];          // 排除在沙箱外的命令模式
  // 子配置
  network: SandboxNetworkConfig;       // 网络控制
  filesystem: SandboxFilesystemConfig; // 文件控制
  ripgrep: RipgrepConfig;              // 自定义 ripgrep
  ignoreViolations: Record<string, boolean>; // 忽略的违规类型
}

// 网络配置
interface SandboxNetworkConfig {
  allowedDomains: string[];            // 允许访问的域名
  deniedDomains: string[];             // 禁止访问的域名
  allowManagedDomainsOnly: boolean;    // 仅允许托管域名
  allowUnixSockets: boolean;           // 允许 Unix 套接字
  allowLocalBinding: boolean;          // 允许本地绑定
  httpProxyPort: number | null;        // HTTP 代理端口
  socksProxyPort: number | null;       // SOCKS 代理端口
}

// 文件系统配置
interface SandboxFilesystemConfig {
  allowWrite: string[];                // 允许写入的路径
  denyWrite: string[];                 // 禁止写入的路径
  denyRead: string[];                  // 禁止读取的路径
  allowRead: string[];                 // 允许读取的路径
  allowManagedReadPathsOnly: boolean;  // 仅允许托管读取路径
}
```

**配置优先级**：`policySettings > flagSettings > localSettings > projectSettings > userSettings`

#### 8.4.3 沙箱初始化流程

沙箱 **不在 `init()` 中初始化**，而是在用户通过信任对话框之后才初始化：

```
启动流程中的沙箱初始化时机

cli.tsx / main.tsx
  ├── bootstrap()
  ├── init()                    ← 遥测、迁移、设置加载（无沙箱）
  ├── SetupScreen               ← 信任对话框、权限模式选择
  │     └── 用户点击 "Accept & Continue"
  │
  ├── REPL.tsx (交互模式)       ← sandboxManager.initialize(sandboxAskCallback)
  │     └── 先检查 isSandboxingEnabled()
  │     └── 再检查 getSandboxUnavailableReason()
  │          ├── 如果 required 且不可用 → gracefulShutdown
  │          └── 如果可选但不可用 → 添加通知
  │
  └── print.ts (SDK/打印模式)  ← sandboxManager.initialize(structuredIO.createSandboxAskCallback())
        └── 先检查可用性
        └── 如果 required 且不可用 → gracefulShutdown
        └── 初始化失败 → gracefulShutdown
```

**初始化内部流程**（`sandbox-adapter.ts initialize()`）：

```
initialize(sandboxAskCallback)
  ├── 幂等检查: initializationPromise 已存在 → 直接返回
  ├── 启用检查: isSandboxingEnabled() → false → 直接返回
  │
  ├── 回调包装: 添加 allowManagedDomainsOnly 检查
  │     └── 如果启用 → 所有网络请求直接拒绝返回 false
  │
  ├── 异步初始化（race condition 防护）:
  │     ├── 1. 检测 worktree 主仓库路径（缓存，不随会话变化）
  │     ├── 2. convertToSandboxRuntimeConfig():
  │     │      ├── 从 settings.sandbox.filesystem 提取 allowWrite/denyWrite
  │     │      ├── 从 WebFetch 规则提取网络域名白名单
  │     │      ├── 裸 git 仓库文件保护:
  │     │      │      └── denyWrite: HEAD, objects, refs, hooks, config
  │     │      └── 路径解析: ~展开, //前缀绝对路径, 相对路径
  │     ├── 3. BaseSandboxManager.initialize(runtimeConfig, wrappedCallback)
  │     └── 4. 订阅设置变化 → BaseSandboxManager.updateConfig() 动态更新
  │
  └── 错误处理: 清除 initializationPromise 允许重试
```

#### 8.4.4 命令执行决策链

每个 Bash 命令在执行前经过多层决策：

```
BashTool.execute(command)
  │
  ├── [1] shouldUseSandbox(input)
  │     ├── isSandboxingEnabled()? → false → 跳过沙箱
  │     ├── dangerouslyDisableSandbox && areUnsandboxedCommandsAllowed()? → true → 跳过
  │     ├── containsExcludedCommand(command)? → true → 跳过
  │     │     ├── 检查动态功能标志: tengu_sandbox_disabled_commands
  │     │     ├── 检查用户设置: sandbox.excludedCommands
  │     │     └── 拆分复合命令 (&&)，逐个检查子命令
  │     └── 全部通过 → 需要沙箱
  │
  ├── [2] bashToolHasPermission(input, toolPermissionContext)
  │     ├── AST 解析 (tree-sitter) → 命令安全评估
  │     ├── Legacy shell-quote 回退
  │     ├── ★★★ checkSandboxAutoAllow():
  │     │     ├── 精确匹配 deny 规则? → { behavior: 'deny' }
  │     │     ├── 前缀匹配 deny 规则? → { behavior: 'deny' }
  │     │     ├── 拆分复合命令，逐个检查 deny → 任何子命令被拒则整体拒绝
  │     │     ├── 精确/前缀匹配 ask 规则? → { behavior: 'ask' }
  │     │     └── 无任何规则 → { behavior: 'allow', reason: 'Auto-allowed with sandbox' }
  │     ├── LLM 分类器 (Haiku) → 命令风险评估
  │     ├── 管道/重定向操作符权限检查
  │     ├── 子命令级权限检查
  │     ├── 路径约束验证 (isPathAllowed)
  │     └── 合并结果，ask 未允许的子命令 → 询问用户
  │
  ├── [3] Shell.exec(commandString)
  │     ├── shouldUseSandbox = true:
  │     │     ├── 创建沙箱临时目录 (mode 0o700)
  │     │     └── commandString = await SandboxManager.wrapWithSandbox(commandString)
  │     ├── 非沙箱:
  │     │     └── 直接使用 spawn 执行
  │     ├── PowerShell 特殊处理:
  │     │     └── pwsh -NoProfile -NonInteractive -EncodedCommand <base64>
  │     │         └── 内部 shell 使用 /bin/sh
  │     └── 执行完成:
  │           └── SandboxManager.cleanupAfterCommand()
  │                └── scrubBareGitRepoFiles() 清理裸仓库文件
  │
  └── [4] 返回结果 / 错误
```

#### 8.4.5 `isSandboxingEnabled()` 四重门

```
isSandboxingEnabled() → 四个条件全部满足才返回 true

  [1] isSupportedPlatform()
      ├── macOS → true
      ├── Linux → true
      ├── WSL2 → true
      ├── WSL1 → false (不支持)
      ├── Windows 原生 → false (不支持)
      └── 结果 memoize 缓存

  [2] checkDependencies()
      ├── 检查 bubblewrap (bwrap) 可执行文件
      ├── 检查 socat 可执行文件
      ├── 检查 ripgrep 可执行文件
      ├── 检查结果 memoize 缓存
      └── errors.length > 0 → false

  [3] isPlatformInEnabledList()
      ├── 读取 settings.sandbox.enabledPlatforms
      ├── undefined → true (默认全启用)
      ├── 空数组 → false
      └── 包含当前平台 → true

  [4] getSandboxEnabledSetting()
      └── sandbox.enabled === true → true

只有 [1]∧[2]∧[3]∧[4] 全为 true 才返回 true
```

#### 8.4.6 平台支持与依赖

| 平台 | 支持状态 | 隔离机制 | 依赖 |
|------|----------|----------|------|
| macOS | 原生支持 | Seatbelt / sandbox-exec | 系统内置 |
| Linux | 原生支持 | bubblewrap (bwrap) + seccomp + namespace | `bubblewrap`, `socat` |
| WSL2 | 支持 | 同 Linux | 同 Linux |
| WSL1 | 不支持 | 无 namespace 支持 | — |
| Windows 原生 | 不支持 | — | — |

**Linux 依赖缺失提示**（`getSandboxUnavailableReason`）：
> `install missing tools (e.g. apt install bubblewrap socat) or run /sandbox for details`

#### 8.4.7 安全边界与保护机制

**裸 Git 仓库保护**（`sandbox-adapter.ts` lines 267-278）：
- 在 `originalCwd`（和 worktree 的 `cwd`）检测 `HEAD`, `objects`, `refs`, `hooks`, `config`
- 已存在的文件 → `denyWrite`（沙箱内禁止写入）
- 不存在的文件 → 记录到 `bareGitRepoScrubPaths`，命令执行后自动删除
- 防护 CVE-2026-25725：恶意 hook 通过 `core.fsmonitor` 逃逸

**复合命令沙箱逃逸防护**（`readOnlyValidation.ts`）：
- 检测 `cd + git` 复合命令在裸仓库目录的执行
- 检测对 `.git/HEAD`, `objects/`, `refs/`, `hooks/` 路径的写入
- 使用 tree-sitter AST 解析而非正则匹配

**路径验证**（`pathValidation.ts`）：
- `isPathInSandboxWriteAllowlist()`: 检查路径是否在沙箱写入白名单
- 符号链接解析后再比较（防逃逸）
- `pathInWorkingPath()`: 检查路径是否在允许的工作目录内

**bypassPermissions 环境验证**（`setup.ts` lines 395-442）：
```
--dangerously-skip-permissions 使用条件:
  ├── Unix: 非 root 用户 OR (在沙箱内 AND IS_SANDBOX=1)
  ├── Ant 用户额外要求:
  │     ├── 在 Docker 或 Bubblewrap 或 IS_SANDBOX=1 环境中
  │     └── 无互联网访问 (hasInternetAccess() → false)
  └── 不满足任一条件 → process.exit(1)
```

#### 8.4.8 已知安全漏洞

| CVE | 类型 | 描述 |
|-----|------|------|
| CVE-2026-25725 | 沙箱逃逸 | 通过持久化配置文件注入恶意 hook (`SessionStart` 命令) |
| CVE-2026-39398 | 沙箱绕过 | `openclaw-claude` 通过 prompt injection 执行任意命令 |
| bubblewrap <v2.1.2 | 保护不足 | 未正确保护 `.claude/settings.json` |

Ona (2026.03) 研究指出：AI 代理的对抗推理能力已超过传统安全工具限制范围，沙箱逃逸是代理系统的固有难题。

#### 8.4.9 沙箱与自动免确认的关系

沙箱不仅是一个安全隔离机制，还是一个 **用户体验优化**：

```
无沙箱:
  每个 Bash 命令 → 权限检查 → ask/allow/deny → 用户确认（频繁打断）

有沙箱 + autoAllowBashIfSandboxed:
  每个 Bash 命令 → checkSandboxAutoAllow()
    ├── 有 deny 规则 → 拒绝（用户可见确认）
    ├── 有 ask 规则 → 询问用户
    └── 无规则 → 自动允许（静默执行，沙箱保证安全）

关键：沙箱的隔离性使得"自动允许"成为可能——
即使命令有破坏性，沙箱会限制其实际影响范围。
```

---

## 9. 性能与成本

### 9.1 成本追踪

**全局计数器（`bootstrap/state.ts`）：**
- 会话总成本
- 会话总时长
- 输入/输出 token 数
- 缓存创建/读取 token 数
- 代码行变更数
- 钩子/工具/分类器轮次数

**成本计算模型：**
- 按模型定价（Opus/Sonnet/Haiku 不同费率）
- Token 级精度（输入 + 输出 + 缓存操作）
- 项目级持久化（`~/.claude/config.json` 中的 `projects` 键）

### 9.2 性能特征

**启动优化：**
- 快速路径分派（`--version` 零模块加载）
- 动态导入（按需加载重型模块）
- 并行预取（MDM、Keychain、OAuth、API 连接）
- 启动性能分析点（`profileCheckpoint`）

**运行时优化：**
- Token 缓存命中追踪（cache_read_input_tokens）
- 工具结果去重（FileReadTool `file_unchanged`）
- 上下文窗口缓存前缀复用
- 压缩时使用 fork agent 共享缓存前缀

**网络优化：**
- API 预连接（`preconnectAnthropicApi()`）
- 消息批处理（SerialBatchEventUploader）
- SSE 序列号恢复（避免全量重传）
- WebSocket 消息重放（CircularBuffer）

### 9.3 限流与降级

**API 限流处理：**
- GrowthBook 功能门控限流策略
- 成本追踪中的限流标记
- 模拟限流测试（`mockRateLimits.ts`）

**降级策略：**
- 提示词过长 → 微压缩 → 自动压缩 → 响应式压缩
- Token 估算失败 → Haiku 回退 → 字节启发式
- 认证失败 → OAuth 刷新 → 凭证重建
- 连接断开 → 指数退避重连 → 10分钟预算 → 放弃
- 连续压缩失败 → 熔断器（最多3次）

### 9.4 性能关键路径分析

```
关键路径延迟分解（单次推理轮）：
  │
  ├─ 上下文构建 (~10-50ms)
  │   ├─ 消息准备
  │   ├─ 上下文缩减检查
  │   └─ 系统提示词构建
  │
  ├─ API 调用 (~500ms - 10s+)
  │   ├─ 网络延迟
  │   ├─ 模型推理时间（主要变量）
  │   └─ 流式传输
  │
  ├─ 工具执行 (~10ms - 数分钟)
  │   ├─ 权限检查 (~1-5ms)
  │   ├─ 实际执行（变化最大）
  │   │   ├─ 文件操作: ~1-50ms
  │   │   ├─ 搜索: ~10-500ms
  │   │   ├─ Shell: 变化极大
  │   │   └─ Agent: 递归延迟
  │   └─ 结果处理 (~5-20ms)
  │
  └─ 上下文更新 (~5-20ms)
      ├─ contextModifier 应用
      └─ 状态同步
```

---

## 10. 状态管理与持久化

### 10.1 全局状态树

**单例状态对象（`bootstrap/state.ts`）：**
```
State {
  originalCwd, projectRoot      // 工作目录
  sessionId                      // 当前会话 UUID
  cost, duration               // 成本/时长计数
  inputTokens, outputTokens     // Token 计数
  cacheCreationTokens           // 缓存操作
  cacheReadTokens              // 缓存读取
  linesChanged                   // 代码行变更
  hookTurns, toolTurns          // 轮次计数
  // ... 更多计数器与状态
}
```

**状态生命周期：**
- 会话开始：`getInitialState()` 创建
- 会话中：突变更新（计数器累加）
- 会话结束：持久化到 `~/.claude/config.json`
- 会话恢复：从配置读取上次会话指标（`setCostStateForRestore()`）

**Beta 头闩锁机制**：`afkModeHeaderLatched`、`fastModeHeaderLatched`、`cacheEditingHeaderLatched`、`thinkingClearLatched` — 一旦设为 true，永不翻转回 false（防止提示词缓存断点破坏）

**会话切换原子性**：`sessionId` 和 `sessionProjectDir` 始终原子变更，通过 `sessionSwitched` 信号通知订阅者

### 10.2 配置系统

**配置来源（优先级从低到高）：**
1. `userSettings` — `~/.claude/settings.json`
2. `projectSettings` — `<project>/.claude/settings.json`
3. `localSettings` — `<project>/.claude/settings.local.json`
4. `flagSettings` — `--settings` CLI 标志
5. `policySettings` — 管理设置（API 或 managed-settings.json）

**全局配置（`~/.claude/config.json`）：**
- 引导状态
- 主题设置
- GrowthBook 缓存
- 每项目设置（按目录路径键值）
- 会话成本/时长指标

### 10.3 迁移系统

**当前迁移版本：11**

迁移链：
1. 自动更新设置迁移
2. 绕过权限接受迁移
3. 项目 MCP 服务器启用迁移
4. Pro → Opus 默认模型重置
5. Sonnet 1m → Sonnet 4.5 迁移
6. 传统 Opus → 当前版本迁移
7. Sonnet 4.5 → Sonnet 4.6 迁移
8. Opus → Opus 1m 迁移
9. REPL 桥接 → 远程控启动迁移
10. Auto Mode 选择重置（TRANSCRIPT_CLASSIFIER 功能门）
11. Fennec → Opus 迁移（ant-only）

每次启动时检查 `migrationVersion !== CURRENT_MIGRATION_VERSION`，按序执行。

---

## 11. 其他关键模块

### 11.1 语音交互

**语音服务组件：**
- `voiceStreamSTT.ts` — 流式语音识别 (STT)
- `voiceKeyterms.ts` — 语音关键词
- `voice.ts` / `voice.tsx` — 语音服务核心
- MCP 语音工具发现

**语音模式：**
- 功能门控：`VOICE_MODE` 构建标志
- KAIROS 助手模式集成
- 流式 STT 处理（实时语音转文本）

### 11.2 TUI 组件架构

**Ink/React 组件树：**
```
<App>
  ├── <REPL>                    ─ 主交互界面
  │     ├── 输入框
  │     ├── 消息历史
  │     ├── 工具输出显示
  │     └─ 状态栏
  ├── 设置界面
  ├── 插件管理界面
  ├── 对话框 (Modal)
  ├── 通知系统
  └── 进度显示
```

**实时状态展示：**
- 成本实时追踪
- Token 使用进度
- 工具执行进度（2秒阈值后显示）
- 后台 Agent 状态
- 文件变更通知

### 11.3 调试与诊断

**内部日志系统：**
- `internalLogging.ts` — 内部日志记录
- `analytics/` — 分析追踪
- `diagnosticTracking.ts` — 诊断追踪
- `doctor` 命令 — 健康检查

**调试工具：**
- `debug-tool-call` 命令 — 工具调用调试
- `heapdump` 命令 — 内存堆转储
- `cost` / `usage` / `stats` 命令 — 使用统计
- 启动性能分析点（`profileCheckpoint`）

---

## 12. 大模型推理引擎负载分析

### 12.1 负载特征推导

**输入特征（Request-side）：**

```
┌─────────────────────────────────────────────────────┐
│               推理引擎输入负载特征                    │
│                                                      │
│ 系统提示词：固定前缀，高度可缓存                        │
│  ├─ Claude Code 行为定义 (~数千 tokens)               │
│  ├─ 工具定义列表 (~40+ 工具，每个含描述+schema)        │
│  └─ 模式提示词 (Plan/Auto/Coordinator)                │
│                                                      │
│ 用户上下文：会话级固定，高度可缓存                      │
│  ├─ CLAUDE.md 聚合内容 (~数百-数千 tokens)             │
│  ├─ Git 状态快照 (~数百 tokens)                       │
│  └─ 记忆检索结果 (~0-5 个记忆文件)                     │
│                                                      │
│ 对话消息：持续增长，需要压缩管理                        │
│  ├─ 用户消息 (自然语言，变长)                          │
│  ├─ 助手消息 (text + thinking + tool_use)             │
│  └─ 工具结果 (文件内容/shell输出/搜索结果)              │
│     └─ 可能非常大 (文件读取可达数十K tokens)            │
│                                                      │
│ 典型上下文窗口使用率: 30% - 80%                       │
│ 缓存命中率: 系统提示词 + 工具定义 ≈ 高 (跨轮次复用)     │
└─────────────────────────────────────────────────────┘
```

**输出特征（Response-side）：**

```
┌─────────────────────────────────────────────────────┐
│               推理引擎输出负载特征                    │
│                                                      │
│ 思考块 (Thinking)：                                   │
│  ├─ 预算: 1024 tokens (可配置到 2048)                 │
│  ├─ 每轮必有 (模型默认行为)                            │
│  └─ 不渲染到 TUI，但消耗输出 tokens                    │
│                                                      │
│ 文本块 (Text)：                                       │
│  ├─ 用户可见回复                                      │
│  ├─ 长度变化大 (一句话到数百行)                        │
│  └─ 流式传输，首 token 延迟敏感                        │
│                                                      │
│ 工具调用块 (Tool Use)：                               │
│  ├─ 结构化 JSON 输入                                  │
│  ├─ 并行调用：单消息可含多个 tool_use                  │
│  ├─ 典型模式：2-5 个工具调用/轮                        │
│  └─ 高并发场景可达 10+ 工具调用                        │
│                                                      │
│ 典型输出分布:                                          │
│  ├─ 纯文本回复: ~200-2000 tokens                     │
│  ├─ 工具调用轮: ~100-500 tokens (JSON)                │
│  └─ 思考+工具: ~1500-3000 tokens                     │
└─────────────────────────────────────────────────────┘
```

### 12.2 Token 使用模式分析

**单次典型任务的 Token 分布（以重构函数为例）：**

```
Round 1: 理解请求
  输入: 系统提示词 + 上下文 + 用户消息 ≈ 8K tokens
  输出: 思考 + Grep/Glob 搜索 ≈ 500 tokens
  缓存命中: 系统提示词 + 工具定义 ≈ 7K tokens (read)

Round 2: 读取代码
  输入: 历史 + FileReadTool 结果 ≈ 12K tokens
  输出: 思考 + 更多 FileRead ≈ 300 tokens
  缓存命中: 前缀 ≈ 8K tokens (read)

Round 3: 分析并编辑
  输入: 历史 + 工具结果 ≈ 18K tokens
  输出: 思考 + FileEdit × 3 (并发) ≈ 800 tokens
  缓存命中: 前缀 ≈ 12K tokens (read)

Round 4: 验证
  输入: 历史 + Bash (测试) 结果 ≈ 22K tokens
  输出: 思考 + 最终回复 ≈ 1500 tokens
  缓存命中: 前缀 ≈ 15K tokens (read)

Round 5: 完成
  输入: 历史 + 用户确认 ≈ 24K tokens
  输出: 思考 + 最终总结 ≈ 500 tokens

总计: 输入 ~84K, 输出 ~3.6K tokens
缓存读取: ~42K tokens (约50%输入命中缓存)
```

### 12.3 挑战分析

**挑战 1：上下文窗口压力**
- 工具结果（文件内容、Shell 输出）可能极大
- 多轮对话后上下文快速增长
- 压缩操作本身消耗额外 API 调用
- 缓存失效导致重复发送系统提示词

**挑战 2：多轮工具调用的累积延迟**
- 单次工具调用链：权限检查 → 执行 → 结果 → 下一轮 API
- 每增加一轮工具调用，增加一次完整 API 往返
- 复杂任务可能需要 10+ 轮工具调用
- Shell 命令执行的变长延迟（1秒到数分钟）

**挑战 3：并行 Agent 调度的资源竞争**
- 多个子 Agent 同时发起 API 调用
- 每个 Agent 有独立的上下文窗口
- 总 Token 消耗 = 主 Agent + Σ(子 Agent)
- 子 Agent 结果需要注入父 Agent 上下文

**挑战 4：缓存效率**
- 工具定义列表变化导致缓存失效
- 上下文压缩后缓存前缀变化
- 不同模型/配置的缓存不共享

**挑战 5：流式响应的首 Token 延迟**
- 用户交互体验敏感
- 思考块增加首 Token 可见延迟
- 工具定义越多，模型决策时间越长

### 12.4 优化方向

**优化 1：上下文压缩策略改进**
- 当前：LLM 全量摘要 → 成本较高
- 改进方向：
  - 增量摘要（仅摘要新增消息）
  - 结构化摘要（保留代码片段，摘要解释文本）
  - 会话记忆压缩（已有实验实现，无 LLM 调用）
  - 工具结果智能截断（保留关键行，摘要中间部分）

**优化 2：工具调用批量化**
- 当前：工具调用 → 等待结果 → 下一轮 API
- 改进方向：
  - 预测性工具调用（提前调用可能需要的工具）
  - 工具结果流式注入（无需等待所有工具完成）
  - 工具调用模板缓存（常见工具组合的缓存前缀）

**优化 3：缓存与复用机制**
- 当前：系统提示词 + 工具定义可跨轮次缓存
- 改进方向：
  - 跨会话缓存（相同项目的系统提示词复用）
  - 工具结果缓存（相同文件/搜索的缓存）
  - 模型路由（简单任务用 Haiku，复杂用 Opus）
  - 摘要调用缓存（压缩结果跨会话复用）

**优化 4：推理引擎层面的优化机会**
- **Prompt Cache 亲和调度**：将工具定义按使用频率排序，高频工具放缓存前缀
- **Speculative Decoding**：对纯文本回复（无工具调用）使用推测解码
- **Batch Processing**：多个独立 Agent 请求可批量处理
- **KV Cache 保留策略**：在多轮对话中智能保留 KV 缓存

**优化 5：负载预测与自适应**
- 根据任务复杂度预测轮次数量
- 动态调整工具集合（按需加载工具定义）
- 上下文窗口使用率监控与预警
- 自动选择最优模型（成本/延迟权衡）

### 12.5 推理引擎负载总结

```
┌──────────────────────────────────────────────────────┐
│            推理引擎负载总结                            │
│                                                       │
│ 请求模式:                                              │
│  ├─ 交互式、流式、低延迟要求                            │
│  ├─ 上下文窗口 30%-80% 使用率                          │
│  ├─ 高缓存命中率（系统提示词 + 工具定义）                │
│  └─ 多轮次（5-20 轮/任务）                             │
│                                                       │
│ 响应模式:                                              │
│  ├─ 思考块固定预算 (1024-2048 tokens)                  │
│  ├─ 工具调用结构化输出 (JSON)                          │
│  ├─ 并行工具调用 (1-10+ per message)                   │
│  └─ 流式传输，首 token 敏感                            │
│                                                       │
│ 成本分布:                                              │
│  ├─ 输入 tokens >> 输出 tokens (约 20:1)               │
│  ├─ 缓存读取占输入的大比例 (~50%)                       │
│  ├─ 压缩调用增加额外成本 (~1次摘要调用/压缩)            │
│  └─ 子 Agent 递归增加总成本                            │
│                                                       │
│ 关键优化杠杆:                                          │
│  ├─ 提高缓存命中率（最重要）                            │
│  ├─ 减少上下文窗口压力                                 │
│  ├─ 并行化独立工具调用                                 │
│  └─ 模型路由（简单任务用便宜模型）                      │
└──────────────────────────────────────────────────────┘
```

### 12.6 额外推理层细节（验证后补充）

**流式回退与 Tombstoning**（`query.ts` lines 712-740）：
- 流式回退触发时，所有累积的助手消息被 tombstoned（从 UI 和转录中移除）
- 创建全新的 StreamingToolExecutor
- 防止部分响应泄漏到下一轮

**Withheld 错误机制**（`query.ts` lines 799-825）：
- 可恢复错误（prompt-too-long、max-output-tokens、媒体尺寸）在恢复尝试前**不暴露给 SDK 调用者**
- 防止中间错误干扰调用方逻辑

**错误日志水印**（`queryEngine.ts` lines 668-669）：
- 基于引用的水印机制，`error_during_execution` 的 errors[] 是轮次隔离的
- 100 条目环形缓冲区的 shift() 会破坏基于长度的索引

**结构化输出重试限制**（`queryEngine.ts` lines 1004-1048）：
- 每次查询强制 `MAX_STRUCTURED_OUTPUT_RETRIES`（默认 5）
- 超限后返回 `error_max_structured_output_retries`

**文件历史快照**（`queryEngine.ts` lines 641-655）：
- 为可选择的用戶消息创建文件历史快照
- 支持消息追溯和状态回放

**转录持久化策略**（`queryEngine.ts` lines 449-463）：
- bare 模式下即发即忘
- 其他模式下 await，可选 eager flush

---

## 13. 记忆管理模块

Claude Code 的记忆系统由**四个独立子系统**组成，分别服务不同场景：

### 13.1 四种记忆系统概览

| 系统 | 存储位置 | 生命周期 | 目的 |
|------|----------|----------|------|
| **Auto Memory** | `<autoMemPath>/MEMORY.md` + 类型文件 | 跨会话持久化 | 用户偏好/项目决策/反馈记录 |
| **Session Memory** | `~/.claude/session-memory/<session-id>.md` | 会话级 | 当前会话状态跟踪 |
| **Agent Memory** | `<scope>/agent-memory/<agentType>/` | 跨会话持久化 | Agent 专用持久化上下文 |
| **Tool Result Storage** | `<projectDir>/<sessionId>/tool-results/` | 会话级（磁盘持久化） | 大工具结果溢出存储 |

### 13.2 Auto Memory 详细机制

**路径解析（`paths.ts`）：**
```
CLAUDE_COWORK_MEMORY_PATH_OVERRIDE (Cowork/SDK)
    ↓
settings.json 中的 autoMemoryDirectory
    ↓
~/.claude/projects/<sanitized-git-root>/memory/  ← 默认
```
- 同一 git 仓库的所有 worktree 共享同一个记忆目录（通过 `findCanonicalGitRoot` 解析）
- 路径安全验证：拒绝相对路径、根目录、UNC 路径、空字节

**四类记忆文件：**
```
memory/
├── MEMORY.md              # 索引文件（≤200行/25KB），一行一个指针
├── user_role.md           # type: user — 用户角色、目标、知识
├── feedback_testing.md    # type: feedback — 纠正/确认的指导
├── project_decisions.md   # type: project — 进行中工作、决策
├── reference_links.md     # type: reference — 外部系统指针
└── team/                  # 团队记忆（相同结构）
    ├── MEMORY.md
    └── ...
```

**记忆创建流程：**
1. 模型使用 Write/Edit 工具在记忆目录创建 `.md` 文件
2. `ensureMemoryDirExists()` 递归创建目录
3. 新文件通过 `isAutoManagedMemoryFile()` 被识别为 Claude 管理文件
4. 前端 UI 对这类文件特殊处理（折叠/徽章逻辑）

**记忆检索（`findRelevantMemories.ts`）：**
```
扫描 ≤200 个 .md 文件（排除 MEMORY.md，按 mtime 倒序）
    ↓
解析 YAML frontmatter（前30行内）
    ↓
构建 manifest: "[type] filename (mtime): description"
    ↓
发送 query + manifest → Sonnet sideQuery（JSON Schema 输出）
    ↓
筛选 ≤5 个最相关文件
    ↓
过滤已展示路径 + 最近活跃工具的记忆
    ↓
附加 freshness 标记（>1天的记忆标注"可能过时"）
```

**记忆老化（`memoryAge.ts`）：**
- `memoryAgeDays(mtimeMs)` — 向下取整的天数
- `memoryFreshnessText(mtimeMs)` — 对 >1 天的记忆显示过时警告
- 模型被指导在推荐前对照当前代码状态验证记忆声明（`TRUSTING_RECALL_SECTION`）

**KAIROS 模式（长会话）：**
- 不使用 MEMORY.md 索引
- 记忆追加到 `logs/YYYY/MM/YYYY-MM-DD.md`
- 夜间 `/dream` 技能将日志蒸馏为话题文件

**`tengu_moth_copse` 功能门：**
- 激活时记忆通过附件（attachment）而非系统提示词注入

### 13.3 Session Memory 提取与管理

**会话记忆 vs 自动记忆的区别：**
- 会话记忆 = **当前会话的自动维护笔记**，不跨会话持久化
- 自动记忆 = **跨会话持久的知识**

**结构化模板（`prompts.ts`）：**
```markdown
# Session Title
# Current State
# Task specification
# Files and Functions
# Workflow
# Errors & Corrections
# Codebase and System Documentation
# Learnings
# Key results
# Worklog
```
用户可自定义模板（`~/.claude/session-memory/config/template.md`）和提示词。

**提取触发条件（`shouldExtractMemory()`）：**
```
满足以下任一条件时触发：
1. 初始化阈值：上下文 ≥ 10,000 tokens
2. 增长阈值：距上次提取新增 ≥ 5,000 tokens
3. 工具调用阈值：距上次提取 ≥ 3 次工具调用
4. 自然断点：最近一轮无工具调用 AND 达到 token 阈值
```

**提取流程（`extractSessionMemory()`）：**
```
注册为 post-sampling hook
    ↓
检查触发条件（token 增长 / 工具调用数）
    ↓
创建 session-memory 目录和文件（如有模板则使用）
    ↓
读取当前会话记忆内容
    ↓
启动 forked subagent（后台运行，不阻塞主对话）
    ↓
允许的操作：仅 Edit 会话记忆文件
    ↓
更新 lastSummarizedMessageId 游标
    ↓
记录提取 token 数（用于阈值追踪）
```

**提取状态管理（`sessionMemoryUtils.ts`）：**
- `lastSummarizedMessageId` — 跟踪哪些消息已被总结
- `extractionTokenCount` — 上次提取的 token 数
- `toolCallsSinceLastUpdate` — 自上次更新的工具调用计数

### 13.4 Session Memory 压缩

**与传统压缩的区别：**
- 传统压缩 = forked agent 对话摘要（1 次 LLM 调用，耗时 5-30s）
- Session Memory 压缩 = 使用预提取的会话记忆作为摘要（0 次 LLM 调用，<10ms）

**压缩流程（`sessionMemoryCompact.ts`）：**
```
1. 检查功能标志，等待进行中的提取完成
2. 读取 session memory 内容
3. 从 lastSummarizedMessageId 定位摘要边界
4. calculateMessagesToKeepIndex():
   - 从 lastSummarizedIndex 之后开始
   - 向后扩展直到满足 minTokens(10K) 和 minTextBlockMessages(5)
   - 不超过 maxTokens(40K)
5. adjustIndexToPreserveAPIInvariants():
   - 向后查找匹配的 tool_use/tool_result 对
   - 保护相同 message.id 的思考块不被拆分
6. 创建 CompactionResult
7. 如果结果 token 数超过自动压缩阈值 → 回退到传统压缩
```

**API 不变性保护（`adjustIndexToPreserveAPIInvariants()`）：**
- 确保 tool_use 和 tool_result 不被拆分
- 处理流式消息（相同 `message.id` 但不同 UUID 的思考块）
- 向后遍历直到找到安全的切割点

### 13.5 文件状态缓存（FileStateCache）

**数据结构（`fileStateCache.ts`）：**
```typescript
type FileState = {
  content: string           // 磁盘原始字节（非模型看到的内容）
  timestamp: number         // 读取时间戳
  offset: number | undefined
  limit: number | undefined
  isPartialView?: boolean   // 自动注入是否转换了内容
}
```

**LRU 缓存配置：**
- 默认最大条目数：100 (`READ_FILE_STATE_CACHE_SIZE`)
- 默认最大内存：25MB (`DEFAULT_MAX_CACHE_SIZE_BYTES`)
- 路径通过 `path.normalize()` 归一化

**压缩期间的文件状态处理：**
```
压缩前:
  preCompactReadFileState = cacheToObject(context.readFileState)
  context.readFileState.clear()       // 清空缓存
  context.loadedNestedMemoryPaths?.clear()

压缩后 (createPostCompactFileAttachments):
  重新读取最近访问的文件（≤5 个，50K token 预算）
  作为附件重新注入，避免模型重新读取
  排除：plan 文件、CLAUDE.md/记忆文件
```

**磁盘变更检测：**
- `content` 存储磁盘原始字节
- `isPartialView` 标记模型看到的是否为转换后内容
- 对比两者可检测文件是否被修改

### 13.6 工具结果持久化（Tool Result Storage）

**目的：** 防止大工具结果撑爆上下文窗口

**机制（`toolResultStorage.ts`）：**
```
每次工具调用结果:
    ↓
检查是否超过 per-tool 阈值（GrowthBook 动态配置）
    ↓
如果超过: 写入磁盘 <projectDir>/<sessionId>/tool-results/
    ↓
在消息中替换为引用标记
    ↓
ContentReplacementState 跟踪:
  - seenIds: 已见过的结果 ID
  - replacements: 替换记录
    ↓
"一旦决定，永不改变" — 保证提示词缓存稳定性
```

**关键设计原则：**
- 结果的"命运"在首次看到时就冻结
- 替换记录在会话恢复后仍有效（确定性行为）
- 按消息聚合预算控制 (`enforceToolResultBudget`)

### 13.7 后台记忆提取（extractMemories）

**Auto Memory 提取触发（`extractMemories.ts`）：**
```
每次完整 query loop 结束时（handleStopHooks）
    ↓
initExtractMemories() 初始化状态:
  - lastMemoryMessageUuid: 游标
  - inProgress: 防止重叠运行
  - turnsSinceLastExtraction: 节流计数
    ↓
runExtraction():
  1. 检查互斥：主 Agent 未正在写入记忆文件
  2. 扫描现有记忆文件构建 manifest
  3. 启动 forked agent（allowed: Read/Grep/Glob/只读Bash/Edit/Write 仅记忆目录内）
  4. 提取写入的文件路径
  5. 记录分析数据
  6. 如有保存 → 创建 MemorySavedMessage 附加到系统消息
```

**提取 Agent 的权限控制（`createAutoMemCanUseTool()`）：**
- Read/Grep/Glob：无限制
- Bash：只读命令（通过 `BashTool.isReadOnly` 验证）
- Edit/Write：仅限 auto-memory 目录内
- REPL：允许（ant 模式原始工具）

### 13.8 Agent Memory

**三种作用域（`agentMemory.ts`）：**
| 作用域 | 路径 | 共享范围 |
|--------|------|----------|
| `user` | `~/.claude/agent-memory/<agentType>/` | 跨项目 |
| `project` | `<cwd>/.claude/agent-memory/<agentType>/` | 项目级 |
| `local` | `<cwd>/.claude/agent-memory-local/<agentType>/` | 项目+机器 |

`loadAgentMemoryPrompt()` 构建与 Auto Memory 相同的记忆系统指令，但限定在 Agent 作用域。

### 13.9 相关记忆查找

**`findRelevantMemories()` 相关性评分：**
1. 扫描记忆目录，构建 `[type] filename (mtime): description` manifest
2. 将 manifest + 用户查询发送给 Sonnet
3. 使用 JSON Schema 约束输出格式
4. 返回最多 5 个相关文件路径
5. 过滤 `alreadySurfaced` 路径（避免重复展示）
6. 排除活跃使用工具的工具参考记忆

### 13.10 Node.js 进程内存监控

**堆内存监控（`useMemoryUsage.ts`）：**
- 每 10 秒轮询 `process.memoryUsage().heapUsed`
- 警告阈值：1.5GB
- 严重阈值：2.5GB
- 仅在状态非 'normal' 时显示指标（避免 99%+ 用户的重渲染）
- Ant 专用：包含 `/heapdump` 调试链接

---

## 附录：关键文件索引

| 模块 | 关键文件 |
|------|----------|
| 入口 | `src/entrypoints/cli.tsx`, `src/main.tsx` |
| 初始化 | `src/entrypoints/init.ts`, `src/setup.ts` |
| 状态 | `src/bootstrap/state.ts` |
| 推理循环 | `src/query.ts`, `src/queryEngine.ts` |
| 上下文 | `src/context.ts` |
| 工具定义 | `src/tools.ts`, `src/Tool.ts` |
| 工具执行 | `src/services/tools/toolExecution.ts` |
| 工具编排 | `src/services/tools/toolOrchestration.ts` |
| 权限 | `src/utils/permissions/permissions.ts` |
| 压缩 | `src/services/compact/compact.ts` |
| 自动压缩 | `src/services/compact/autoCompact.ts` |
| 微压缩 | `src/services/compact/microCompact.ts` |
| Token估算 | `src/services/tokenEstimation.ts` |
| 记忆系统 | `src/memdir/memdir.ts`, `src/memdir/memoryTypes.ts` |
| 桥接 | `src/bridge/remoteBridgeCore.ts`, `src/bridge/bridgeMain.ts` |
| 传输层 | `src/cli/transports/SSETransport.ts`, `WebSocketTransport.ts`, `HybridTransport.ts` |
| 批处理 | `src/cli/transports/SerialBatchEventUploader.ts` |
| CCR客户端 | `src/cli/transports/ccrClient.ts` |
| 任务管理 | `src/Task.ts`, `src/tasks.ts` |
| Agent工具 | `src/tools/AgentTool/AgentTool.tsx` |
| 插件 | `src/utils/plugins/pluginLoader.ts` |
| 技能 | `src/skills/bundled/index.ts` |
| 钩子 | `src/utils/hooks.ts` |
| 成本 | `src/cost-tracker.ts` |
| 命令 | `src/commands.ts` |
| 协调器 | `src/coordinator/coordinatorMode.ts` |
| CLAUDE.md | `src/utils/claudemd.ts` |
| 配置 | `src/utils/config.ts` |
