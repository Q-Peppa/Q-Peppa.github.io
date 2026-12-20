# 选择模型

> 本页面是 [Pi 官方文档](https://pi.dev/docs/latest/models) 的中文翻译。仅供学习参考。

对于内置 Provider，先运行 `/login`，再用 `/model` 选择模型。只有当 Pi 尚未包含你需要的 Provider 或端点时，才使用自定义模型配置。

## 选择连接方式

| 你拥有的                             | 推荐的设置                           |
| ------------------------------------ | ------------------------------------ |
| 受支持的[订阅](subscriptions.md)     | 通过 `/login` 登录                   |
| Provider API Key                     | 通过 `/login` 保存，或设置其环境变量 |
| 本地 GGUF 模型                       | 把 Pi 连接到 llama.cpp router        |
| OpenAI、Anthropic 或 Google 兼容端点 | 把它加入 `models.json`               |
| 使用自定义协议或认证流程的 Provider  | 构建或安装 Provider 扩展             |

在[模型目录](https://pi.dev/models)中浏览当前的 Provider、模型 ID、能力、上下文上限和定价。Pi 以内置目录启动，也可以叠加来自 pi.dev 的更新目录数据。缓存的目录数据离线也可用；运行 `pi update --models` 强制刷新。

## 认证

运行 `/login` 并选择一个 Provider。Pi 把凭证存储在 [`auth.json`](configuration.md#agent-directory) 中。运行 `/logout` 可以删除某个 Provider 的已存凭证。

你也可以通过 Provider 的环境变量提供 API Key。这在 CI 等不希望 Pi 写入凭证的环境中很有用。[Providers](providers.md)列出了这些变量和 Provider 特定设置。

配置了多个凭证来源时，Pi 的优先顺序是：运行时 `--api-key`、已存的 `auth.json` 凭证、`models.json` 中的 `apiKey`，最后才是 Provider 的环境变量或环境中的云凭证。Provider 扩展可以定义自己的认证行为。

请对 `auth.json` 和任何含凭证的命令保密。在你信任某个项目之后，项目的设置和扩展可以在 Pi 进程内执行。从不可信目录加载配置之前，请阅读[安全](security.md)。

## 选择模型

运行 `/model` 搜索可用模型。选择器显示对应 Provider 已有可用认证的模型。在某个模型上按 `Ctrl+S` 可把它保存为新会话的默认模型。

运行 `/thinking` 选择当前模型的 thinking level。在其中按 `Ctrl+S` 保存启动级别。Pi 只提供所选模型支持的级别。

`Ctrl+P` 在可用模型间循环。用 `/scoped-models` 控制该循环并保存选择，也可以通过[设置](settings.md#model-cycling)配置模型匹配模式。

会话会记录模型和 thinking level 的变更。恢复会话时会恢复它们，但不会改变新会话的默认值。

## 连接本地模型

Pi 直接集成 llama.cpp router。Router 会发现 GGUF 文件并按需加载模型。Pi 的 `/llama` 命令管理 router，`/model` 选择它已加载的模型。

服务器启动、模型布局、下载和连接排查见[使用 llama.cpp 运行本地模型](llama-cpp.md)。

对于 Ollama、LM Studio、vLLM、SGLang 和其他兼容服务器，请在 `models.json` 中[配置兼容端点](#configure-a-compatible-endpoint)。

<a id="configure-a-compatible-endpoint"></a>

## 配置兼容端点

当某个端点使用 Pi 已支持的 API 时，使用 [`models.json`](configuration.md#agent-directory)。这包括大多数 Ollama、LM Studio、vLLM、SGLang 和代理部署。

```json
{
  "$schema": "https://pi.dev/schemas/models.schema.json",
  "providers": {
    "ollama": {
      "baseUrl": "http://localhost:11434/v1",
      "api": "openai-completions",
      "apiKey": "ollama",
      "models": [{ "id": "qwen2.5-coder:7b" }]
    }
  }
}
```

这个占位 Key 让模型对 Pi 可用；Ollama 会忽略它。对于需要认证的端点，`apiKey` 和 header 值可以使用 `$NAME` 或 `${NAME}` 环境变量插值、字面量，或以 `!command` 开头。`$$` 和 `$!` 会生成字面的 `$` 和 `!`。`models.json` 中的命令在请求时运行，Pi 不会缓存结果。

打开 `/model` 会重新加载该文件。`models` 条目会添加或替换该 Provider 上同类型和 ID 的模型；条目默认是聊天模型，除非设置了 `type`（见[声明决策模型和图片模型](#declare-decision-and-image-models)）。用 `modelOverrides` 修改已有内置或扩展提供的聊天模型的元数据，而不替换该 Provider 的模型列表；图片和决策模型用 `imageModelOverrides` 或 `classifierModelOverrides`。未知的 override ID 会被忽略。

要把内置 Provider 转到代理，只设置它的 `baseUrl`。它的模型和认证保持不变：

```json
{
  "providers": {
    "anthropic": { "baseUrl": "https://proxy.example.com/v1" }
  }
}
```

[模型配置](models-configuration.md) 列出了每个字段。

<a id="describe-model-input-and-caching"></a>

### 描述模型输入和缓存

用 `inputLimits.images.resize` 控制 Pi 在把新图片附件、`read` 结果和工具结果图片存入对话历史之前如何编码它们：

```json
{
  "id": "vision-model",
  "input": ["text", "image"],
  "inputLimits": {
    "images": {
      "resize": {
        "maxWidth": 1568,
        "maxHeight": 1568,
        "maxBytes": 524288,
        "jpegQuality": 75
      }
    }
  }
}
```

`maxBytes` 限制 base64 编码后的载荷。省略的 resize 字段使用保守默认值：2000 × 2000 像素、编码后 4.5 MiB、JPEG 质量 80。图片只编码一次；更换模型不会重写历史图片。目录也可以用 `inputLimits.maxRequestBytes`、`images.maxPerMessage` 和 `images.maxPerRequest` 描述请求的硬限制，但 Pi 目前还不会据此重写或拒绝历史。

<a id="prompt-cache-lifetimes"></a>

用 `promptCache` 声明 Provider 对 `short` 或 `long` 保留层级尽力而为的缓存时长（秒）：

```json
{ "id": "claude-sonnet-5", "promptCache": { "short": 300, "long": 3600 } }
```

在公布的区间中选择保守的一端。当前层级没有时长数据的模型不具备缓存预热资格。`modelOverrides` 条目可以为内置或扩展模型设置 `inputLimits` 或 `promptCache`，包括通过已验证代理访问的模型。见 [`cacheWarming`](settings.md#model-and-thinking)。

### 映射 thinking 级别

用 `thinkingLevelMap` 选择 `/thinking` 提供哪些 thinking 级别，以及 Pi 为每一级发送的 Provider 值：

```json
{
  "id": "reasoning-model",
  "reasoning": true,
  "thinkingLevelMap": { "minimal": null, "xhigh": "xhigh", "max": "max" }
}
```

字符串会作为 effort 值发给 Provider，`null` 隐藏该级别。未列出的级别对 `off` 到 `high` 使用 Provider 的默认值。`xhigh` 和 `max` 需显式开启：只有映射给出字符串时 Pi 才会提供它们，且该字符串必须是 Provider 接受的值。在 `models.json` 中设置该映射，可以写在自定义模型上，或写在内置模型的 `modelOverrides` 条目里，不要写在 `settings.json` 中。

<a id="configure-sampling-by-thinking-level"></a>

### 按 thinking 层级配置采样

OpenAI 兼容 API 支持自由形式的 `samplingParams` 模型默认值，以及 `samplingParamsByThinkingLevel` 覆盖。后者使用 Pi 的 thinking level 键（`off`、`minimal`、`low`、`medium`、`high`、`xhigh` 和 `max`），而不是 `thinkingLevelMap` 中的 Provider 取值：

```json
{
  "id": "qwen-thinking-model",
  "reasoning": true,
  "samplingParams": {
    "temperature": 1.0,
    "top_p": 0.95
  },
  "samplingParamsByThinkingLevel": {
    "off": {
      "temperature": 0.7,
      "top_p": 0.8
    },
    "high": {
      "top_k": 20
    }
  }
}
```

Pi 先对不支持的 thinking level 做钳制，然后按此顺序合并模型 `samplingParams`、生效层级的覆盖，以及请求级的 `samplingParams`。后面的值按键覆盖前面的。缺失的层级沿用模型默认值。`modelOverrides` 按 key 把逐层条目与基础模型合并。这些字段只对 `openai-completions`、`openai-responses` 和 `azure-openai-responses` 生效；其他 API 会忽略它们。

兼容性设置应当描述端点请求或响应行为中已验证的差异。不要仅因为某个端点宣称兼容 OpenAI 或 Anthropic 就开启这些设置。

<a id="use-classifier-models"></a>
<a id="use-decision-models"></a>

## 使用决策模型

决策模型（在 Pi 的 API 中列在 `classifier` 模型类型下）不用于对话。它们回答关于 JSON 状态的带类型问题：从若干选项中选一个、回答是否，或给出分数，每项都带概率。Pi 通过这些 Provider 提供 TypeSafe 的 Jev 模型，通过 Workers AI 和 OpenRouter 提供 Cloudflare 的 Clef、Clef Flash 和 Clef Omni 模型，通过 Workers AI 提供 Clef 2，通过 [Decisions API](https://developers.openai.com/api/docs/guides/decisions) 提供 OpenAI 的 GPT-6 Luna，通过 GitHub Copilot 提供 GPT-6 Luna Decisions 和 Microsoft-Decision-1，通过 OpenCode Zen 和 Go 提供 Gemini Decision 1 和 GPT-6 Luna Decision，以及 Baseten 的 bison-1、groundhog-1、elephant-1、mammoth-1 和 joey-1：

| Provider                | 模型 ID                                                                                                                                                                                                                  | 认证                                            |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------- |
| `typesafe`              | `jev-latest`                                                                                                                                                                                                             | `TYPESAFE_API_KEY`                              |
| `openrouter`            | `typesafe/jev-1.13`、`typesafe/jev-1.14`、`~typesafe/jev-latest`、`cloudflare/clef`、`cloudflare/clef-flash`、`cloudflare/clef-omni`                                                                                     | `OPENROUTER_API_KEY` 或 `/login`                |
| `cloudflare-workers-ai` | `typesafe/jev`、`typesafe/jev-1.14.0`、`@cf/cloudflare/clef-2`、`@cf/cloudflare/clef`、`@cf/cloudflare/clef-flash`、`@cf/cloudflare/clef-omni`                                                                           | `CLOUDFLARE_API_KEY` 和 `CLOUDFLARE_ACCOUNT_ID` |
| `vercel-ai-gateway`     | `typesafe-ai/jev`                                                                                                                                                                                                        | `AI_GATEWAY_API_KEY`                            |
| `opencode`              | `jev-1.13`、`jev-1.13-free`、`jev-1.14`、`gemini-decision-1`、`gpt-6-luna-decision`                                                                                                                                      | `OPENCODE_API_KEY`                              |
| `opencode-go`           | `jev-1.14`、`gemini-decision-1`、`gpt-6-luna-decision`                                                                                                                                                                   | `OPENCODE_API_KEY`                              |
| `openai`                | `gpt-6-luna`                                                                                                                                                                                                             | `OPENAI_API_KEY`                                |
| `baseten`               | `decision-models/baseten-bison-latest`、`decision-models/baseten-groundhog-latest`、`decision-models/baseten-elephant-9b-latest`、`decision-models/baseten-mammoth-27b-latest`、`decision-models/baseten-joey-2b-latest` | `BASETEN_API_KEY`                               |
| `github-copilot`        | `gpt-6-luna-decisions`、`microsoft-decision-1`                                                                                                                                                                           | `COPILOT_GITHUB_TOKEN` 或 `/login`              |

[llama.cpp router](llama-cpp.md#classification) 上的 chat 模型也会列在 `classifier` 模型类型下。

OpenAI 的 Decisions API 需要 API key。Sign in with ChatGPT 凭证对它无效，所以当 `openai` 通过 `/login` 登录时，即使设置了 `OPENAI_API_KEY`，`gpt-6-luna` 也不会被列为可用；请先登出 `openai` 再使用该 key。该 API 拒绝超过 922K Token 的输入，但运行时间超过约五秒的请求（目前大致超过 600K 输入 Token）会以网关超时失败。

账号能用哪些 GitHub Copilot 决策模型取决于套餐：Microsoft-Decision-1 只限于 Business 和 Enterprise，组织也可以关掉模型。使用 `/login` 时，pi 只列出该账号 Copilot 模型目录中的决策模型。使用 `COPILOT_GITHUB_TOKEN` 时两者都会列出。

决策模型不会出现在 `/model` 中。模型通过 [`codemode`](cli.md#enable-codemode) 工具到达它们；除非某个 MCP 服务器打开了它，否则它是关闭的。在[设置](settings.md#tools)中用 `"defaultTools": ["+codemode"]` 启用。脚本随后用 `models.getAvailableOfType("classifier")` 列出决策模型，并调用 `models.classify(model, { state, questions })`：

```js
const jev = await models.getModelOfType('classifier', 'typesafe', 'jev-latest');
const result = await models.classify(jev, {
  state: { message: 'The change works, thanks.' },
  questions: {
    approved: {
      type: 'bool',
      instructions: 'Does the user approve of the result?',
      criteria: { true: 'Approval', false: 'No approval' },
    },
  },
});
return result.answers;
```

[Codemode](codemode.md#classify) 描述了问题和答案的类型。

`input` 包含 `"image"` 的决策模型还会判断通过 `images` 传入的图片；其他决策模型对它们返回错误。图片输入可用于 GPT-6 Luna、来自 `typesafe` 和 `cloudflare-workers-ai` 的 Jev、来自 `cloudflare-workers-ai` 的 Clef、Baseten 模型，以及目录列出图片输入的 OpenRouter 模型。Jev 接受 PNG 和 JPEG，TypeSafe 自己的 API 上图片输入是实验性的。Clef 接受 PNG、JPEG 和 WebP，Clef 2 每次请求最多 32 张，其他 Clef 模型最多四张。来自 `vercel-ai-gateway` 和 `opencode` 的 Jev 只接受文本。

每个 System One 服务用自己的请求格式接收图片，由模型的 `compat.imageInput` 设置。内置模型会设置它，因此覆盖 Provider 的 `baseUrl` 会保留它。代理其他服务决策模型的自定义 Provider 在 `models.json` 的 Provider 级 `compat` 中设置它（见 [System One 兼容性](models-configuration.md#typesafe-system-one)）。OpenRouter 尤其会以 TypeSafe 的格式应答且不报错，但会丢掉图片。

当服务报告 Token 数时（所有 System One 服务都会），`result.usage` 会带上它们及其费用。Pi 把脚本的 `classify()` 调用用量加到 `codemode` 工具结果上，因此会计入页脚和 `/session` 的会话费用。费用使用模型目录中的价格；没有价格的模型（例如 TypeSafe 直接的 `jev-latest`）报告 Token 但不计费。

扩展通过 `ctx.modelRegistry.classify()` 调用决策模型，不经过 codemode。[虚拟模型](virtual-models.md#route-requests)可以用它们来路由请求；见 `jev-router.ts` 示例。

<a id="declare-decision-and-image-models"></a>

### 声明决策模型和图片模型

`models.json` 中带 `"type": "classifier"` 的条目声明一个决策模型，带 `"type": "image"` 的条目声明一个图片模型。它们需要自己的 `api`（Provider 级 `api` 只适用于聊天模型），以及来自条目或 Provider 的 base URL，除非它们替换该 Provider 同类型同 ID 的模型，此时沿用后者的 `api` 和 base URL。聊天模型和决策模型可以共用同一个 ID，例如一台服务器为两者提供相同的权重：

```json
{
  "providers": {
    "home": {
      "baseUrl": "http://localhost:4000/v1",
      "api": "openai-completions",
      "apiKey": "home",
      "models": [
        { "id": "gemma4" },
        { "type": "classifier", "id": "gemma4", "api": "typesafe-system-one", "contextWindow": 32768 }
      ]
    }
  }
}
```

早于决策和图片条目的 Pi 版本会忽略 `type`：它们把第二个条目读作聊天模型，从而替换第一个。

任何内置的决策和图片 API 都能用于任何 Provider：决策模型有 `typesafe-system-one`、`cloudflare-workers-ai-system-one`、`openai-decisions`、`llama-cpp-classify` 和 `pi-decision`，图片模型有 `openrouter-images`、`openrouter-chat-images` 和 `pi-image`。Provider 自己实现的 API 优先，例如 Cloudflare 的实现会补上 account ID。使用另一模型类型内置 API 的条目会被拒绝，例如没有 `type` 却使用 `typesafe-system-one` 的条目。

`modelOverrides` 修改聊天模型。`imageModelOverrides` 和 `classifierModelOverrides` 修改图片和决策模型，因此 ID 相同的聊天模型和图片模型（例如 OpenRouter 的 `google/gemini-3-pro-image`）可以分别修改：

```json
{
  "providers": {
    "typesafe": {
      "classifierModelOverrides": {
        "jev-latest": { "name": "Jev", "inputLimits": { "images": { "maxPerRequest": 2 } } }
      }
    }
  }
}
```

<a id="use-image-models"></a>

## 使用图片模型

图片模型根据 Prompt 和可选的输入图片生成图片。Pi 列出 OpenRouter 的图片模型（例如 `google/gemini-2.5-flash-image` 和 `black-forest-labs/flux.2-pro`）和 Radius 的图片模型（组织启用时）；各自使用与其聊天模型相同的 API key 或 `/login` 凭证。

和决策模型一样，图片模型不会出现在 `/model` 中。模型通过 [`codemode`](cli.md#enable-codemode) 工具到达它们。脚本用 `models.getAvailableOfType("image")` 列出它们，并调用 `models.generateImages(model, { input }, options?)`。结果的 `output` 保存 base64 图片块，`image()` 把它们附加到 `codemode` 结果上，模型就能看到：

```js
const painter = await models.getModelOfType('image', 'openrouter', 'google/gemini-2.5-flash-image');
const result = await models.generateImages(
  painter,
  { input: [{ type: 'text', text: 'A red fox in the snow, watercolor' }] },
  { aspectRatio: '16:9', size: '2K' },
);
if (result.stopReason !== 'stop') return result.errorMessage;
for (const block of result.output) if (block.type === 'image') image(block);
```

`input` 也可以包含 `{ type: "image", data, mimeType }` 块，用于编辑或作为参考。Pi 把脚本的图片调用用量加到 `codemode` 工具结果上，和分类器调用一样。生成的图片不会保存到磁盘。[Codemode](codemode.md#generate-images) 描述完整 API。

扩展通过 `ctx.modelRegistry.generateImages()` 生成图片，不经过 codemode。

## 添加自定义 Provider

当 Provider 需要自定义流式处理、模型发现或认证行为时，使用扩展。扩展工作流见[自定义 Provider](custom-provider.md)。

## 排查问题

### 模型不出现

确认它的 Provider 已有可用认证。自定义模型可以从 `models.json` 加载，但在 Pi 能解析凭证之前，它们不会出现在 `/model` 中。对于 llama.cpp，只显示 router 当前已加载的模型。

### 认证只在一个 Shell 中生效

检查该 Key 是否来自环境变量而不是 `auth.json`。环境变量必须存在于启动 Pi 的那个进程中。

### 在远程机器上登录会打开浏览器

如果 Provider 支持无头认证流程，请使用它。有些 Provider 允许你把最终的跳转 URL 或授权码粘贴回 Pi。见[以交互方式认证](providers.md#authenticate-interactively)。

### 兼容端点拒绝请求

检查它在 `models.json` 中的 API 类型和兼容性设置。上游服务器必须支持相应的请求字段和行为。

---

> **法律声明**：本页面是 pi.dev 官方文档的中文翻译版本，仅供学习参考。本网站与 [pi.dev](https://pi.dev/) 及 Earendil Inc. 无任何法律关系。
