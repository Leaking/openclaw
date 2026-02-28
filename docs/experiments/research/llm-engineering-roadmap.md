# OpenClaw 大模型工程精读路线图

> 通过精读 OpenClaw 源码，系统学习大模型应用开发中的核心工程知识。

## 项目全景

OpenClaw 是一个 **多通道 AI Agent 网关**，核心能力包括：
- 跨 20+ 消息平台统一的 AI 助理（Telegram / Discord / Slack / Signal / WhatsApp / iMessage / Matrix 等）
- 完整的 Agent 执行循环（工具调用、推理、流式输出）
- 向量记忆与 RAG 检索
- 多 LLM Provider 支持与自动故障转移
- 插件化架构与 Hook 扩展体系
- 子 Agent 编排

技术栈：TypeScript (ESM) / Node 22+ / SQLite + sqlite-vec / Playwright / Zod

---

## 阶段一：基础架构认知（1-2 周）

> 目标：理解项目的整体骨架和数据流向

### 1.1 项目结构概览

**阅读顺序：**

| 文件 | 内容 | 学习要点 |
|------|------|----------|
| `package.json` | 依赖总览 | 了解核心依赖：`@mariozechner/pi-*` (Agent 框架)、`@anthropic-ai/sdk`、各通道 SDK |
| `src/entry.ts` | CLI 入口 | 程序启动流程 |
| `src/cli/gateway-cli.ts` | 网关启动命令 | 理解 gateway 作为核心服务如何启动 |
| `src/gateway/server.impl.ts` | 网关服务器实现 | Express + WebSocket 双协议、插件加载 |
| `src/gateway/server-http.ts` | HTTP 路由注册 | 所有 HTTP 端点一览 |

**关键概念：**
- **Gateway** = 中心化服务，接收所有通道消息，分发给 Agent 处理
- **Channel** = 消息通道（Telegram / Discord / Slack 等）
- **Agent** = LLM 驱动的 AI 助理，拥有工具和记忆
- **Session** = 一次对话上下文，持久化到磁盘

### 1.2 配置系统

| 文件 | 学习要点 |
|------|----------|
| `src/config/schema.ts` | Zod schema 驱动的配置定义（大型项目配置管理范式）|
| `src/config/io.ts` | YAML 配置读写、环境变量替换 |
| `src/config/types.models.ts` | 模型类型定义：`MODEL_APIS` 枚举所有支持的 LLM API 协议 |

---

## 阶段二：Agent 执行循环（2-3 周）

> 目标：掌握一个消息从进入到回复的完整生命周期

### 2.1 消息处理主流程

这是项目最核心的数据流，理解后等于理解了 50% 的系统：

```
用户消息 → 通道 SDK 接收 → Gateway 路由 → Session 加载
    → System Prompt 构建 → Agent 执行循环（LLM ↔ Tools）
    → 流式响应 → 通道 SDK 发送 → 用户看到回复
```

**精读顺序：**

| 步骤 | 文件 | 学习要点 |
|------|------|----------|
| 1. 消息路由 | `src/routing/resolve-route.ts` | 多层绑定解析（peer → guild → team → account → channel → default） |
| 2. 回复入口 | `src/auto-reply/reply/agent-runner.ts` | `runReplyAgent()` — 理解完整回复编排流程 |
| 3. Agent 执行 | `src/agents/pi-embedded-runner/run.ts` | `runEmbeddedPiAgent()` — 重试、故障转移、压缩处理 |
| 4. 单次尝试 | `src/agents/pi-embedded-runner/run/attempt.ts` | Session 创建、工具加载、Hook 调用 |
| 5. 事件流 | `src/agents/pi-embedded-subscribe.ts` | 流式事件聚合器：message/tool/lifecycle 事件分发 |
| 6. 故障回退 | `src/auto-reply/reply/agent-runner-execution.ts` | `runAgentTurnWithFallback()` — 模型/Provider 级别回退 |

### 2.2 System Prompt 工程

> 学习如何为 Agent 构建高质量的系统提示词

| 文件 | 学习要点 |
|------|----------|
| `src/agents/system-prompt.ts` | `buildAgentSystemPrompt()` — 分段式 Prompt 构建：身份、技能、记忆、工具、工作区、运行时 |
| `src/agents/system-prompt-params.ts` | Prompt 参数收集与组装 |
| `src/agents/sanitize-for-prompt.ts` | Prompt 注入防护 |

