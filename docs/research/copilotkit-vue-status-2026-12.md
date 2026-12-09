# CopilotKit 最新进展与 Vue 支持调研报告

- **调研日期**：2026-12-09
- **调研对象**：`CopilotKit/CopilotKit` 上游仓库、npm 官方包、官方文档
- **对照仓库**：`dingdayu/vue-copilotkit`（本仓库）
- **结论级别**：官方 Vue 已是一等公民，本仓库需要重新定位

---

## 0. 一句话结论（TL;DR）

1. **CopilotKit 官方已经提供 Vue 3 SDK：`@copilotkit/vue`。** 当前 `latest` 为 **1.92.0**（2026-12-09 发布），`next` 为 **2.0.0-rc.69**（2026-12-08 发布）。Vue 与 React、Angular、React Native 并列，属于官方支持的前端框架，且 2.0 起与 React 共用同一套 chat core。
2. 官方 Vue 包不是“实验性占位”：包含 Provider、Chat/Sidebar/Popup、消息视图、输入框、建议、线程抽屉、附件、语音、工具渲染、HITL、Interrupt、共享状态、Generative UI、A2UI、MCP Apps、Inspector 等完整能力，并维护一份 React↔Vue 的 `PARITY.md` 持续对齐。
3. **本仓库本质上是 CopilotKit 1.53.0 时代 React UI 的 Vue 移植**（`runtime-client-gql` 消息模型 + 手写 AG-UI 事件转换），落后官方约 39 个 minor；在官方已经有 Vue 包的今天，继续“从零追官方”性价比很低。
4. **建议路线**：以官方 `@copilotkit/vue` 为内核，把本仓库收缩为“品牌化薄封装 + 中文示例 + 迁移工具”；只有 `CopilotTextarea`、自定义主题等官方不覆盖的能力才保留自研。若坚持独立实现，则必须先对齐 `@copilotkit/core` + `@ag-ui/client 1.x`，再按 P0/P1 补齐能力（详见第 7 节）。

---

## 1. 调研方法与证据来源

| 来源 | 用途 |
| --- | --- |
| npm registry `@copilotkit/vue` / `@copilotkit/core` | 版本、发布时间、依赖、peer 约束 |
| 官方文档 <https://docs.copilotkit.ai/vue> 及 sitemap 中的 50+ Vue 页面 | 快速开始、概念、API 参考 |
| <https://docs.copilotkit.ai/reference/vue> | 组件与 composable 列表 |
| <https://docs.copilotkit.ai/v2/whats-new-2.0>、`/migrate/v2` | 2.0 变更与迁移路径 |
| GitHub `CopilotKit/CopilotKit` 的 `packages/vue/`、`CHANGELOG.md`、`PARITY.md` | 实现边界、发布节奏、React↔Vue 对齐状态 |
| 解包 `@copilotkit/vue@1.92.0` 与 `2.0.0-rc.69` 的 `.d.ts` | 精确导出面与函数签名 |
| 本仓库源码（137 个文件，约 8.3k 行） | 现状盘点 |

> 说明：官方文档的 Vue 参考页正文由框架动态渲染，部分表格未直接返回；因此 API 面以 npm 包内 `.d.ts` 为准，文档用于语义解释。

---

## 2. CopilotKit 最新情况

### 2.1 版本与发布节奏

| 通道 | 版本 | 发布时间 | 含义 |
| --- | --- | --- | --- |
| `latest` | **1.92.0** | 2026-12-09 | 稳定线，仍在积极修复与发版 |
| `next` | **2.0.0-rc.69** | 2026-12-08 | 2.0 Release Candidate |
| `canary` | 1.88.1-canary.* | 2026-12-01 | 实验分支 |

- 1.x 与 2.0 **双轨并行**。1.92.0 与 rc.69 几乎同日发布，说明 1.x 短期内不会停更。
- 官方 Vue 包首次发布于 **1.57.1（2026-05-13）**，至今已有 **195 个版本**，迭代非常密集（平均每周多次）。
- 2.0 的定位是“一次大重构”，不是简单加功能：统一前端 chat core、运行时改为 AG-UI、工具参数改为 Standard Schema。

### 2.2 2.0 的核心变化（与 Vue 直接相关）

