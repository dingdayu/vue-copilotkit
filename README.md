[English](./README.md) | [中文](./README.zh.md)

> [!WARNING] > **This repository is archived (2026-12-09) and is no longer maintained.**
>
> CopilotKit now ships an official Vue 3 SDK: [`@copilotkit/vue`](https://www.npmjs.com/package/@copilotkit/vue).
> Please use the official solution for new and existing projects.

# Vue CopilotKit (Archived)

This repository was a community Vue 3 implementation inspired by the React UI layer of [CopilotKit](https://github.com/CopilotKit/CopilotKit). It is preserved for historical reference only.

| Package                         | Status   |
| :------------------------------ | :------- |
| `@dingdayu/vue-copilotkit`      | Archived |
| `@dingdayu/vue-copilotkit-core` | Archived |
| `@dingdayu/vue-copilotkit-ui`   | Archived |

## Use the official Vue SDK

CopilotKit officially supports Vue 3. The official package includes the provider, prebuilt chat surfaces, composables for tools, context, suggestions, threads, interrupts and custom rendering, plus Generative UI, A2UI and MCP Apps support.

- Vue docs: <https://docs.copilotkit.ai/vue>
- Vue API reference: <https://docs.copilotkit.ai/reference/vue>
- Source: <https://github.com/CopilotKit/CopilotKit/tree/main/packages/vue>
- npm: <https://www.npmjs.com/package/@copilotkit/vue>
- v1 → v2 migration guide: <https://docs.copilotkit.ai/migrate/v2>

Requirements: Vue 3.3+ and Node.js 20+.

### Install

```bash
npm install @copilotkit/vue @copilotkit/runtime
```

### Runtime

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

### Client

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

Use the `/v2` entry for new code. The root entry still provides compatibility wrappers for the 1.x API. CopilotKit 2.0 is available as a release candidate under the `next` tag.

### Migrating from this repository

| This repository                                      | Official `@copilotkit/vue`                                                  |
| :--------------------------------------------------- | :-------------------------------------------------------------------------- |
| `<CopilotKit>`                                       | `<CopilotKitProvider>`                                                      |
| `useCopilotAction`                                   | `useFrontendTool`                                                           |
| `useCopilotReadable`                                 | `useAgentContext`                                                           |
| `useCopilotChat`                                     | `useAgent` + `useCopilotKit`                                                |
| `useCopilotTheme`, `theme`, `themeOverrides`         | CSS tokens / `[data-copilotkit]`                                            |
| `CopilotTextarea`                                    | No direct successor; build it with your own textarea and the official hooks |
| `CopilotChatMessageView` and related view components | Same-named official components and slots                                    |

See the [official migration guide](https://docs.copilotkit.ai/migrate/v2) for the full mapping and the 2.0 breaking changes.

## Why this project was archived

- CopilotKit now maintains `@copilotkit/vue` as a first-class frontend SDK, alongside React, Angular and React Native.
- The official Vue package is built on `@copilotkit/core` and AG-UI 1.x, and tracks React feature parity in its [PARITY.md](https://github.com/CopilotKit/CopilotKit/blob/main/packages/vue/PARITY.md).
- CopilotKit 2.0 unifies chat behavior across frameworks and removes the older GraphQL-era APIs this repository was built on.
- This repository targeted CopilotKit `1.53.0` with a hand-written AG-UI event bridge. Keeping it aligned with the upstream runtime is no longer practical.

A detailed comparison is available in [`docs/research/copilotkit-vue-status-2026-12.md`](./docs/research/copilotkit-vue-status-2026-12.md).

## Repository history

This project was forked from <https://github.com/fe-51shebao/vue-copilotkit> and later published as the `@dingdayu/vue-copilotkit` packages. The source remains available for reference, but no further releases, fixes or support will be provided.

## License

[MIT](./LICENSE)
