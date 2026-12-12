# 使用 llama.cpp 运行本地模型

> 本页面是 [Pi 官方文档](https://pi.dev/docs/latest/llama-cpp) 的中文翻译。仅供学习参考。

Pi 支持 [llama.cpp](https://llama.app) router 服务器。Router 会发现多个 GGUF 模型，并按需加载或卸载它们。

## 安装 llama.cpp

可以在本机安装 llama.cpp：

- **Mac 和 Windows**：安装 [Llama 应用](https://llama.app)，一个放在系统托盘里的桌面应用
- **Linux（或只要命令行）**：一行安装命令：

```bash
curl -LsSf https://llama.app/install.sh | sh
```

验证安装：

```bash
llama --version
```

其他安装方式（包括包管理器和从源码构建）见[官方安装页](https://llama.app/docs/installation)。

## 启动 router

如果安装了桌面应用，`llama serve` 已经在运行。可以打开 [localhost:9931](http://localhost:9931/v1/models) 的模型列表来确认。

如果没有，启动 `llama serve` 时不要传 `--model`、`-m` 或 `-hf`。传入模型会启动单模型模式而不是 router 模式。router 配置见 [llama.cpp server 指南](https://llama.app/docs/serve#serving-multiple-models-router-mode)。

有两种方式：

- 自动加载：默认情况下，模型按需加载。
- 手动加载：加上 `--no-models-autoload`，然后用 `/llama` 在选择之前加载模型。

自动加载时，直接启动：

```bash
llama serve
```

多数情况下不需要额外标志，默认值应当够用。进阶用法里，下面是一些可能用到的标志：

- `-ngl all` 把所有层卸载到 GPU。省略它则使用自动 GPU 卸载。
- `-c 32768` 以 Token 为单位设置上下文大小。用 `-c 0` 表示模型的完整上下文窗口，这可能显著增加内存需求。上下文在并行的 server slot 之间共享。
- `--models-dir ~/models` 从自定义本地目录发现本地 GGUF 文件。
- `--models-max 0` 控制同时可以加载到内存中的模型数量。

默认情况下，模型存放在标准的 Hugging Face 本地缓存目录。多模态和分片模型直接支持：

```text
~/.cache/huggingface/hub/
├── models--google--gemma-4-E2B-it-qat-q4_0-gguf/
│   └── snapshots/<rev>/
│       ├── gemma-4-E2B_q4_0-it.gguf
│       └── gemma-4-E2B-it-mmproj.gguf
└── models--ggml-org--Inkling-2-Mini-GGUF/
    └── snapshots/<rev>/Inkling-2-Mini-IQ4_NL.gguf
```

router 还通过 `--models-preset` 支持预设文件，见 [server 指南](https://llama.app/docs/serve#serving-multiple-models-router-mode)。

如果更想手动加载，给 `llama serve` 加上 `--no-models-autoload`，并用 Pi 的 `/llama` 命令加载或卸载模型。

<a id="configure-pi"></a>

## 配置 Pi

启动 Pi 并配置 Provider：

```text
/login llama.cpp
```

输入 router URL 和可选的 API Key。默认 URL 是 `http://127.0.0.1:9931`。

用 `/model` 为当前会话选择模型。如果关闭了自动加载，先用 `/llama` 加载它。

不用 `/login` 也可以用环境变量配置相同的值：

```bash
export LLAMA_BASE_URL=http://127.0.0.1:9931
export LLAMA_API_KEY=optional-secret
pi
```

如果服务器使用 API Key，请用匹配的 `--api-key` 值启动 `llama serve`。只在本机访问时保留 `--host 127.0.0.1`。

<a id="manage-models"></a>

## 管理模型

运行：

```text
/llama
```

- 选择一个未加载的模型来加载它。
- 选择一个已加载的模型来卸载它。
- 选择 **Download model…**，搜索 Hugging Face，然后选择仓库和量化方式。也可以直接输入 `owner/repository[:quant]`。
- 加载或下载期间按 Escape 确认取消。

Hugging Face 搜索会依次使用 `HF_TOKEN`（如果已设置）、`$HF_TOKEN_PATH`、`$HF_HOME/token`、`$XDG_CACHE_HOME/huggingface/token` 和 `~/.cache/huggingface/token`。搜索在未认证时也可用，但速率限制更低。下载受限仓库之前 Pi 会警告并给出其访问页面链接。下载由 llama.cpp 服务器执行，所以所选仓库需要访问权限时，它的进程也必须带有 `HF_TOKEN`。

如果还有其他模型已加载，Pi 会询问是先卸载它们还是保持加载。Pi 不会静默卸载模型，也从不删除模型文件。Router 可能与其他客户端共用，所以 `/llama` 总是显示 router 的当前状态。

已加载和休眠的模型都会出现在 `/model` 中。休眠模型在被选中时自动唤醒。启用 router 自动加载时，未加载的模型也会出现，并按需加载。

`/model` 和 `/llama` 会给每个模型标注它的来源：`preset`、`models-dir`，或 Hugging Face 缓存中的下载标为 `hf cache`。用 `hf-repo` 或 `hf-repo-draft` 加载文件的预设会让 router 把这些下载再列一次。Pi 把它们标为 `same repo as <预设>` 和 `draft for <预设>`，并列在最后，因为选中它们会跳过预设的设置，而 draft 模型只会加速它的主模型。两个列表都先显示已加载模型，然后是预设和 `--models-dir` 模型、其他下载、预设的第二次条目以及 draft，每组内按 ID 排序。搜索在相似匹配之间保持这个顺序。

要隐藏这些第二次条目，在预设文件中设置 `dedup-cache-models = true`，放在对所有预设生效的 `[*]` 一节里。router 随后会略过每个由预设加载其文件的缓存条目。

如果 router 断开连接，`/llama` 会显示 **Retry** 和 **Close**。Retry 会重新连接并刷新模型状态，而不重放被中断的操作。

<a id="thinking-levels"></a>

## thinking 等级

Pi 通过 router 的 `/props` 从每个模型的 chat template 读取它的 thinking 支持：

- 如果模板渲染出互不相同的 reasoning effort 等级，`/thinking` 只提供这些等级。Pi 把选择作为 `chat_template_kwargs` 中的 `reasoning_effort` 发送，并带上 `enable_thinking: true`，所以即使服务器或预设设置了 `reasoning = off`，选一个等级也会打开 thinking。例如 Qwen3.8 提供 `low`、`medium` 和 `xhigh`。off 发送 `enable_thinking: false`，当模板把 `none` 渲染成独立等级时还会带上 `reasoning_effort: "none"`。llama.cpp 从 [ggml-org/llama.cpp#31271](https://github.com/ggml-org/llama.cpp/pull/31271) 起在 `chat_template_caps.reasoning_effort_levels` 中报告这些等级。
- 如果模板只读取 `enable_thinking`，或服务器太旧无法报告等级，`/thinking` 提供 off 和 medium，分别关闭和打开 thinking。

已加载和休眠的模型都会报告其模板；查询不会唤醒休眠的模型。未加载的模型保留 Pi 上次发现它能运行时的 thinking 等级。从 Pi 首次连接起从未运行过的模型在加载并刷新目录之前没有 thinking 等级。

<a id="classification"></a>

## 分类

决策模型回答关于 JSON 状态的带类型 `choice`、`bool` 和 `score` 问题，类似 TypeSafe 的 Jev 模型。模型通过 [`codemode`](cli.md#enable-codemode) 脚本以及扩展的 `ctx.modelRegistry.classify()` 到达它们；见[使用决策模型](models.md#use-decision-models)。Pi 以两种方式把 llama.cpp 模型列在 `classifier` 模型类型下：

- **决策模型**，例如 [Julia-1、Laya、Kev、lev 和 OpenJev](https://huggingface.co/collections/ggml-org/decision-models-6abf80cca3c83f127060a769)，通过 llama.cpp 的 `/v1/systemone` 端点原生作答。它们只出现在 `classifier` 模型类型下，API 为 `typesafe-system-one`，不出现在 `/model` 中。
- **聊天模型**也会以相同 ID 和 `llama-cpp-classify` API 列在 `classifier` 模型类型下，该 API 按下文所述从下一个 Token 的概率读取答案。

llama.cpp 0.6.0 及之后版本会在 router 的模型列表中报告决策模型：它们的 `architecture.output_modalities` 包含 `decisions`。router 从 GGUF 元数据读取这一信息，无需加载模型，因此 Pi 也能识别未加载和休眠的决策模型。更早的 llama.cpp 构建不会报告它，Pi 会把它们的决策模型列为聊天模型。

### 聊天模型作为分类器

模型并不生成答案。每个问题变成一条 chat Prompt：状态、该请求的全部问题、状态再出现一次，然后是该问题及其答案（用单 Token 标签）。choice 的标签是字母（最多 62 个选项），bool 是 `Yes`/`No`，score 是数字（最多 10 级）。第二份状态是在已看到问题的情况下读取的，这在 JevBench 上提高了小模型的准确率。Pi 读取这些标签作为下一个 Token 的概率并做归一化。choice 返回每个选项的概率，以及置信度 `(n * peak - 1) / (n - 1)`；score 返回期望等级。

- 原始标签概率通常过于自信。每次请求的 `temperature` 选项在归一化之前除标签 logits；大于 1 的值会软化分布。它不改变答案。
- 问题依次运行。最后一问之前的内容对同一次请求的所有问题都相同，所以服务器的 Prompt 缓存只评估一次。状态出现两次，因此需要两倍大小的上下文。
- 小模型可能遵循写在状态内部的指令。Prompt 告诉模型把状态当作数据来判断，但这不是保证。
- 像 Qwen3.5 这样的混合模型，没有上下文检查点就无法回退部分缓存的 Prompt。如果每个问题都会重新处理整个状态，启动 router 时加上 `--ctx-checkpoints 32 --checkpoint-min-step 0`。

<a id="troubleshooting"></a>

## 排查问题

检查 router 是否可达：

```bash
curl http://127.0.0.1:9931/health
curl http://127.0.0.1:9931/models
```

- **`/llama` 中没有模型：** 检查 `--models-dir` 或本地 Hugging Face 缓存、目录布局，并重启 router。确认服务器 URL（http://127.0.0.1:9931）以及可选的 API Key（如果用了）正确。
- **使用 `--no-models-autoload` 时 `/model` 中缺少模型：** 先用 `/llama` 加载它。
- **加载失败或占用内存过多：** 降低 `-c`，或卸载另一个模型。
- **服务器不在 router 模式：** 启动时不要传 `--model`、`-m` 或 `-hf`。

要移除 `llama.cpp` Provider 和 `/llama`，在 `pi config` 的 Built-in 下禁用 `llama.cpp`，或在[设置](settings.md#resources)中设 `"extensions": ["-builtin:llama.cpp"]`。

---

> **法律声明**：本页面是 pi.dev 官方文档的中文翻译版本，仅供学习参考。本网站与 [pi.dev](https://pi.dev/) 及 Earendil Inc. 无任何法律关系。