| 变化 | 1.x | 2.0 |
| --- | --- | --- |
| 导入方式 | 根入口 + `/v2` 子路径 | 根入口即 2.0；`/v2` 仅作废弃别名 |
| Chat 实现 | 各框架各自实现 | React / Vue / Angular / React Native 共用 `@copilotkit/core` 的 chat 逻辑 |
| 运行时 | GraphQL + service adapters | AG-UI agents；`createCopilotKitRuntimeHandler` 返回 fetch handler，可跑 Node/Bun/Deno/Workers |
| 内置模型 Agent | 各有实现 | `BuiltInAgent` 基于 TanStack AI |
| 工具参数 | `Parameter[]` | Standard Schema（Zod 4.2+ / Valibot / ArkType） |
| 样式 | 需 `import ".../styles.css"` | 组件自带样式，**删除样式导入** |
| 旧 API | 保留 | `useCopilotAction`、`useCopilotReadable` 等被移除 |
| Markdown | 自带 Streamdown | 改用 `@copilotkit/markdown`，**无代码高亮/数学公式/图表** |
| `CopilotTextarea` | 存在 | **无继任者**，官方建议自行用 textarea + hooks 实现 |

### 2.3 能力版图（2026-12）

- **Agent 协议**：AG-UI 1.0（1.76.0 起全面切换），支持前端工具、共享状态、Interrupt、活动消息、自定义消息。
- **生成式 UI**：工具渲染、Native Generative UI（1.81.0）、A2UI、Open Generative UI、Chart/Map 可选插件、MCP Apps。
- **会话体系**：`threadId` 生命周期、`useThreads`、`CopilotThreadsDrawer`、服务端历史回放、CopilotKit Intelligence（用户维度线程、学习、计费）。
- **人机协作**：`useHumanInTheLoop`（工具级审批）、`useInterrupt`（AG-UI 标准 interrupt + legacy 兼容）。
- **交互增强**：附件上传、语音录制/转写、推理消息、工具调用分组、消息编辑/分支、点赞点踩、朗读、重新生成。
- **可观测/治理**：Inspector（替代旧 dev console）、`onError`、License 横幅、WebMCP（1.91.0）、请求级 headers 构建器、`messageFilter`。

---

## 3. 官方 Vue 支持现状（重点）

### 3.1 支持状态

- 官方 README 将 React / Next.js 标为 **GA**，Vue 标为 **Supported**（未标 GA），但：
  - 文档已有完整 Vue 快速开始与 50+ 页面；
  - `packages/vue` 有独立测试、类型测试、构建目标；
  - `PARITY.md` 显示绝大多数 React↔Vue 条目为 `matched` 或 `intentional-divergence`，剩余缺口集中在 MCP Apps 与 Generative UI 的少数边界用例。
- **结论：Vue 是官方长期维护的一等前端，不再是“社区补丁”或“即将支持”。**

### 3.2 包与入口

```bash
npm install @copilotkit/vue
```

| 入口 | 作用 |
| --- | --- |
| `@copilotkit/vue` | 1.x 根入口：v2 API + v1 兼容包装（`CopilotKit`、`useCopilotAction`、`useCopilotReadable`、`useFrontendTool`） |
| `@copilotkit/vue/v2` | 1.x 中的 v2 API（推荐新代码使用） |
| `@copilotkit/vue/styles.css` | 1.x 预置 UI 样式 |
| `@copilotkit/vue/v2/generative-ui` | Native Generative UI |
| `@copilotkit/vue/v2/generative-ui/chart` | Chart 插件（可选 `chart.js` peer） |
| `@copilotkit/vue/v2/generative-ui/map` | Map 插件（可选 `maplibre-gl` peer） |

2.0 起：根入口就是新 API；不再需要 `styles.css`；`/v2` 保留为废弃别名。

**关键依赖（1.92.0）**：`@copilotkit/core@1.92.0`、`@ag-ui/client@1.0.5`、`@ag-ui/core@1.0.5`、`streamdown-vue@^1.0.29`、`@a2ui/web_core@0.15.0`、`lucide-vue-next`、`zod@^3.25.75`；peer 要求 `vue >= 3.3.0`、Node `>= 20`。

### 3.3 Provider

`CopilotKitProvider`（2.0 中 `CopilotKit` 是它的别名）主要 props：

- 连接：`runtimeUrl`、`publicApiKey`、`publicLicenseKey`、`licenseToken`、`headers`（支持同步/异步构建器）、`credentials`、`useSingleEndpoint`
- Agent：`agents__unsafe_dev_only`、`selfManagedAgents`、`messageFilter`、`defaultThrottleMs`
- 注册：`frontendTools`、`humanInTheLoop`、`renderToolCalls`、`renderActivityMessages`、`renderCustomMessages`
- 生成式 UI：`generativeUI`、`openGenerativeUI`、`a2ui`、`:mcp-apps`
- 治理：`onError`、`enableInspector`、`defaultWebMCPTools`、`debug`
- 兼容：`showDevConsole`（已废弃）

### 3.4 组件（1.92 / 2.0）

