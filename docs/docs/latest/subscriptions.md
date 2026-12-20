# 订阅

> 本页面是 [Pi 官方文档](https://pi.dev/docs/latest/subscriptions) 的中文翻译。仅供学习参考。

一些 AI Provider 允许用已经付费的套餐使用 Pi，而不是按 API 用量付费。用量计入该套餐的限额。

Pi 按 Provider 用两种方式之一连接套餐：

- 用账号登录：Pi 打开一个浏览器页面，或显示一个要在 Provider 网站上输入的代码。
- 使用套餐的 API Key：在 Provider 网站上为该套餐创建 Key，再交给 Pi。

[下表](#supported-subscriptions) 列出每个套餐用哪种方式。

<a id="sign-in-with-your-account"></a>

## 用账号登录

在 Pi 中运行 `/login`，选择 **Sign in with an account**，然后选择订阅。

Pi 会打开一个浏览器页面，或显示一个要在 Provider 网站上输入的代码。登录后，Pi 把凭证保存在 [`auth.json`](configuration.md#agent-directory)，并在 Provider 允许的范围内自行续期。然后用 `/model` 选择模型。每个订阅的模型都带有它的 Provider ID 作为标签，例如 `[openai-codex]`。

在远程或无头机器上，用任何有浏览器的机器打开登录链接。如果之后浏览器无法连回 Pi，把浏览器地址栏里的最终 URL（或它显示的代码）粘贴到 Pi。

运行 `/logout` 登出。这只删除本机上的凭证，不会在 Provider 处取消访问；那要到 Provider 的账号设置里操作。

<a id="use-the-plans-api-key"></a>

## 使用套餐的 API Key

在 Provider 网站上为该套餐创建 API Key。有些 Provider 给套餐单独的 Key，和按量付费的 Key 分开；请用套餐的 Key。

在 Pi 中运行 `/login`，选择 **Sign in with an API key**，选择套餐，然后粘贴 Key。Pi 把它保存在 [`auth.json`](configuration.md#agent-directory)。

<a id="supported-subscriptions"></a>

## 支持的订阅

| 订阅                                              | Provider ID                                                              | 连接方式       |
| ------------------------------------------------- | ------------------------------------------------------------------------ | -------------- |
| [ChatGPT 套餐](#chatgpt-plan)                     | `openai`、`openai-codex`                                                 | 登录           |
| [GitHub Copilot](#github-copilot)                 | `github-copilot`                                                         | 登录           |
| [Google AI Ultra 套餐](#google-ai-ultra-plan)     | `google-ai-ultra`                                                        | 登录           |
| [Kimi Code](#kimi-code)                           | `kimi-coding`                                                            | 登录或 API Key |
| [Meta Muse](#meta-muse)                           | `meta`                                                                   | 登录           |
| [SuperGrok 或 X Premium](#supergrok-or-x-premium) | `xai`                                                                    | 登录           |
| [OpenCode Go](#opencode-go)                       | `opencode-go`                                                            | API Key        |
| [Z.AI GLM Coding Plan](#zai-glm-coding-plan)      | `zai`、`zai-coding-cn`                                                   | API Key        |
| [Qwen Token Plan](#qwen-token-plan)               | `qwen-token-plan`、`qwen-token-plan-individual` 及其 `-cn` 变体          | API Key        |
| [Xiaomi MiMo Token Plan](#xiaomi-mimo-token-plan) | `xiaomi-token-plan-ams`、`xiaomi-token-plan-sgp`、`xiaomi-token-plan-cn` | API Key        |

每个 Provider 自行决定哪些套餐包含 API 使用、能用哪些模型、用量多少。请查看 Provider 自己的条款。

<a id="chatgpt-plan"></a>

### ChatGPT 套餐

使用 ChatGPT 套餐有两种方式：

- 用 ChatGPT 登录（`openai`）：运行 `/login openai` 并选择 **Sign in with ChatGPT**。Pi 使用你的 ChatGPT 套餐上的 OpenAI API 模型。适用于 Go、Plus、Pro 和 Business 套餐。这种登录不能使用决策模型。
- Codex（`openai-codex`）：运行 `/login openai-codex` 并选择 **Sign in with an account**。Pi 通过 ChatGPT 使用 Codex 模型，和 Codex 应用用的是同一服务，受你套餐的 Codex 限额约束。见 OpenAI 的 [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)。

ChatGPT Business 工作区有自己的用量限额；达到限额时，请工作区管理员提高它。

<a id="github-copilot"></a>

### GitHub Copilot

运行 `/login github-copilot`。Pi 会询问 GitHub Enterprise 域名（github.com 则留空），然后显示一个要在 GitHub 上输入的代码。模型列表跟随你的 Copilot 套餐所包含的内容。

<a id="google-ai-ultra-plan"></a>

### Google AI Ultra 套餐

在你的 Google AI Ultra 套餐上使用 Gemini 模型。

1. 运行 `/login google-ai-ultra`，或运行 `/login`，选择 **Sign in with an account**，再选 **Google AI Ultra plan**。
2. 在浏览器里用拥有 AI Ultra 套餐的 Google 账号继续，并允许访问。
3. Pi 显示 "Google AI Ultra plan connected"。用 `/model` 选择模型。

模型：Gemini Helium、Gemini Hydrogen、Gemini Neon、Gemini Carbon 和 Gemini 3.5 Flash-Lite。

需要注意：

- 套餐为 Pi 中的 Gemini 模型提供每月额度，五个模型共用。额度用完后 Pi 会停止并显示 Google 的消息，Google 提供了重置时间时会一并显示。在此之前可以改用 Gemini API Key。
- Google 会在 7 天后结束登录。届时 Pi 会要求你再运行一次 `/login`。
- 套餐上的请求遵循 Google 的 [Unpaid Services 条款](https://ai.google.dev/gemini-api/terms#unpaid-services)：Google 可能记录并审查 Prompt 和响应。
- 如果想改用 Gemini API Key，在 `/login` 的 API keys 下选择 **Google**，或设置 `GEMINI_API_KEY`。这些请求按该 Key 计费。

见 Google 的指南：https://ai.dev/connect

<a id="kimi-code"></a>

### Kimi Code

运行 `/login kimi-coding` 并选择 **Sign in with Kimi Code**。Pi 会显示一个要在 kimi.com 上输入的代码。也可以使用 Kimi Code 会员的 API Key：`/login kimi-coding`，选择 **Sign in with an API key**，或设置 `KIMI_API_KEY`。

<a id="meta-muse"></a>

### Meta Muse

运行 `/login meta` 并选择 **Sign in with Meta**。Pi 会显示一个要在 meta.com 上输入的代码。Meta 的登录不能自动续期：到期后 Pi 会要求你重新登录。

<a id="supergrok-or-x-premium"></a>

### SuperGrok 或 X Premium

运行 `/login xai` 并选择 **Sign in with SuperGrok or X Premium**。Pi 会显示一个要在 x.ai 上输入的代码。

<a id="opencode-go"></a>

### OpenCode Go

在 [opencode.ai](https://opencode.ai) 创建 Key，然后使用 `/login opencode-go` 或设置 `OPENCODE_API_KEY`。同一变量也用于 OpenCode Zen（`opencode`），那是按量付费，不是套餐。

<a id="zai-glm-coding-plan"></a>

### Z.AI GLM Coding Plan

为 GLM Coding Plan 创建 Key（不是按量付费的 Key）。全球服务用 `zai` 和 `ZAI_API_KEY`，中国服务用 `zai-coding-cn` 和 `ZAI_CODING_CN_API_KEY`。

<a id="qwen-token-plan"></a>

### Qwen Token Plan

Token Plan 有个人版和团队版。中国境外在 [QwenCloud](https://docs.qwencloud.com/token-plan/overview) 销售；中国境内在阿里云百炼销售。订阅后，在 Token Plan 页面生成该套餐自己的 API Key（QwenCloud 的 Key 以 `sk-sp-` 开头）。按量付费的 Key 不能用。按你的版本和购买地选择 Provider：

| 套餐         | Provider ID                     | 环境变量                                |
| ------------ | ------------------------------- | --------------------------------------- |
| 团队         | `qwen-token-plan`               | `QWEN_TOKEN_PLAN_TEAM_API_KEY`          |
| 团队（中国） | `qwen-token-plan-cn`            | `QWEN_TOKEN_PLAN_TEAM_CN_API_KEY`       |
| 个人         | `qwen-token-plan-individual`    | `QWEN_TOKEN_PLAN_INDIVIDUAL_API_KEY`    |
| 个人（中国） | `qwen-token-plan-individual-cn` | `QWEN_TOKEN_PLAN_INDIVIDUAL_CN_API_KEY` |

<a id="xiaomi-mimo-token-plan"></a>

### Xiaomi MiMo Token Plan

订阅后，从 [Token Plan 页面](https://platform.xiaomimimo.com/#/console/plan-manage) 复制该套餐的 API Key（以 `tp-` 开头，团队套餐为 `ttp-`）。按量付费的 Key（`sk-`）不能用。同一页面会显示套餐的 Base URL；选择区域与之匹配的 Provider：

| 区域                       | Provider ID             | 环境变量                        |
| -------------------------- | ----------------------- | ------------------------------- |
| 欧洲（`token-plan-ams`）   | `xiaomi-token-plan-ams` | `XIAOMI_TOKEN_PLAN_AMS_API_KEY` |
| 新加坡（`token-plan-sgp`） | `xiaomi-token-plan-sgp` | `XIAOMI_TOKEN_PLAN_SGP_API_KEY` |
| 中国（`token-plan-cn`）    | `xiaomi-token-plan-cn`  | `XIAOMI_TOKEN_PLAN_CN_API_KEY`  |

---

> **法律声明**：本页面是 pi.dev 官方文档的中文翻译版本，仅供学习参考。本网站与 [pi.dev](https://pi.dev/) 及 Earendil Inc. 无任何法律关系。
