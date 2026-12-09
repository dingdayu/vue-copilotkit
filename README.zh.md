[English](./README.md) | [中文](./README.zh.md)

> [!WARNING] > **本仓库已于 2026-12-09 归档，不再维护。**
>
> CopilotKit 官方现已提供 Vue 3 SDK：[`@copilotkit/vue`](https://www.npmjs.com/package/@copilotkit/vue)。
> 新项目和已有项目都请迁移到官方方案。

# Vue CopilotKit（已归档）

本仓库是一个受 [CopilotKit](https://github.com/CopilotKit/CopilotKit) React UI 层启发的社区 Vue 3 实现，现已仅作历史参考保留。

| 包                              | 状态   |
| :------------------------------ | :----- |
| `@dingdayu/vue-copilotkit`      | 已归档 |
| `@dingdayu/vue-copilotkit-core` | 已归档 |
| `@dingdayu/vue-copilotkit-ui`   | 已归档 |

## 请使用官方 Vue SDK

CopilotKit 官方已支持 Vue 3。官方包包含 Provider、预构建聊天界面、工具/上下文/建议/线程/中断/自定义渲染相关 composables，并支持 Generative UI、A2UI 和 MCP Apps。

- Vue 文档：<https://docs.copilotkit.ai/vue>
- Vue API 参考：<https://docs.copilotkit.ai/reference/vue>
- 源码：<https://github.com/CopilotKit/CopilotKit/tree/main/packages/vue>
- npm：<https://www.npmjs.com/package/@copilotkit/vue>
- v1 → v2 迁移指南：<https://docs.copilotkit.ai/migrate/v2>

环境要求：Vue 3.3+、Node.js 20+。

### 安装

```bash
npm install @copilotkit/vue @copilotkit/runtime
```

### 服务端 Runtime

```ts
import { createServer } from 'node:http'
import { BuiltInAgent, CopilotRuntime } from '@copilotkit/runtime/v2'
import { createCopilotNodeListener } from '@copilotkit/runtime/v2/node'

const runtime = new CopilotRuntime({
  agents: {
    default: new BuiltInAgent({
      model: 'openai:gpt-6-luna',
      prompt: 'You are a helpful assistant for a Vue app.',
    }),
  },
})

createServer(
  createCopilotNodeListener({
    runtime,
    basePath: '/api/copilotkit',
    cors: true,
  })
).listen(8200)
```

### 客户端

```vue
<script setup lang="ts">
import { CopilotChat, CopilotKitProvider } from '@copilotkit/vue/v2'
import '@copilotkit/vue/styles.css'
</script>

<template>
  <CopilotKitProvider runtime-url="http://localhost:8200/api/copilotkit">
    <div style="height: 100vh">
      <CopilotChat />
    </div>
  </CopilotKitProvider>
</template>
```

新代码请使用 `/v2` 入口。根入口仍为 1.x API 提供兼容包装。CopilotKit 2.0 目前以 `next` 标签提供 Release Candidate。

### 从本仓库迁移

| 本仓库                                       | 官方 `@copilotkit/vue`                                    |
| :------------------------------------------- | :-------------------------------------------------------- |
| `<CopilotKit>`                               | `<CopilotKitProvider>`                                    |
| `useCopilotAction`                           | `useFrontendTool`                                         |
| `useCopilotReadable`                         | `useAgentContext`                                         |
| `useCopilotChat`                             | `useAgent` + `useCopilotKit`                              |
| `useCopilotTheme`、`theme`、`themeOverrides` | CSS tokens / `[data-copilotkit]`                          |
| `CopilotTextarea`                            | 官方无直接继任者，需用普通 textarea + 官方 hooks 自行实现 |
| `CopilotChatMessageView` 等消息视图组件      | 同名官方组件与插槽                                        |

完整映射与 2.0 破坏性变更见[官方迁移指南](https://docs.copilotkit.ai/migrate/v2)。

## 为什么归档

- CopilotKit 已将 `@copilotkit/vue` 作为与 React、Angular、React Native 并列的一等前端 SDK 维护。
- 官方 Vue 包基于 `@copilotkit/core` 与 AG-UI 1.x，并通过 [PARITY.md](https://github.com/CopilotKit/CopilotKit/blob/main/packages/vue/PARITY.md) 持续跟踪 React 能力对齐。
- CopilotKit 2.0 统一了各框架的聊天行为，并移除了本仓库所依赖的 GraphQL 时代旧 API。
- 本仓库基于 CopilotKit `1.53.0`，并自行维护 AG-UI 事件桥接层，继续跟随上游 runtime 的成本已不划算。

详细对比见 [`docs/research/copilotkit-vue-status-2026-12.md`](./docs/research/copilotkit-vue-status-2026-12.md)。

## 仓库历史

本项目 fork 自 <https://github.com/fe-51shebao/vue-copilotkit>，之后以 `@dingdayu/vue-copilotkit` 系列包发布。源码保留供参考，但不再提供新版本、修复或支持。

## 许可证

[MIT](./LICENSE)