| 类别 | 组件 |
| --- | --- |
| 三大聊天表面 | `CopilotChat`、`CopilotSidebar`、`CopilotPopup` |
| 组合视图 | `CopilotChatView`、`CopilotChatMessageView`、`CopilotChatAssistantMessage`、`CopilotChatUserMessage`、`CopilotChatInput` |
| 消息增强 | `CopilotChatReasoningMessage`、`CopilotChatToolCallsView`、`CopilotChatToolCallGroup`、`CopilotChatWorkSummary`、`StreamingMarkdownDefault` |
| 建议 | `CopilotChatSuggestionView`、`CopilotChatSuggestionPill` |
| 附件/语音 | `CopilotChatAttachmentQueue`、`CopilotChatAttachmentRenderer`、`CopilotChatAudioRecorder` |
| 线程 | `CopilotThreadsDrawer` |
| 生成式 UI | `GenerativeUISurface`、`A2UISurfaceActivityRenderer`、`MCPAppsActivityRenderer`、`OpenGenerativeUIRenderer` |
| 开发/治理 | `CopilotKitInspector`、`LicenseWarningBanner` |

2.0 还新增/强化：`CopilotChatToolCallGroup`、`CopilotChatWorkSummary`、`StreamingMarkdownDefault`、Markdown 渲染器插槽。

### 3.5 Composables（官方完整清单）

| Composable | 作用 |
| --- | --- |
| `useAgent` | 绑定 agent，返回响应式 `agent`（含 `messages`、`state`、`setState`、`subscribe`、`isRunning`） |
| `useAgentContext` | 注册应用上下文（替代 `useCopilotReadable`） |
| `useFrontendTool` | 注册浏览器端工具（Standard Schema + handler + 可选 render） |
| `useComponent` | 把 Vue 组件注册为具名工具渲染器 |
| `useRenderTool` / `useDefaultRenderTool` | 工具调用渲染 / 通配回退 |
| `useHumanInTheLoop` | 工具级人工审批/输入 |
| `useInterrupt` | 处理 AG-UI 标准 interrupt，`resolve()` / `cancel()` |
| `useSuggestions` | 读取/控制建议 |
| `useConfigureSuggestions` | 配置起始建议 |
| `useThreads` | 线程列表、切换、重命名、归档、删除 |
| `useAttachments` | 附件上传与状态 |
| `useCapabilities` | 读取 agent 能力 |
| `useCopilotKit` | 取运行时句柄（`runAgent` / `stopAgent`） |
| `useCopilotChatConfiguration` | 线程/agent 配置、`setActiveThreadId`、`startNewThread` |
| `useRenderActivityMessage` / `useRenderCustomMessages` | 活动消息 / 自定义消息渲染 |
| `useKeyboardHeight` | 移动端键盘高度 |
| `useLicenseContext` | License 状态 |
| 兼容层 | `useCopilotAction`、`useCopilotReadable`（仅 1.x 根入口，2.0 移除） |

### 3.6 Vue 特有约定（迁移时必须知道）

1. **返回 ref**：`useAgent` 等返回 `{ agent }`，模板中自动解包，脚本中用 `.value`。
2. **响应式参数**：大量参数接受 `MaybeRefOrGetter`，可传值、`ref` 或 getter。
3. **模板 kebab-case**：`runtimeUrl` 写成 `runtime-url`；布尔/对象用 `:` 绑定。
4. **Slots 替代 render props**：`#tool-call-<name>`、`#tool-call`、`#activity-<type>`、`#message-before`、`#message-after`、`#input`、`#welcome-screen` 等。
5. **依赖数组**：注册类 composable 第二个参数是 Vue `WatchSource[]`，不是 React deps。
6. **生成式 UI 绑定**：`generativeUI` 必须 camelCase 绑定（`:generativeUI`），写成 `:generative-ui` 不会命中。

### 3.7 后续支持判断

- **2.0 明确把 Vue 纳入统一 chat core**，与 React/Angular/RN 共享行为，说明不是临时支持。
- 官方仍在密集修 Vue 专属问题（HITL 放弃请求、工具调用合并、设计刷新、A2UI 对齐等 PR）。
- `PARITY.md` 是“活的”对齐文档，要求新 React 能力同步 Vue。
- **风险点**：2.0 仍是 RC，API 可能继续调整；1.x 稳定但终将进入维护期。

---

## 4. 本仓库现状画像

### 4.1 结构与定位

| 包 | 状态 | 说明 |
| --- | --- | --- |
| `@dingdayu/vue-copilotkit` | 🟢 Active（v0.0.2） | 统一包：Provider、composables、Chat/Sidebar/Popup、Textarea、主题 |
| `@dingdayu/vue-copilotkit-core` | 🔴 Deprecated | 旧 core 拆分包 |
| `@dingdayu/vue-copilotkit-ui` | 🔴 Deprecated | 旧 UI 拆分包 |
| `examples` | 演示 | Vue 3 + Vite，含 chat/data/form/table/textarea 等页面 |