**学习重点：**
- 分段组合模式：`mode: "full" | "minimal" | "none"` 控制详略
- 动态注入：工具列表、记忆召回指令、工作区上下文
- 插件扩展点：`beforePromptBuild` Hook 允许插件修改系统提示词

### 2.3 思考/推理模式

| 文件 | 学习要点 |
|------|----------|
| `src/auto-reply/thinking.ts` | 推理等级系统："off" / "low" / "medium" / "high" |
| `src/agents/pi-embedded-runner/thinking.ts` | 流式推理状态管理 |
| `src/shared/text/reasoning-tags.ts` | `<think>` 标签解析 |

---

## 阶段三：Tool Calling 与 Function Calling（2 周）

> 目标：掌握工具系统的设计、注册、执行与防护

### 3.1 工具定义与注册

| 文件 | 学习要点 |
|------|----------|
| `src/agents/openclaw-tools.ts` | `createOpenClawTools()` — 工具工厂函数，按场景组装工具集 |
| `src/agents/tool-catalog.ts` | 工具目录与配置档（minimal / coding / messaging / full）|
| `src/agents/pi-tools.ts` | 核心工具策略与 Schema 构建 |
| `src/agents/pi-tools.schema.ts` | Schema 标准化（不同 Provider 的 JSON Schema 差异处理） |

### 3.2 典型工具实现（挑 3-4 个精读）

| 文件 | 工具类型 | 学习要点 |
|------|----------|----------|
| `src/agents/tools/message-tool.ts` | 消息发送 | 跨通道消息路由、参数校验 |
| `src/agents/tools/web-search.ts` | Web 搜索 | 外部 API 调用、结果格式化 |
| `src/agents/tools/memory-tool.ts` | 记忆检索 | RAG 检索工具化 |
| `src/agents/tools/sessions-spawn-tool.ts` | 子 Agent 生成 | 多 Agent 协作入口 |
| `src/agents/tools/browser-tool.ts` | 浏览器操作 | 复杂工具的状态管理 |
| `src/agents/tools/common.ts` | 工具通用工具 | 参数读取、错误处理、权限控制 |

### 3.3 工具执行防护

| 文件 | 学习要点 |
|------|----------|
| `src/agents/pi-tools.before-tool-call.ts` | `runBeforeToolCallHook()` — 工具调用前验证 |
| `src/agents/tool-loop-detection.ts` | 工具调用死循环检测 |
| `src/agents/pi-embedded-runner/tool-result-truncation.ts` | 工具结果截断（防上下文爆炸）|
| `src/agents/pi-embedded-runner/tool-result-context-guard.ts` | 工具结果大小守卫 |
| `src/agents/schema/clean-for-gemini.ts` | 不同 Provider 的 Schema 兼容处理 |

---

## 阶段四：Memory 与 RAG（2-3 周）

> 目标：掌握向量记忆系统的完整设计

### 4.1 记忆核心

| 文件 | 学习要点 |
|------|----------|
| `src/memory/manager.ts` | 核心记忆管理器 — SQLite + FTS5 + 向量索引 |
| `src/memory/memory-schema.ts` | 数据库 Schema：chunks / files / embeddings 表设计 |
| `src/memory/search-manager.ts` | 搜索实现：向量 + 关键词混合搜索 |
| `src/memory/hybrid.ts` | 混合搜索策略 |

### 4.2 Embedding 系统

| 文件 | 学习要点 |
|------|----------|
| `src/memory/embeddings.ts` | Embedding Provider 抽象层 |
| `src/memory/embeddings-openai.ts` | OpenAI Embedding 客户端实现 |
| `src/memory/embeddings-gemini.ts` | Gemini Embedding 客户端 |
| `src/memory/embeddings-voyage.ts` | Voyage AI Embedding |
| `src/memory/embeddings-remote-fetch.ts` | 远程 Batch API 支持（并发控制 + 轮询）|
| `src/memory/embedding-chunk-limits.ts` | 分块 Token 限制 |
| `src/memory/embedding-model-limits.ts` | 各模型限制参数 |

### 4.3 搜索质量优化

