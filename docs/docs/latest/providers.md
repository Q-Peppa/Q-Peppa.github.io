# Providers

> 本页面是 [Pi 官方文档](https://pi.dev/docs/latest/providers) 的中文翻译。仅供学习参考。

大多数托管 Provider 支持以下认证方式中的一种或两种：

- 通过浏览器或设备流程进行由 OAuth 支持的登录。
- 提供 API Key。

用 `/login [provider]` 查看某个 Provider 支持的方式。Amazon Bedrock 和 Google Vertex AI 也可以使用环境中的云凭证。

要用已经付费的套餐，见[订阅](subscriptions.md)。

## 以交互方式认证

运行 `/login` 并选择一个 Provider。Pi 会引导你完成它的 OAuth 或 API Key 流程，并把得到的凭证保存到 [`auth.json`](configuration.md#agent-directory)。

在远程或无头机器上，OAuth 回调可能无法到达本地进程。出现提示时，把最终的跳转 URL 或授权码粘贴回 Pi。

运行 `/logout` 并选择一个 Provider 可以删除它已存的凭证。这不会取消环境变量、不会移除 `models.json` 中的认证，也不会在 Provider 处吊销凭证。

`auth.json` 可能包含 API Key 和 OAuth Token。请对它保密，不要提交它。

<a id="use-an-api-key-from-the-environment"></a>

## 使用环境变量中的 API Key

环境变量在 CI 以及任何不希望 Pi 保存 Key 的场景都很有用。启动 Pi 之前设置该变量：

```bash
export ANTHROPIC_API_KEY=sk-ant-...
pi
```

下表覆盖只有一个主要 API Key 变量的 Provider。需要额外配置或支持环境凭证的 Provider 在 [Provider 特定配置](#provider-specific-config) 中介绍。

| Provider                                              | 环境变量                                |
| ----------------------------------------------------- | --------------------------------------- |
| Anthropic                                             | `ANTHROPIC_API_KEY`                     |
| Ant Ling                                              | `ANT_LING_API_KEY`                      |
| OpenAI                                                | `OPENAI_API_KEY`                        |
| DeepSeek                                              | `DEEPSEEK_API_KEY`                      |
| NVIDIA NIM                                            | `NVIDIA_API_KEY`                        |
| Google Gemini                                         | `GEMINI_API_KEY`                        |
| GitHub Copilot                                        | `COPILOT_GITHUB_TOKEN`                  |
| Mistral                                               | `MISTRAL_API_KEY`                       |
| Groq                                                  | `GROQ_API_KEY`                          |
| Cerebras                                              | `CEREBRAS_API_KEY`                      |
| xAI                                                   | `XAI_API_KEY`                           |
| OpenRouter                                            | `OPENROUTER_API_KEY`                    |
| Vercel AI Gateway                                     | `AI_GATEWAY_API_KEY`                    |
| ZAI Coding Plan（全球）                               | `ZAI_API_KEY`                           |
| ZAI Coding Plan（中国）                               | `ZAI_CODING_CN_API_KEY`                 |
| OpenCode Zen and Go                                   | `OPENCODE_API_KEY`                      |
| Radius                                                | `RADIUS_API_KEY`                        |
| TypeSafe（[决策模型](models.md#use-decision-models)） | `TYPESAFE_API_KEY`                      |
| Hugging Face                                          | `HF_TOKEN`                              |
| Fireworks                                             | `FIREWORKS_API_KEY`                     |
| Together AI                                           | `TOGETHER_API_KEY`                      |
| Baseten                                               | `BASETEN_API_KEY`                       |
| Kimi For Coding                                       | `KIMI_API_KEY`                          |
| Meta                                                  | `META_API_KEY`                          |
| MiniMax                                               | `MINIMAX_API_KEY`                       |
| MiniMax（中国）                                       | `MINIMAX_CN_API_KEY`                    |
| Moonshot AI（全球和中国）                             | `MOONSHOT_API_KEY`                      |
| Qwen Token Plan Team                                  | `QWEN_TOKEN_PLAN_TEAM_API_KEY`          |
| Qwen Token Plan Team（中国）                          | `QWEN_TOKEN_PLAN_TEAM_CN_API_KEY`       |
| Qwen Token Plan Individual                            | `QWEN_TOKEN_PLAN_INDIVIDUAL_API_KEY`    |
| Qwen Token Plan Individual（中国）                    | `QWEN_TOKEN_PLAN_INDIVIDUAL_CN_API_KEY` |
| Xiaomi MiMo                                           | `XIAOMI_API_KEY`                        |
| Xiaomi MiMo Token Plan（中国）                        | `XIAOMI_TOKEN_PLAN_CN_API_KEY`          |
| Xiaomi MiMo Token Plan（阿姆斯特丹）                  | `XIAOMI_TOKEN_PLAN_AMS_API_KEY`         |
| Xiaomi MiMo Token Plan（新加坡）                      | `XIAOMI_TOKEN_PLAN_SGP_API_KEY`         |

Anthropic 也把 `ANTHROPIC_OAUTH_TOKEN` 识别为 API 凭证，把 `ANTHROPIC_AUTH_TOKEN` 识别为 bearer 认证。

没有设置 key 或 token 时，若设置了 `ANTHROPIC_FEDERATION_RULE_ID`、`ANTHROPIC_ORGANIZATION_ID` 和 `ANTHROPIC_IDENTITY_TOKEN_FILE`，Anthropic 会使用工作负载身份联合：Anthropic SDK 把 identity token 换成短时 access token，并自行刷新（会重新读取 identity token 文件，因此长会话要保持该文件是新的）。设置了 `ANTHROPIC_SERVICE_ACCOUNT_ID` 和 `ANTHROPIC_WORKSPACE_ID` 时会原样传递。

## 从命令加载 API Key

要在不把解析出的 Key 写入磁盘的情况下使用密钥管理器，请把 `auth.json` 中某个 Provider 的 `key` 设为一个以 `!` 开头的命令：

```json
{
  "anthropic": {
    "type": "api_key",
    "key": "!security find-generic-password -ws 'anthropic'"
  }
}
```

Pi 在第一次需要该 Key 时运行命令，并在进程存活期间缓存它的标准输出。输出为空、超时或非零退出会让该 Key 保持未解析：`/login` 会把该 Provider 显示为 `stored key did not resolve`。要重试（例如登录密钥管理器之后），在 `/login` 里再次输入同一条 `!command`，或重启 Pi。

<a id="provider-specific-config"></a>

## Provider 特定配置

下面的 Provider 有额外的准备步骤、需要额外设置，或可以使用其平台提供的凭证。

已存的 API Key 凭证可以包含一个 `env` 对象。它的值对该 Provider 优先于进程环境：

```json
{
  "cloudflare-workers-ai": {
    "type": "api_key",
    "key": "...",
    "env": {
      "CLOUDFLARE_ACCOUNT_ID": "account-id"
    }
  }
}
```

<a id="radius"></a>

### Radius

Radius 是 Pi 的开发者 Earendil Works 为 Pi 打造的服务。它提供可定制的 AI 网关，内置组织级控制和数据分析，以及用于分享你用 Pi 创作内容的 artifacts。

开始使用：在 Pi 中运行 `/login radius`。这会把 Radius 加为 Provider，它的模型会像其他 Provider 一样出现在 `/model` 中。

Radius 也有 MCP 服务器，因此 Pi 可以替你管理 Radius。

Radius 目前处于早期 alpha，变化很快。更多信息见 [radius.earendil.com](https://radius.earendil.com)。

Pi 先尝试恢复的会话里的模型，然后是保存的 `/model` 选择。如果都不可用，Pi 向 Radius 询问你账号推荐的模型。Pi 缓存模型列表，不缓存推荐。如果目录无法刷新，Pi 在可用时使用内置默认模型。

Pi 将每个自定义 Radius 网关的目录与公开目录分开保存。如果使用自定义网关，显式配置其凭证：否则它可能会从环境变量继承 `RADIUS_API_KEY`。

### OpenRouter

用 `/login openrouter` 或 `OPENROUTER_API_KEY` 认证。

配置 key 后，Pi 只列出该 key 可使用的 OpenRouter 聊天模型，附带该 key 的上下文大小、最大输出和价格。这些数据来自 OpenRouter 的 `/models/user` 端点，反映在 OpenRouter 中设置的 guardrails 和 Provider 限制。图片和决策模型不会被过滤。

Pi 在交互模式下启动时、`/model` 打开时、`/login` 之后，以及 `pi update --models` 时在后台刷新该列表。最后的列表会被保存，并在离线、`pi -p` 和 RPC 模式下使用。在 `/login` 之外切换 key 后，前一个 key 的列表会保留到下次刷新。

区域端点会把模型过滤到它们的区域。要使用区域端点，在 [`models.json`](models.md#configure-a-compatible-endpoint) 中设置基础 URL：

```json
{
  "providers": {
    "openrouter": { "baseUrl": "https://us.openrouter.ai/api/v1" }
  }
}
```

如果基础 URL 在 `/models/user` 处拒绝该 key，或者没有该端点（例如把代理配置为 OpenRouter 基础 URL），Pi 会列出所有 OpenRouter 模型。

### Azure OpenAI

Provider ID 是 `azure`（原名 `azure-openai-responses`）。在 `auth.json`、`models.json` 和 `settings.json` 中用这个 key，模型引用也一样，例如 `--model azure/gpt-5.4`。

`azure` Provider 通过 Responses API 提供 OpenAI 模型，通过 Chat Completions 提供 Microsoft Foundry 模型，例如 `azure/deepseek-v4-pro`。

设置 API Key，以及 base URL 或资源名：

```bash
export AZURE_OPENAI_API_KEY=...
export AZURE_OPENAI_BASE_URL=https://your-resource.ai.azure.com
# 或者：
export AZURE_OPENAI_RESOURCE_NAME=your-resource
```

`ai.azure.com`、`cognitiveservices.azure.com` 和 `openai.azure.com` 下的资源根 URL 会被规范化为 OpenAI API 路径。
Pi 把模型 ID 作为部署名发送。如果部署名不同，用 `AZURE_OPENAI_DEPLOYMENT_NAME_MAP` 映射：

```bash
export AZURE_OPENAI_DEPLOYMENT_NAME_MAP=gpt-5.4=my-gpt-deployment,deepseek-v4-pro=my-deepseek
```

`AZURE_OPENAI_API_VERSION` 覆盖 OpenAI 模型的 API 版本（默认 `v1`）。

要使用 Pi 未内置的 Foundry 模型，在 [`models.json`](models.md#configure-a-compatible-endpoint) 的 `azure` 下添加它，并设置 `api: "openai-completions"`。自定义模型需要 `baseUrl`；设置后 `AZURE_OPENAI_BASE_URL` 和 `AZURE_OPENAI_RESOURCE_NAME` 优先于它：

```json
{
  "providers": {
    "azure": {
      "baseUrl": "https://your-resource.services.ai.azure.com",
      "models": [{ "id": "your-deployment", "api": "openai-completions" }]
    }
  }
}
```

### Amazon Bedrock

Bedrock 可以使用 bearer token 或环境中的 AWS 凭证来源：

```bash
# 命名 profile
export AWS_PROFILE=your-profile

# IAM keys
export AWS_ACCESS_KEY_ID=AKIA...
export AWS_SECRET_ACCESS_KEY=...
# 临时凭证需要该项
export AWS_SESSION_TOKEN=...

# Bedrock bearer token
export AWS_BEARER_TOKEN_BEDROCK=...

# 当 profile 或 AWS SDK 配置未提供时的区域
export AWS_REGION=us-west-2
# 也支持 AWS_DEFAULT_REGION
```

Pi 还通过标准的 `AWS_CONTAINER_CREDENTIALS_*` 和 `AWS_WEB_IDENTITY_TOKEN_FILE` 变量支持 ECS 任务凭证和 IRSA。

### Cloudflare AI Gateway

该网关需要 Token、account ID 和 gateway ID：

```bash
export CLOUDFLARE_API_KEY=...
export CLOUDFLARE_ACCOUNT_ID=...
export CLOUDFLARE_GATEWAY_ID=...
```

account ID 和 gateway ID 可以来自进程环境，也可以来自 `auth.json` 中凭证的 `env` 对象。

`CLOUDFLARE_API_KEY` 用于向网关认证 Pi。上游访问可以使用 Cloudflare 统一计费、存储在该网关中的凭证，或为 `models.json` 中该 Provider 配置的 `Authorization` header。

### Cloudflare Workers AI

Workers AI 需要 Token 和 account ID：

```bash
export CLOUDFLARE_API_KEY=...
export CLOUDFLARE_ACCOUNT_ID=...
```

account ID 也可以存储在凭证的 `env` 对象中。

### Google Vertex AI

使用 Google Cloud API Key：

```bash
export GOOGLE_CLOUD_API_KEY=...
```

要使用 Application Default Credentials，请配置项目和位置：

```bash
export GOOGLE_CLOUD_PROJECT=your-project
# 也支持 GCLOUD_PROJECT
export GOOGLE_CLOUD_LOCATION=us-central1
```

然后认证：

```bash
gcloud auth application-default login
```

要改用服务账号 Key 文件，请设置 `GOOGLE_APPLICATION_CREDENTIALS`，并同时设置项目和位置。

---

> **法律声明**：本页面是 pi.dev 官方文档的中文翻译版本，仅供学习参考。本网站与 [pi.dev](https://pi.dev/) 及 Earendil Inc. 无任何法律关系。