### 4.2 技术底座

- 依赖 **`@copilotkit/runtime-client-gql@1.53.0`**、**`@copilotkit/shared@1.53.0`**、**`@ag-ui/client@^0.0.47`**。
- 消息模型使用 v1 的 `TextMessage` / `ActionExecutionMessage` / `ResultMessage` / `AgentStateMessage`。
- `use-chat.ts` **手写** `agent/run` HTTP 请求，并用 `convertToLegacyEvents` + `transformHttpEventStream` 把 AG-UI 事件转成 v1 消息。
- 示例 runtime 却使用 `@copilotkit/runtime@1.53.0` 的 `/v2` + `BuiltInAgent`（AG-UI 单路由），客户端与服务端处于“跨代拼接”状态。
- 构建：Vite 5 + `vite-plugin-dts`；无测试、无 lint、无 CI 类型检查；peer 写 `vue ^3.0.0`（实际代码用到 3.3+ 特性）。

### 4.3 已实现能力

| 能力 | 状态 | 备注 |
| --- | --- | --- |
| Provider（runtimeUrl / publicApiKey / headers / properties / credentials） | ✅ | 静态 headers，无异步构建器 |
| Chat / Sidebar / Popup | ✅ | 基于 v1 UI 结构 |
| 消息视图三件套（View / Assistant / User） | ✅ | `CopilotChatMessageView` 等 |
| Markdown | 🟡 | `markstream-vue@0.0.8-beta.2` |
| 建议（配置 + UI） | ✅ | 自定义 `useConfigureSuggestions` + `useCopilotChatSuggestions` |
| 工具调用（`useCopilotAction` / `useRenderTool` / `useDefaultRenderTool`） | 🟡 | `Parameter[]` 旧模型；渲染函数返回 VNode |
| HITL | 🟡 | 仅 legacy MetaEvent → accept/reject，无标准 interrupt |
| Agent 上下文 | ✅ | `useAgentContext`、`useCopilotReadable`、文档上下文 |
| Agent 绑定 | 🟡 | 只是 `agentName/nodeName/threadId` 会话标记，无真实 agent 实例/状态 |
| 主题 / 暗色模式 | ✅ | 自带 theme presets，官方没有 |
| `CopilotTextarea` | ✅ | 基于 Tiptap；官方 2.0 已放弃 |
| 语音 | ❌ | `usePushToTalk` 明确 `console.warn` 未实现 |
| 附件上传 | ❌ | 无 |
| 线程管理 / 历史回放 | ❌ | 仅内存 `threadIdRef` |
| 共享状态（`agent.state` / `setState`） | ❌ | 仅把 `AgentStateMessage` 塞进消息列表 |
| 推理消息 | ❌ | 无 |
| 生成式 UI / A2UI / MCP Apps | ❌ | 无 |
| Inspector / License / WebMCP | ❌ | 仅自制 dev console / usage banner |
| 测试 | ❌ | 0 个测试文件 |

### 4.4 相对官方的“额外资产”

- 中文/英文双语文档与演示；
- 自带主题系统（`theme`、`themeOverrides`、`darkMode`）；
- `CopilotTextarea`（官方 2.0 明确无继任者）；
- 更轻的依赖（不含 `@copilotkit/core`、A2UI、Inspector 等）。

---

## 5. 差异矩阵（官方 vs 本仓库）

图例：✅ 完整 / 🟡 部分 / ❌ 缺失 / ➕ 本仓库独有