| 文件 | 学习要点 |
|------|----------|
| `src/memory/mmr.ts` | Maximal Marginal Relevance — 多样性排序 |
| `src/memory/temporal-decay.ts` | 时间衰减 — 越新的记忆权重越高 |
| `src/memory/manager-embedding-ops.ts` | Embedding 操作管理（增量更新、去重）|

### 4.4 LanceDB 扩展

| 文件 | 学习要点 |
|------|----------|
| `extensions/memory-lancedb/` | 可插拔向量数据库后端示例 |

### 4.5 记忆与 Session 的交互

| 文件 | 学习要点 |
|------|----------|
| `src/auto-reply/reply/memory-flush.ts` | 压缩前记忆持久化 — 防止上下文丢失 |
| `src/auto-reply/reply/agent-runner-memory.ts` | Agent 运行中的记忆集成 |
| `src/agents/tools/memory-tool.ts` | Agent 通过工具访问记忆 |

---

## 阶段五：多模型 Provider 管理（1-2 周）

> 目标：理解如何抽象和管理多个 LLM Provider

### 5.1 Provider 注册与抽象

| 文件 | 学习要点 |
|------|----------|
| `src/agents/models-config.providers.ts` | 30+ Provider 目录：baseUrl / api / auth / 模型列表 |
| `src/agents/model-catalog.ts` | 统一模型注册表 |
| `src/agents/model-selection.ts` | Provider/Model 名称标准化 |
| `src/agents/pi-embedded-runner/model.ts` | `resolveModel()` — 模型发现与解析 |

**学习重点：**
- `MODEL_APIS` 枚举：`openai-completions` / `anthropic-messages` / `google-generative-ai` / `bedrock-converse-stream` / `ollama` 等
- 每个 Provider 的认证方式：API Key / OAuth / AWS SDK / Token

### 5.2 流式响应处理

| 文件 | 学习要点 |
|------|----------|
| `src/agents/pi-embedded-runner/extra-params.ts` | StreamFn 包装器模式 — 为不同 Provider 注入特定参数 |
| `src/gateway/openai-http.ts` | OpenAI 兼容的 SSE 端点 |
| `src/telegram/draft-stream.ts` | 消息分块发送（适配通道的消息长度限制）|

**包装器链：**
```
基础 streamSimple()
  → createStreamFnWithExtraParams()       // 注入 temperature, maxTokens
  → createAnthropicBetaHeadersWrapper()    // Anthropic Beta headers
  → createOpenRouterWrapper()              // OpenRouter attribution
  → createOpenAIResponsesContextManagementWrapper()  // 服务端压缩
```

### 5.3 故障转移与容错

| 文件 | 学习要点 |
|------|----------|
| `src/agents/model-fallback.ts` | `runWithModelFallback()` — 模型级别重试编排 |
| `src/agents/failover-error.ts` | 错误分类：哪些错误触发故障转移 |
| `src/agents/auth-profiles.ts` | 认证 Profile 轮转 |

### 5.4 Prompt 缓存优化

| 文件 | 学习要点 |
|------|----------|
| `src/agents/pi-embedded-runner/cache-ttl.ts` | 缓存生命周期管理 |
| `src/agents/pi-embedded-runner/extra-params.ts` | `resolveCacheRetention()` — "none" / "short" (5m) / "long" (1h) |

---

## 阶段六：Session 管理与上下文压缩（1-2 周）

> 目标：理解长对话场景下的上下文管理策略

### 6.1 Session 持久化

| 文件 | 学习要点 |
|------|----------|
| `src/config/sessions/store.ts` | Session Store — TTL 缓存 (45s) + 磁盘持久化 + 容量管理 |
| `src/acp/session.ts` | 内存 Session Store — 空闲 TTL + 驱逐策略 |
| `src/agents/session-write-lock.ts` | 写锁 — 防止并发修改 |

### 6.2 对话历史管理

| 文件 | 学习要点 |
|------|----------|
| `src/auto-reply/reply/history.ts` | 历史构建 — LRU 驱逐（最大 1000 条）|
| `src/agents/pi-embedded-runner/history.ts` | Turn 限制 — 可配置的历史轮数 |
| `src/auto-reply/reply/session-usage.ts` | Token 用量追踪 |

### 6.3 Context Window Guard 与 Compaction

