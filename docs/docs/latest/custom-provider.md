# 自定义 Provider

> 本页面是 [Pi 官方文档](https://pi.dev/docs/latest/custom-provider) 的中文翻译。仅供学习参考。

Provider 扩展把 Pi 连接到需要自定义认证、模型发现、请求处理或流式处理的模型服务。如果该服务已经使用受支持的 API，请在 `models.json` 中配置它。

Provider 扩展在 Pi 内部运行，可以检查凭证、Prompt、工具定义、模型响应和用量。请把它们视为受信任的代码，避免记录 secret 或 Provider 载荷。

## 选择最小的集成方式

| 需求                              | 使用                                                       |
| --------------------------------- | ---------------------------------------------------------- |
| 在受支持的 API 之后添加模型       | [`models.json`](models.md#configure-a-compatible-endpoint) |
| 改变已有 Provider 的端点或 header | `models.json` 或一个小型 Provider 扩展                     |
| 动态发现模型                      | 带 `refreshModels` 的 Provider                             |
| 添加 `/login` 流程                | 带原生或旧式 OAuth 配置的 Provider                         |
| 实现不受支持的线上协议            | 带 `stream` 或 `streamSimple` 的 Provider                  |

Provider 扩展是一种[扩展](extensions.md)，所以它遵循相同的加载、信任、重载和错误行为。

## 注册 Provider

在扩展工厂函数中调用 `pi.registerProvider()`。Pi 会等待异步工厂函数完成后再继续启动，所以在这里注册的 Provider 可用于启动时的模型选择和 `pi --list-models`。

有两种注册形式：

- 注册来自 `@earendil-works/pi-ai` 的完整 `Provider`，以获得原生认证、过滤、发现、刷新和流式处理行为。
- 用 `ProviderConfig` 注册一个 Provider 名称，使用已有扩展所用的旧式配置形式。

对于静态端点和模型元数据之外还要自己做更多事的新集成，请优先使用完整 Provider。Pi 会在已注册的原生 Provider 之上组合 `models.json` 覆盖。

只为已有 Provider 注册 `baseUrl` 或 `headers` 会保留它的内置模型。在旧式形式中提供 `models` 会替换该 Provider 在 chat、图片和分类器操作上的模型。省略 `type` 表示 `"chat"`；图片和分类器模型需要显式判别。它们的实现来自 `images` 和 `classifiers` 字段，按 `api` 索引；使用内置图片或分类器 API（如 `typesafe-system-one`）的模型不需要提供实现。使用另一类型内置 API 的模型会被拒绝。

<a id="redirect-an-existing-provider"></a>

### 重定向已有 Provider

只注册应当改变的字段。这会保留该 Provider 的内置目录、认证、API 实现和兼容性设置：

```typescript
import type { ExtensionAPI } from '@earendil-works/pi-coding-agent';

export default function (pi: ExtensionAPI) {
  pi.registerProvider('anthropic', {
    baseUrl: 'https://gateway.example.com/anthropic',
    headers: {
      'X-Gateway-Key': '$GATEWAY_API_KEY',
    },
  });
}
```

代理或网关若保留上游协议，使用这种形式。不要把内置模型列表复制进扩展，否则一个很小的端点覆盖会变成可能漂移的目录替换。

<a id="register-a-compatible-endpoint"></a>

### 注册兼容端点

当服务实现了受支持的协议，但有自己的模型目录时，注册该端点，并且只注册服务实际暴露的模型：

```typescript
import type { ExtensionAPI } from '@earendil-works/pi-coding-agent';

export default function (pi: ExtensionAPI) {
  pi.registerProvider('acme', {
    name: 'Acme AI',
    baseUrl: 'https://api.acme.example/v1',
    apiKey: '$ACME_API_KEY',
    api: 'openai-completions',
    models: [
      {
        type: 'chat',
        id: 'acme-chat',
        name: 'Acme Chat',
        reasoning: false,
        input: ['text'],
        cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
        contextWindow: 128000,
        maxTokens: 8192,
      },
    ],
  });
}
```

不需要可执行的扩展行为时，这种情况优先用 `models.json`。注册依赖运行时发现、自定义认证，或与其他扩展功能共享的代码时，再用扩展。

<a id="register-mixed-operation-models"></a>

### 注册混合操作模型

混合操作的 Provider 可以同时注册非 chat 模型及其实现：

```typescript
pi.registerProvider('media-tools', {
  apiKey: '$MEDIA_TOOLS_API_KEY',
  models: [
    {
      type: 'image',
      id: 'image-v1',
      name: 'Image V1',
      api: 'media-images',
      baseUrl: 'https://media.example.com/v1',
      input: ['text'],
      output: ['image'],
      cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
    },
    {
      type: 'classifier',
      id: 'classifier-v1',
      name: 'Classifier V1',
      api: 'media-classifier',
      baseUrl: 'https://media.example.com/v1',
      input: ['text'],
      cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
      contextWindow: 64000,
    },
  ],
  images: {
    'media-images': { generateImages: async (model, context, options) => result },
  },
  classifiers: {
    'media-classifier': { classify: async (model, context, options) => result },
  },
});
```

模型级 `baseUrl` 优先于 Provider 端点。如果没有提供 `models` 列表，每种操作的内置模型都保持注册。不同操作中相同的模型 ID 仍然彼此独立，包括它们各自的模型级 header。

初始扩展加载之后发起的调用会立即生效。用 `pi.unregisterProvider()` 移除动态 Provider，并恢复它替换掉的内置行为。

完整的注册示例（把流式处理委派给内置 API 实现）见已检入的 [GitLab Duo Provider](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/examples/extensions/custom-provider-gitlab-duo/)。

## 提供认证

静态 Provider 可以通过字面量、环境变量插值或命令解析 API Key。这些值使用与 `models.json` 相同的语法：

- `$NAME` 和 `${NAME}` 读取环境变量。
- 以 `!command` 开头使用命令输出。
- `$$` 输出一个字面量 `$`。
- `$!` 输出一个字面且开头的 `!`。

当集成需要已存凭证、自定义解析、Provider 作用域环境或多登录方式时，使用原生 Provider 认证。

OAuth Provider 提供显示名、登录流程、Token 刷新和访问 Token 解析。注册之后它会出现在 `/login` 中，Pi 把返回的凭证存入 `~/.pi/agent/auth.json`。

OAuth 回调与 UI 无关。它们可以打开授权 URL、显示设备码、报告进度、请求输入，或让用户选择登录方式。网络请求期间请响应取消和传入的 abort signal。

按 Enter（`tui.select.confirm`）会打开设备登录 URL 并复制验证码，也可以手动登录。Provider 可以在 `onDeviceCode` 或原生 `AuthEvent` 通知里用 `openBrowserOnConfirm: false` 或 `copyCodeOnConfirm: false` 关掉其中任一动作。

绝不要把访问 Token、刷新 Token、Authorization header 或完整的 Provider 响应写入普通日志。

<a id="supply-and-refresh-models"></a>

## 提供并刷新模型

每个模型都需要 ID、显示名、输入能力和成本元数据。Chat 和分类器模型还需要上下文窗口；chat 模型需要输出上限和推理支持；图片模型声明其输出模态。除非某个模型需要单独覆盖，否则在 Provider 级别选择 API 实现。

当 Pi 应当让空闲 Prompt 缓存保持温暖时，把 `promptCache.short` 或 `promptCache.long` 设为该 Provider 尽力而为的缓存时长（秒）。不设置它们会为对应保留层级禁用缓存预热。

当目录多次列出同一个模型，或列出用户很少想要的条目时，设置 `rank` 和 `label`。`/model` 和 `/scoped-models` 会在模型 ID 旁显示 `label`，模型搜索也会匹配它。`rank` 数值更大（默认 0）会把模型排到相似的搜索结果之后，但明显更好的匹配仍然胜出。`--list-models` 在每个 Provider 内按 rank 排序，模糊 `--model` 模式匹配到多个模型时优先选 rank 最低的。例如 Pi 的 llama.cpp Provider 给条目打上 `preset` 和 `hf cache` 标签，并把预设模型文件的缓存副本排在预设之后。

`rank` 是跨所有 Provider 的同一套刻度，不是你自己 Provider 内的顺序：搜索和 `--model` 会在不同 Provider 的模型之间比较它。rank 为 1 的模型会排到所有未设置 `rank` 的 Provider 的相似匹配之后，不带 Provider 前缀的模糊 `--model` 模式只有在没有更低 rank 的模型匹配时才会选它。只给对所有人都属于次选的条目设置 rank，例如重复项和辅助模型。
兼容性标志描述原本受支持的 API 中已验证的差异。不要仅因为某个端点宣称兼容就开启它们。

请针对实际服务器确认请求字段和响应行为。

当可用目录来自实时服务时，使用 `refreshModels`。把 `context.signal` 传给阻塞式 I/O，以便调用方取消刷新。

两种注册形式有不同的刷新契约：

- 完整的 `Provider` 不返回任何内容。它调用 `context.publish({ update })` 安装 Provider 自有的模型状态，之后它同步的 `getModels()` 暴露最新列表。
- 旧式 `ProviderConfig.refreshModels` 返回混合操作的模型定义。Pi 用返回的列表替换该注册的实时模型，并应用所请求的持久化。

只有当持久化的目录数据应当跨运行保留时才发布它。像 llama.cpp 这样的实时服务可以更新内存中的列表而不持久化；远程目录可以保留快照以便离线启动。

## 复用受支持的流式 API

当 Provider 协议与之匹配时，使用 Pi AI 的某个 API 实现。

受支持的实现覆盖 Anthropic Messages、OpenAI Chat Completions 和 Responses、Google Generative AI 和 Vertex、Azure OpenAI Responses、Mistral Conversations 以及 Bedrock Converse。

Provider 仍然可以自定义认证、base URL、header、模型过滤和发现，同时把请求转换和流式处理委派给已有的 API 实现。

这比复制一份流式实现更安全，因为它保留 Pi 的消息转换、工具处理、用量核算、取消和兼容性行为。

## 实现自定义流式处理

只有当没有现成的 API 实现能表示该服务时，才实现 `streamSimple`。请先研究 [`packages/ai/src/api`](https://github.com/earendil-works/pi/tree/main/packages/ai/src/api) 下的实现。

流收到的是规范化的 `TranscriptContext`。系统提示和工具声明位于转录的系统消息中，所以请用 `getCurrentSystemPrompt(context.messages)` 和 `getCurrentTools(context.messages)` 读取它们，而不要期望 `context.systemPrompt` 或 `context.tools`。支持对话中途系统消息的模型可以就地收到它们；否则调用 `collapseSystemMessages(context)` 把后续系统消息折叠进开头那条。

自定义流必须：

1. 创建一条 assistant 消息，包含 provider、model、timestamp、待定的 stop reason、content 和全零的 usage。
2. 请求设置成功后，在内容事件之前发出一次 `start` 事件。
3. 更新该消息，同时发出配对的 text、thinking 和 tool-call 事件。
4. 定稿 usage、cost、content 和 stop reason。
5. 恰好发出一次终止性的 `done` 或 `error` 事件，并关闭流。
6. 把取消转换为 aborted 结果。

请求设置可能在 `start` 之前失败；这种情况下流可以直接以 `error` 终止。请求认证缺失也可能在返回流之前同步抛出。

内容索引指向 assistant 消息中的块。请先更新每个块，再发出其 `partial` 字段暴露该状态的事件。到 `toolcall_end` 时，tool-call 参数必须包含有效的已解析输入。

流还必须响应通过 `SimpleStreamOptions` 提供的请求插桩：

- 在发送 Provider 请求之前调用 `options.onPayload`，并使用它返回的任何替换载荷。
- 在收到响应之后、消费其正文之前调用 `options.onResponse`。
- 对每个已解析的 Provider 事件，在规范化之前 await `options.onProviderStreamEvent?.(providerEvent, model)`。
- 透传 abort signal 和 Provider 作用域环境。

这些钩子支撑扩展的请求检查、响应 header 事件和 Provider 流观察。省略它们会让该 Provider 的行为与 Pi 的内置 Provider 不同。

## 报告失败和用量

设置具体的终止 stop reason。Error 和 aborted 消息需要 `errorMessage`；成功的消息需要准确的 input、output、cache、total-token 和 cost 值。

Pi 可以在识别出上下文溢出错误后压缩并重试。如果该服务使用未知的消息，请在带防护的 `message_end` 处理器中只把该 Provider 的溢出响应规范化为 `context_length_exceeded`。

不要把速率限制或临时的 Provider 故障改写为上下文溢出。这些故障使用 Pi 的常规重试行为。

## 测试集成

至少测试：

- 普通和空文本响应
- tool call 和工具结果
- 受支持时的图片输入和图片工具结果
- 用量和成本核算
- 中止行为
- 上下文溢出
- 格式错误或不完整的流
- Unicode 边界
- 跨 Provider 的会话移交
- 认证刷新和取消

[`packages/ai/test`](https://github.com/earendil-works/pi/tree/main/packages/ai/test) 下的 Provider 测试定义了内置 Provider 应表现的行为。请改造相关测试套件，而不要只依赖手动 Prompt。

开发期间直接运行扩展，然后把它移到会被发现的扩展位置，或通过 [Pi 包](packages.md)分发。在活动会话中修改已发现的 Provider 扩展后，请运行 `/reload`。

---

> **法律声明**：本页面是 pi.dev 官方文档的中文翻译版本，仅供学习参考。本网站与 [pi.dev](https://pi.dev/) 及 Earendil Inc. 无任何法律关系。