| # | 能力 | 官方 `@copilotkit/vue` 1.92 / 2.0 | 本仓库 | 差距影响 |
| --- | --- | --- | --- | --- |
| 1 | 协议 | AG-UI 1.0（`@ag-ui/client 1.0.5`） | AG-UI 0.0.47 + 手写转换 | 事件语义、工具流、interrupt 易漂移 |
| 2 | 核心抽象 | `@copilotkit/core` 统一 core | 自建 Provider/Context | 无共享生命周期、无多框架一致性 |
| 3 | 消息模型 | `@ag-ui/core` Message | `runtime-client-gql` v1 Message | v2 运行时字段（reasoning/activity）丢失 |
| 4 | 多 Agent | `agentId` / `runtimeAgentId` / thread 绑定 | 仅 `agentName` 标记，默认 `default` | 多 Agent、子 Agent 场景不可用 |
| 5 | 共享状态 | `agent.state` / `setState` / 订阅 | ❌ | 无法做“Agent 驱动 UI” |
| 6 | 线程 | `useThreads`、抽屉、回放、切换、重命名/归档 | ❌ | 无历史会话 |
| 7 | Interrupt | `useInterrupt`（标准 + legacy，resolve/cancel） | 🟡 legacy MetaEvent + accept/reject | 复杂 HITL、审批流不可用 |
| 8 | 前端工具 | `useFrontendTool` + Standard Schema + deps | 🟡 `useCopilotAction` + `Parameter[]` | 与 2.0 生态不兼容 |
| 9 | 工具渲染 | `useRenderTool` / `useComponent` / slots | 🟡 渲染函数 / 字符串 | 无组件级渲染、无通配插槽体系 |
| 10 | HITL | `useHumanInTheLoop`（工具级） | 🟡 事件级 | 不能暂停某个工具调用 |
| 11 | 建议 | `useSuggestions` + `useConfigureSuggestions` | 🟡 自定义实现 | 与官方配置结构不一致 |
| 12 | 附件 | 上传、队列、渲染、失败处理 | ❌ | 文档/图片问答不可用 |
| 13 | 语音 | 录制 + 转写 | ❌（仅占位） | 语音交互不可用 |
| 14 | 推理消息 | `CopilotChatReasoningMessage` | ❌ | 推理模型输出无法展示 |
| 15 | 工具调用分组 | `ToolCallsView` / `ToolCallGroup` / `WorkSummary` | ❌ | 多工具长链路体验差 |
| 16 | Markdown | `streamdown-vue`；2.0 自带渲染器 | 🟡 `markstream-vue` beta | 流式 Markdown 稳定性/功能差异 |
| 17 | 生成式 UI | Native GenUI + A2UI + Chart/Map + MCP Apps | ❌ | 无法做富交互生成式 UI |
| 18 | 开发工具 | Inspector、`onError`、License | 🟡 自制 dev console/usage banner | 调试与商业化能力弱 |
| 19 | 运行时配置 | 异步 headers、`messageFilter`、`useSingleEndpoint` | 🟡 静态 headers | 鉴权刷新、上下文裁剪不可用 |
| 20 | WebMCP | `defaultWebMCPTools` | ❌ | 无法暴露工具给浏览器 Agent |
| 21 | 主题 | CSS tokens `[data-copilotkit]` | ✅➕ 主题预设/暗色 | 本仓库更强，但生态不兼容 |
| 22 | Textarea | 2.0 无继任者 | ✅➕ `CopilotTextarea` | 本仓库独有，可作为差异化 |
| 23 | Vue 版本 | `>= 3.3` | peer `^3.0`，实际要求更高 | 安装期约束不准 |
| 24 | 测试/CI | Vitest + 类型测试 + attw/publint | ❌ | 回归风险高 |
| 25 | 构建 | Vite 7 + `vue-tsc` | Vite 5 + `vite-plugin-dts` | 类型产物与现代化程度落后 |

---

## 6. API 迁移映射（若选择合流官方）

| 本仓库 | 官方 | 迁移动作 |
| --- | --- | --- |
| `<CopilotKit>` | `<CopilotKitProvider>`（1.92 仍导出 `CopilotKit` 别名） | 改标签名，props 基本保留 |
| `useCopilotAction({ name, parameters: Parameter[], handler, render })` | `useFrontendTool({ name, description, parameters: z.object(...), handler, render }, deps)` | `Parameter[]` → Zod/Standard Schema；`render` 改为组件或插槽 |
| `useCopilotReadable({ description, value })` | `useAgentContext({ description, value })` | `value` 传 ref/getter 保持响应式 |
| `useAgent({ agentId, nodeName, threadId })` | `useAgent({ agentId, updates, threadId, runtimeAgentId })` | 返回真实 agent 实例，可读写 state |
| `useCopilotChat()` | `useAgent()` + `useCopilotKit().runAgent()` / Headless UI | 自行管理消息与运行 |
| `useHumanInTheLoop({ onAccept, onReject })` | `useHumanInTheLoop(tool)` 或 `useInterrupt()` | 从“事件审批”改为“工具级/标准 interrupt” |
| `useRenderTool({ name, render })` | `useRenderTool({ name, parameters, render })` | render 传 Vue 组件；或用 `#tool-call-<name>` 插槽 |
| `useDefaultRenderTool(fn)` | `useDefaultRenderTool({ render })` | 用通配插槽 `#tool-call` 更符合 Vue 习惯 |
| `useConfigureSuggestions({...})` | `useConfigureSuggestions({ suggestions, instructions })` | 对齐配置字段 |
| `useCopilotChatSuggestions` | `useSuggestions` + `useConfigureSuggestions` | UI 建议改用官方组件 |
| `CopilotChatSuggestions` | `CopilotChatSuggestionView` / `Pill` | 组件替换 |
| `CopilotTextarea` | 无 | 保留自研，或改为普通 textarea + hooks |
| `theme` / `themeOverrides` / `darkMode` | CSS tokens / `[data-copilotkit]` | 主题层需要重写为 CSS 变量覆盖 |
| 自制 dev console / usage banner | `CopilotKitInspector` / `onError` / License | 删除自制实现 |