| 文件 | 学习要点 |
|------|----------|
| `src/agents/context-window-guard.ts` | 上下文窗口安全检查 |
| `src/agents/context.ts` | 上下文窗口大小发现（从模型元数据获取）|
| `src/agents/pi-embedded-subscribe.handlers.compaction.ts` | 自动压缩生命周期 |
| `src/auto-reply/reply/post-compaction-context.ts` | 压缩后上下文重建 |

**关键设计：**
- 当 Token 用量超过预留阈值时自动触发压缩
- 压缩前执行 Memory Flush — 将重要信息持久化到记忆中
- 使用 LLM 对历史对话生成摘要

---

## 阶段七：子 Agent 编排（1 周）

> 目标：理解多 Agent 协作的设计模式

### 7.1 子 Agent 生命周期

| 文件 | 学习要点 |
|------|----------|
| `src/agents/subagent-registry.ts` | 子 Agent 注册中心 — 生命周期追踪、孤儿检测 |
| `src/agents/subagent-lifecycle-events.ts` | 生命周期事件：spawned / completed / error / killed |
| `src/agents/subagent-announce.ts` | 结果通知流 — 指数退避重试 |
| `src/agents/subagent-announce-queue.ts` | 通知队列管理 |

### 7.2 子 Agent 工具

| 文件 | 学习要点 |
|------|----------|
| `src/agents/tools/sessions-spawn-tool.ts` | `sessions_spawn` — 创建子 Agent |
| `src/agents/tools/subagents-tool.ts` | `subagents` — 管理子 Agent |
| `src/agents/tools/sessions-send-tool.ts` | 跨 Session 消息传递 |
| `src/agents/tools/sessions-list-tool.ts` | Session 列表查询 |

### 7.3 Hook 扩展点

| 文件 | 学习要点 |
|------|----------|
| `src/plugins/hooks.ts` | 子 Agent 相关 Hook：`subagentSpawning` / `subagentSpawned` / `subagentEnded` |

---

## 阶段八：插件化与 Hook 体系（1-2 周）

> 目标：学习可扩展架构的设计范式

### 8.1 插件 SDK 与注册

| 文件 | 学习要点 |
|------|----------|
| `src/plugin-sdk/index.ts` | 插件 SDK 导出 |
| `src/plugins/types.ts` | `OpenClawPluginApi` — 插件注册 API |
| `src/plugins/discovery.ts` | 插件发现机制 |
| `src/plugins/loader.ts` | 动态 ESM 加载 |
| `src/plugins/registry.ts` | `PluginRegistry` — 统一注册表 |

### 8.2 Hook 系统

| 文件 | 学习要点 |
|------|----------|
| `src/plugins/hooks.ts` | `createHookRunner()` — 优先级驱动的 Hook 执行器 |
| `src/plugins/hook-runner-global.ts` | 全局单例 Hook Runner |

**24 个 Hook 点覆盖完整生命周期：**

| 分类 | Hook | 用途 |
|------|------|------|
| Agent 生命周期 | `before_agent_start` | 修改 Agent 配置 |
| | `before_prompt_build` | 修改系统提示词 |
| | `before_model_resolve` | 覆盖模型选择 |
| | `llm_input` / `llm_output` | 拦截 LLM 输入/输出 |
| 工具 | `before_tool_call` / `after_tool_call` | 工具调用前后处理 |
| 消息 | `message_received` / `message_sending` / `message_sent` | 消息管道 |
| Session | `session_start` / `session_end` | Session 生命周期 |
| 压缩 | `before_compaction` / `after_compaction` | 上下文压缩 |
| 子 Agent | `subagent_spawning` / `subagent_spawned` / `subagent_ended` | 子 Agent 生命周期 |

### 8.3 通道插件实现案例

挑选 1-2 个 Extension 精读：

| 扩展 | 学习要点 |
|------|----------|
| `extensions/msteams/` | 完整的第三方通道插件实现 |
| `extensions/memory-lancedb/` | 非通道型插件（存储后端替换）|
| `extensions/voice-call/` | 复杂特性插件（语音通话）|

---

## 阶段九：通道抽象与消息路由（1 周）

> 目标：学习统一多平台消息的架构设计

### 9.1 通道抽象层

| 文件 | 学习要点 |
|------|----------|
| `src/channels/plugins/types.plugin.ts` | `ChannelPlugin` 核心接口 — 所有通道的统一契约 |
| `src/channels/plugins/types.adapters.ts` | 12+ 适配器接口（Config / Outbound / Security / Group 等）|
| `src/channels/dock.ts` | 通道注册中心 |
| `src/channels/registry.ts` | 通道注册表 |