运行时侧：

| 本仓库示例 | 官方 1.92 / 2.0 |
| --- | --- |
| `CopilotRuntime` + `copilotRuntimeNodeHttpEndpoint`（1.53） | `CopilotRuntime` + `createCopilotKitRuntimeHandler` / `createCopilotNodeListener`（runtime/v2） |
| `BuiltInAgent`（1.53 的 runtime/v2） | `BuiltInAgent`（TanStack AI） |
| 手写 CORS `*` | `cors: { origin: ... }`；1.92 起 credentialed CORS 必须显式 origin |
| 客户端手写 `agent/run` | `@copilotkit/core` 统一处理 |

---

## 7. 缺口清单与优先级（若选择继续自研）

### P0 — 不做就无法与官方生态互通（建议 2–3 周）

1. **升级协议层**：`@ag-ui/client` / `@ag-ui/core` → `1.x`；移除 `runtime-client-gql` 消息依赖，改用 AG-UI Message。
2. **引入 `@copilotkit/core`**：把 Provider、agent 注册、运行生命周期、订阅、工具执行迁到 core；本仓库只保留 Vue 绑定。
3. **重写 `use-chat`**：支持 `RUN_STARTED` / `RUN_FINISHED`（含 `outcome: interrupt`）/ `RUN_ERROR`、`TOOL_CALL_*`、`STATE_SNAPSHOT` / `STATE_DELTA`、`REASONING_*`、`ACTIVITY_*`。
4. **线程生命周期**：显式 `threadId`、`connect` 回放、`setActiveThreadId`、`startNewThread`、`stop`。
5. **标准工具模型**：`useFrontendTool` + Standard Schema（Zod 4.2+/Valibot/ArkType），保留旧 `Parameter[]` 兼容层。
6. **标准 Interrupt**：`useInterrupt` 的 `resolve` / `cancel` / `hasInterrupt` / `slotProps`。
7. **运行时升级**：示例改用 `@copilotkit/runtime/v2` 的 handler，修正 CORS。

### P1 — 体验与官方对齐（建议 3–4 周）

8. `useThreads` + `CopilotThreadsDrawer`（或自建线程侧栏）。
9. 附件：`useAttachments`、上传队列、拖拽、失败提示、附件渲染。
10. 语音：录音、转写、`useKeyboardHeight`。
11. 推理消息与工具调用分组（`ReasoningMessage`、`ToolCallsView`、`ToolCallGroup`、`WorkSummary`）。
12. 建议体系对齐：`useSuggestions` / `useConfigureSuggestions` 官方结构。
13. 插槽体系：`#tool-call-*`、`#activity-*`、`#message-before/after`、`#input`、`#welcome-screen`。
14. Markdown：切到 `streamdown-vue` 或提供可替换渲染器。
15. Inspector、`onError`、License 横幅。
16. 异步 headers、`messageFilter`、`useSingleEndpoint`、`defaultThrottleMs`。

### P2 — 高级与差异化（按需）

17. Native Generative UI（`@copilotkit/vue/v2/generative-ui` 对应实现）。
18. A2UI（`@a2ui/web_core`）与 A2UI 渲染器。
19. MCP Apps（`@copilotkit/mcp-apps-renderer`）。
20. Chart / Map 可选插件。
21. WebMCP（`defaultWebMCPTools`）。
22. CopilotKit Intelligence / License / 学习能力。
23. SSR / Nuxt 适配（当前根入口直接 `import './style.css'`，SSR 需处理）。
24. 可访问性（a11y）与移动端键盘。
25. i18n / 中文文案（本仓库已有优势，可继续保留）。

### P3 — 工程质量

26. 单元测试 + 组件测试（Vitest + `@vue/test-utils` / `@testing-library/vue`）。
27. 类型测试（`vue-tsc` + `*.test-d.ts`）。
28. CI：typecheck / build / test / publint / attw。
29. 依赖升级：Vite 7、`vue-tsc`、`@vitejs/plugin-vue` 6。
30. 包元数据：`sideEffects`、`engines`、`peerDependencies` 修正为 `vue >= 3.3`。
31. 版本策略：与官方 minor 对齐或明确“兼容官方 x.y”。

---

## 8. 路线建议

### 路线 A（推荐）：官方内核 + 本仓库薄封装

**目标**：不再维护一套 CopilotKit 运行时/协议实现，把精力放在差异化价值上。

建议目标架构：

```
@dingdayu/vue-copilotkit
├── re-export @copilotkit/vue（Provider / Chat / hooks / types）
├── 中文 i18n 与文案
├── 主题预设（映射到官方 CSS tokens）
├── CopilotTextarea（官方无继任者，保留为可选子包）
├── 迁移辅助（codemod / 升级指南 / 示例）
└── examples（中文场景演示）
```

实施步骤：

1. **PoC 分支**：安装 `@copilotkit/vue@1.92.0`（稳定）与 `@copilotkit/runtime@1.92.0`，用官方 Quickstart 跑通 `examples` 的一个页面。
2. **API 对照迁移**：按第 6 节映射表逐页替换；先做 Chat 页面，再做 tools/HITL。
3. **运行时替换**：示例 server 改为 `runtime/v2` + `createCopilotKitRuntimeHandler`，删除手写 CORS。
4. **保留差异**：主题层改为 CSS 变量覆盖；`CopilotTextarea` 单独维护；中文文案保留。
5. **双版本策略**：
   - 稳定用户：锁 `1.92.x`；
   - 尝鲜用户：提供 `2.0.0-rc` 分支/标签，明确破坏性变更（Standard Schema、移除旧 hooks、删除样式导入）。
6. **发布**：主包改为 `peerDependencies: { "@copilotkit/vue": "^1.92.0", "vue": ">=3.3" }`，版本号跳到 `1.0.0` 表示定位变化。

**优点**：一次性获得全部官方能力、持续跟随上游、维护成本最低。
**缺点**：失去对核心实现的完全控制；品牌差异化变薄。

### 路线 B：继续独立实现，但对齐官方契约

**适用**：必须保留 `CopilotTextarea`、深度主题定制，或不能依赖官方包（许可/网络/定制协议）。

必须满足：

1. 先完成 P0（协议 + core + 线程 + interrupt + Standard Schema），否则会持续出现“官方 runtime 能跑、本仓库跑不通”。
2. 把本仓库视为“官方 API 的 Vue 实现”，对外 API 命名/形状尽量与官方一致，降低用户迁移成本。
3. 建立与官方 `PARITY.md` 类似的对照表，按版本跟踪。
4. 接受长期追赶成本：官方每周多次发版，AG-UI 仍在演进。

### 路线 C（不推荐）：维持现状

现状是“1.53 时代 + 手写协议”，既没有官方 Vue 的完整能力，也无法享受 2.0 生态；随着官方 runtime 升级，兼容风险会持续上升。

---

## 9. 风险与注意事项

| 风险 | 说明 | 应对 |
| --- | --- | --- |
| 2.0 RC 不稳定 | API 仍可能调整 | 生产锁 1.92；RC 仅用于试验分支 |
| 1.x 终将维护期 | 官方主推 2.0 | 现在就按 2.0 的 Standard Schema/slots 设计新代码 |
| 协议漂移 | AG-UI 0.0.47 → 1.0.5 差异大 | 不要继续手写事件转换 |
| 样式模型变化 | 2.0 删除 `styles.css` | 主题层改为 CSS tokens/组件样式 |
| Markdown 能力回退 | 2.0 无代码高亮/数学/图表 | 需要时自接渲染器 |
| `CopilotTextarea` 无继任者 | 2.0 明确放弃 | 作为本仓库差异化保留，但要自担维护 |
| 包名混淆 | `@dingdayu/*` vs `@copilotkit/*` | README 明确“基于官方/兼容版本” |
| CORS 安全修复 | 1.92 起 credentialed CORS 必须显式 origin | 示例与文档同步更新 |
| SSR/Nuxt | 根入口直接导入 CSS | 提供无样式入口或延迟导入 |
| 无测试 | 当前 0 测试 | 迁移前先补关键路径测试 |

---

## 10. 建议的下一步（可执行清单）

**第 1 周**

- [ ] 建 `feat/official-vue-poc` 分支，安装 `@copilotkit/vue@1.92.0` + `@copilotkit/runtime@1.92.0`。
- [ ] 用官方 Quickstart 替换 `examples` 的 Provider 与 Chat 页面，跑通流式对话。
- [ ] 记录官方包在本地 runtime（`/v2` + `BuiltInAgent`）下的实际表现。

**第 2 周**

- [ ] 迁移 2 个代表性页面：`todolist`（frontend tool + state）与 `chat-with-your-data`（context/attachments）。
- [ ] 对照第 6 节完成 API 映射表，标注无法 1:1 的项（Textarea/theme）。
- [ ] 评估 1.92 与 2.0-rc 的取舍，确定主版本。