### 9.2 消息路由引擎

| 文件 | 学习要点 |
|------|----------|
| `src/routing/resolve-route.ts` | 多层绑定解析算法 |
| `src/routing/session-key.ts` | Session Key 构建（channel + account + thread）|
| `src/routing/account-lookup.ts` | 账户解析 |

### 9.3 典型通道实现

挑选一个内置通道精读（推荐 Telegram，代码最清晰）：

| 文件 | 学习要点 |
|------|----------|
| `src/telegram/` | Telegram Bot API 集成完整实现 |
| `src/discord/` | Discord.js 网关（含语音）|

---

## 阶段十：安全与工程化（1 周）

> 目标：学习生产级 AI 应用的安全与工程实践

### 10.1 安全防护

| 文件 | 学习要点 |
|------|----------|
| `src/security/external-content.ts` | 外部内容过滤 |
| `src/plugin-sdk/ssrf-policy.ts` | SSRF 防护策略 |
| `src/agents/sandbox/` | Agent 沙箱执行 |
| `src/gateway/auth.ts` | 网关认证 |
| `src/gateway/auth-rate-limit.ts` | 速率限制 |
| `SECURITY.md` | 安全信任模型 |

### 10.2 可观测性

| 文件 | 学习要点 |
|------|----------|
| `src/agents/usage.ts` | Token 用量标准化 |
| `src/infra/session-cost-usage.ts` | 成本聚合 |
| `src/infra/provider-usage.fetch.*.ts` | 各 Provider 计费 API |
| `extensions/diagnostics-otel/` | OpenTelemetry 集成 |

### 10.3 媒体处理

| 文件 | 学习要点 |
|------|----------|
| `src/media/store.ts` | 媒体文件存储与生命周期 |
| `src/media/fetch.ts` | 媒体获取与校验 |
| `src/media/image-ops.ts` | 图像处理（缩放、编码）|
| `src/media-understanding/` | 多模态理解 |

---

## 精读策略建议

### 由外到内

```
Gateway HTTP 入口 → 消息路由 → Agent 执行 → LLM 调用 → 工具执行 → 响应流式输出
```

### 由浅到深

1. **先跑起来**：`pnpm install && pnpm build && pnpm test`，确保项目可运行
2. **跟踪一条消息**：从 HTTP 请求进入到回复发出，打断点或加日志
3. **修改一个工具**：在 `src/agents/tools/` 中添加简单工具，体会注册与执行流程
4. **写一个插件**：参照 `extensions/` 中的示例，创建最小插件

### 每周产出

建议每周写一篇学习笔记，记录：
- 核心数据流图
- 关键设计决策及其权衡
- 与其他开源项目的对比（如 LangChain / AutoGen / CrewAI）
- 可以复用到自己项目的模式

---

## 学习收获预览

完成全部阶段后，你将掌握：

| 知识领域 | 在 OpenClaw 中对应的模块 |
|----------|-------------------------|
| Agent Loop 设计 | `src/agents/pi-embedded-runner/` |
| Tool/Function Calling | `src/agents/tools/` + `src/agents/pi-tools.*` |
| System Prompt 工程 | `src/agents/system-prompt.ts` |
| RAG / 向量记忆 | `src/memory/` |
| Embedding 多 Provider | `src/memory/embeddings-*.ts` |
| 多模型适配与故障转移 | `src/agents/models-config.providers.ts` + `model-fallback.ts` |
| 流式响应处理 | `src/agents/pi-embedded-subscribe.ts` |
| 上下文窗口管理 | `src/agents/context*.ts` + compaction |
| 子 Agent 编排 | `src/agents/subagent-*.ts` |
| 插件化架构 | `src/plugins/` + `src/plugin-sdk/` |
| Hook/中间件模式 | `src/plugins/hooks.ts` |
| 多通道消息抽象 | `src/channels/` + `src/routing/` |
| 安全与沙箱 | `src/security/` + `src/agents/sandbox/` |
| Token 计费与可观测性 | `src/agents/usage.ts` + `src/infra/` |

总预估时间：**10-16 周**（按每周 10-15 小时计）