**第 3–4 周**

- [ ] 若走路线 A：重构包为薄封装，发布 `1.0.0`，保留 `CopilotTextarea` 子包。
- [ ] 若走路线 B：完成 P0（core + AG-UI 1.x + thread + interrupt + Standard Schema），补测试。
- [ ] 更新 `README.md` / `README.zh.md` / `AGENTS.md`，明确与官方的关系和兼容版本。

**决策点**

1. 是否接受“官方内核 + 薄封装”？（推荐是）
2. `CopilotTextarea` 是否值得长期维护？
3. 主版本选 1.92 稳定线，还是 2.0 RC 抢跑？
4. 是否需要支持 Nuxt/SSR？

---

## 11. 附录：关键证据

### 11.1 版本与依赖

```text
@copilotkit/vue
  latest: 1.92.0 (2026-12-09T01:39:45Z)
  next:   2.0.0-rc.69 (2026-12-08T17:16:57Z)
  first:  1.57.1 (2026-05-13)
  total:  195 versions

1.92.0 dependencies:
  @copilotkit/core 1.92.0
  @ag-ui/client 1.0.5
  @ag-ui/core 1.0.5
  @a2ui/web_core 0.15.0
  streamdown-vue ^1.0.29
  lucide-vue-next ^0.525.0
  zod ^3.25.75
  @copilotkit/web-inspector 1.92.0
  @copilotkit/mcp-apps-renderer 1.92.0
  peers: vue >=3.3.0, chart.js ^4.4 (optional), maplibre-gl ^5 (optional)
```

### 11.2 官方 Vue 导出（1.92，节选）

```ts
// hooks
useAgent, UseAgentUpdate
useAgentContext
useFrontendTool
useComponent
useRenderTool
useDefaultRenderTool
useHumanInTheLoop
useSuggestions
useConfigureSuggestions
useInterrupt
useThreads
useAttachments
useKeyboardHeight
useCapabilities
useRenderCustomMessages
useRenderActivityMessage

// providers
CopilotKitProvider
CopilotChatConfigurationProvider
useCopilotKit
useCopilotChatConfiguration
useLicenseContext
```

### 11.3 本仓库依赖现状

```text
@ag-ui/client ^0.0.47
@ag-ui/core ^0.0.47
@copilotkit/runtime-client-gql 1.53.0
@copilotkit/shared 1.53.0
markstream-vue 0.0.8-beta.2
vite ^5.3.4
peer vue ^3.0.0
```

### 11.4 官方 `PARITY.md` 结论（2026-12）

> “Current snapshot: most mapped React->Vue counterpart rows are `matched` or `intentional-divergence`. The exceptions are tracked explicitly in the matrix. They are in the MCP Apps area and in the generative UI area.”

即：Vue 与 React 的主体能力已对齐，剩余缺口集中在 MCP Apps 与 Generative UI 的少数边界。

### 11.5 参考链接

- 官方 Vue 文档：<https://docs.copilotkit.ai/vue>
- 官方 Vue API 参考：<https://docs.copilotkit.ai/reference/vue>
- 2.0 新特性：<https://docs.copilotkit.ai/v2/whats-new-2.0>
- v1 → v2 迁移：<https://docs.copilotkit.ai/migrate/v2>
- Vue 包源码：<https://github.com/CopilotKit/CopilotKit/tree/main/packages/vue>
- Vue 对齐文档：<https://github.com/CopilotKit/CopilotKit/blob/main/packages/vue/PARITY.md>
- 更新日志：<https://github.com/CopilotKit/CopilotKit/blob/main/CHANGELOG.md>
- npm：<https://www.npmjs.com/package/@copilotkit/vue>

---

## 12. 最终判断

- **“CopilotKit 有没有 Vue 方案？”——有，而且已经是官方一等支持。**
- **“本仓库还缺什么？”——缺的不是某个小组件，而是整整一代协议与核心抽象**：AG-UI 1.x、`@copilotkit/core`、线程、共享状态、标准 interrupt、附件/语音、推理消息、生成式 UI、MCP Apps、Inspector。
- **“应该怎么迁移？”——优先合流官方**：把本仓库从“SDK 实现者”转为“官方 Vue 的中文增强层/迁移层”。只有在必须保留 `CopilotTextarea` 或深度主题定制时，才走“独立实现但对齐官方契约”的路线。
- **时间窗口**：官方 1.92 与 2.0 RC 同日发布，说明现在正是评估 2.0 的窗口；越晚迁移，1.53 与官方 1.92/2.0 的差距越大。
