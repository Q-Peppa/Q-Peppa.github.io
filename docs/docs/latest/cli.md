<a id="cli-and-modes-reference"></a>

# 命令行

> 本页面是 [Pi 官方文档](https://pi.dev/docs/latest/cli) 的中文翻译。仅供学习参考。

本页记录 Pi 内置的命令行命令和选项。运行 `pi --help`，或给某个命令加上 `--help`，可以查看你已安装版本的确切接口。顶层帮助还会包含已加载扩展注册的选项。

```sh
pi [options] [--] [@files...] [messages...]
pi install <source> [options]
pi remove <source> [options]
pi uninstall <source> [options]
pi update [target] [options]
pi list
pi config [options]
pi auth login <provider> [--api-key] [--no-browser]
pi auth logout <provider>
pi auth <check|print-api-key|print-bearer-token> [options]
pi mcp <add|remove|list|login|logout> [options]
```

<a id="modes"></a>

## 调用与输出

```sh
pi
pi --print "Summarize this repository"
git diff | pi --print "Review this change"
pi --mode json "Inspect this repository" > events.jsonl
```

当 stdin 和 stdout 都是终端时，Pi 会打开终端 UI，除非 `--print`、`--mode json` 或 `--mode rpc` 选择了其他接口。当任一数据流被重定向且未选择 JSON 或 RPC 模式时，Pi 使用 print 模式。交互、print、JSON、RPC 和 SDK 集成之间的选择见 [CLI 集成](cli-integration.md)。

| 输入       | 行为                                    |
| ---------- | --------------------------------------- |
| `message`  | 提供初始 Prompt                         |
| `@path`    | 在第一个 Prompt 中包含文本文件或图片    |
| 管道 stdin | 把其内容前置到第一个 Prompt             |
| `--`       | 停止选项解析，使 Prompt 可以以 `-` 开头 |

Pi 从当前工作目录解析 `@path`。工作目录还控制项目配置、资源发现和会话分组。

`--print` 控制 Pi 是否运行一次后退出。`--mode` 选择输出接口。当 stdin 和 stdout 都是终端时，`--mode text` 不强制一次性执行；要这种行为请使用 `--print`。

| 选项                        | 行为                                                          |
| --------------------------- | ------------------------------------------------------------- |
| `-p`、`--print`             | 运行指定的 Prompt，把最终 assistant 文本写到 stdout，然后退出 |
| `--mode text`               | 选择文本输出；当 stdin 和 stdout 都是终端时仍打开终端 UI      |
| `--mode json`               | 运行指定的 Prompt，把 JSONL 事件写到 stdout，然后退出         |
| `--mode rpc`                | 从 stdin 读取 JSONL 命令，并把响应和事件写到 stdout，直到关闭 |
| `--export <input> [output]` | 把会话文件导出为 HTML 后退出；省略 `output` 时推导目标路径    |

RPC 模式拒绝 `@file` 参数。JSON 和 RPC 模式把 stdout 保留给协议记录。见 [JSON 事件流](json.md)和 [RPC 协议](rpc.md)。

<a id="model-options"></a>

<a id="models"></a>

## 模型

```sh
pi --model sonnet:high
```

模型选择见[选择模型](models.md)，凭证见 [Providers](providers.md)。

- `--provider <name>`<br>
  把 `--model` 的查找限制在一个 Provider 内。它需要 `--model`。
- `--model <pattern>`<br>
  通过精确 ID 或模糊的 ID/名称匹配选择。它接受 `provider/id` 和可选的 `:<thinking>` 后缀。如果有多个 Provider 匹配，Pi 优先选择有凭证的那个，否则会要求指定 `--provider`。
- `--api-key <key>`<br>
  使用非持久的 API Key 覆盖。它需要通过 `--model` 或 `--models` 选择一个模型。它不会在提供同一模型的多个 Provider 之间做选择。
- `--thinking <level>`<br>
  设置 `off`、`minimal`、`low`、`medium`、`high`、`xhigh` 或 `max`。它覆盖 `--model` 的后缀，并会被限制到模型的能力范围内。
- `--models <patterns>`<br>
  为启动和循环设置逗号分隔的范围。它接受精确 ID、模糊匹配、大小写不敏感的 glob 和可选的 `:<thinking>` 后缀。由多个 Provider 提供的模型会为每个 Provider 各添加一个，并给出警告。
- `--list-models [search]`<br>
  列出可用模型，可选地按模糊搜索过滤，然后退出。

<a id="session-options"></a>

## 会话

```sh
pi --continue
```

恢复、fork、命名和存储会话见[会话与上下文](sessions.md)。

- `-c`、`--continue`<br>
  继续当前目录最近的会话。
- `-r`、`--resume`<br>
  打开会话选择器，并在所选会话的工作目录中恢复它。按 Tab 可以包含其他目录的会话。
- `--session <path|id>`<br>
  按文件路径或完整/部分 ID 打开会话，并在其工作目录中恢复。如果该 ID 只匹配其他目录下存储的会话，Pi 会提议把它 fork 到当前目录，而不是直接打开。
- `--session-id <id>`<br>
  打开当前目录中已有的该 ID 会话，否则创建它。ID 接受字母、数字、`.`、`_` 和 `-`。
- `--fork <path|id>`<br>
  按文件路径或完整/部分 ID 选择会话，并 fork 成当前目录中的新会话。
- `--session-dir <dir>`<br>
  覆盖存储和查找位置。它的优先级高于 `PI_CODING_AGENT_SESSION_DIR` 和 `sessionDir` 设置。
- `--agent-dir <dir>`<br>
  把 `<dir>` 用作配置目录（设置、认证、模型、资源和默认会话存储），而不是 `~/.pi/agent`。它的优先级高于 `PI_CODING_AGENT_DIR`，并会传给 Pi 启动的进程。也适用于子命令，例如 `pi --agent-dir <dir> install <source>`。
- `--no-session`<br>
  使用不持久化的内存会话。
- `-n`、`--name <name>`<br>
  设置会话显示名。

约束：

- 会话 ID 必须由字母或数字开头和结尾。
- `--fork` 不能与 `--session`、`--continue`、`--resume` 或 `--no-session` 组合。
- `--session-id` 不能与 `--session`、`--continue` 或 `--resume` 组合。与 `--fork` 组合可以用它选择新的 ID。

<a id="tool-options"></a>
<a id="tools"></a>

## 工具

```sh
pi --tools read,grep,find,ls --print "Review this project"
```

配置默认工具选择见[设置](settings.md#tools)。

- `-t`、`--tools <list>`<br>
  用逗号分隔的内置、扩展或自定义工具允许列表替换默认选择。条目是工具名或模式，其中 `*` 匹配任意字符。除非某个条目以 `mcp__` 开头，否则保留 MCP 工具（见 [MCP 工具](#mcp-tools)）。只含 `+name` 和 `-name` 的列表不是允许列表；它会改动默认选择。
- `-xt`、`--exclude-tools <list>`<br>
  在所有其他选择选项之后禁用逗号分隔的工具名或模式，包括 MCP 工具。
- `-nbt`、`--no-builtin-tools`<br>
  禁用默认内置工具，同时保留扩展和自定义工具。
- `-nt`、`--no-tools`<br>
  启动时禁用所有内置、扩展、自定义和 MCP 工具。

默认启用的工具是 `read`、`bash`、`edit` 和 `write`，除非 `defaultTools` 改变了它们。用普通名称时，`--tools` 会替换整个选择，所以要写出你想要的每个工具。与 `defaultTools` 一样，它也接受只含 `+name` 和 `-name` 的列表，这会从默认选择中添加或移除工具：`pi --tools +codemode,-write` 保留其他默认工具、启用 `codemode` 并禁用 `write`。这些条目只接受精确的工具名，不接受 `*` 模式；要按模式禁用工具，用 `--exclude-tools`。普通名称和 `+name`/`-name` 条目不能混用。`/reload` 会启用新加入 `defaultTools` 的工具，但用 `-name` 移除的工具会保持移除。

<a id="mcp-tools"></a>

`--tools` 选择声明给模型的工具。它不移除 MCP 工具，后者的可及范围由它们的 [exposure](mcp.md#control-tool-exposure) 决定：`pi --tools read,codemode` 会保留所有可从 codemode 脚本调用的 MCP 工具。没有任何条目点名或匹配的 MCP 工具永远不会被直接声明，无论它的 exposure 是什么；只有 `tool_search`（如果列出）能加载它。一旦某个条目以 `mcp__` 开头，`--tools` 也会过滤 MCP 工具，因此下面只保留 `radius` 服务器的工具：

```sh
pi --tools read,bash,codemode,'mcp__radius__*'
```

MCP 资源工具（`list_mcp_resources`、`list_mcp_resource_templates`、`read_mcp_resource`）算作 MCP 工具。要移除 MCP 工具，用 `--exclude-tools 'mcp__*'` 或 [`--no-mcp`](#resource-options)。

| 内置工具     | 作用                              |
| ------------ | --------------------------------- |
| `read`       | 读取文本文件和受支持的图片        |
| `bash`       | 运行 Shell 命令                   |
| `powershell` | 在 Windows 上运行 PowerShell 命令 |
| `edit`       | 对已有文件应用精确的文本替换      |
| `write`      | 创建或覆盖文件                    |
| `grep`       | 搜索文件内容                      |
| `find`       | 用 glob 模式查找路径              |
| `ls`         | 列出目录内容                      |

内置扩展再提供两个工具。它们默认关闭；MCP 扩展在 MCP 服务器需要它们时会打开（见 [MCP](mcp.md#control-tool-exposure)）。要自己启用，在 `--tools` 或 `defaultTools` 中写出它们。

| 内置扩展      | 作用                                                                                                   |
| ------------- | ------------------------------------------------------------------------------------------------------ |
| `codemode`    | 运行调用其他工具的 JavaScript，例如用 `Promise.allSettled` 并行调用；只有脚本的输出会到达模型          |
| `tool_search` | 搜索未向模型声明的工具（`codemode` 和 `deferred` exposure，例如 MCP 工具），并把匹配项声明给下一次调用 |

<a id="enable-codemode"></a>

### 启用 codemode

要为每个会话打开 `codemode`，把它加到 `~/.pi/agent/settings.json` 或项目 `.pi/settings.json` 的默认工具中：

```json
{
  "defaultTools": ["+codemode"]
}
```

这会保留 `read`、`bash`、`edit` 和 `write`，并加上 `codemode`。单次调用可用 `--tools` 加上它：

```sh
pi --tools +codemode
```

没有 MCP 时，codemode 仍然有用：脚本可以并行运行多个 tool call、在输出到达模型前过滤大量输出，通过 `models.classify()` 调用 TypeSafe 的 Jev 等决策模型（见[使用决策模型](models.md#use-decision-models)），并通过 `models.generateImages()` 生成图片（见[图片模型](models.md#use-image-models)）。

<a id="how-codemode-works"></a>

### codemode 如何工作

脚本在 QuickJS 沙箱中运行，通过 `tools.<name>(args)` 到达其他工具。[Codemode](codemode.md) 描述脚本 API、工具如何列出和查找、`store()` 和 `models` 全局变量，以及限制。

### 工具搜索

`tool_search` 默认关闭；用 `"defaultTools": ["+tool_search"]` 或 `--tools` 启用。它用与 `searchTools()` 相同的排序，覆盖尚未声明的工具，并把匹配项声明给下一次模型调用。已加载的工具像其他工具变更一样记入会话，因此在该分支上保持声明。

<a id="resource-options"></a>

## 资源

```sh
pi --extension ./review.ts
```

约定目录和项目信任见[配置](configuration.md)，已配置的路径见[设置](settings.md#resources)，包来源见 [Pi 包](packages.md)。

- `-e`、`--extension <path>`<br>
  加载一个扩展文件或目录，或内置扩展（例如 `builtin:mcp`），可重复。
- `-ne`、`--no-extensions`<br>
  禁用已发现、已配置和内置的扩展。显式的 `-e` 路径仍会加载，所以 `pi -ne -e builtin:mcp` 只保留内置 MCP 支持。
- `--no-mcp`<br>
  为本次运行禁用内置 MCP 支持：不连接任何服务器，没有 MCP 工具，也没有 `/mcp`。它不影响替代内置 MCP 支持的扩展。
- `--skill <path>`<br>
  加载一个 Skill 文件或目录，可重复。
- `-ns`、`--no-skills`<br>
  禁用已发现和已配置的 Skill。显式的 `--skill` 路径仍会加载。
- `--prompt-template <path>`<br>
  加载一个 Prompt 模板文件或目录，可重复。
- `-np`、`--no-prompt-templates`<br>
  禁用已发现和已配置的模板。显式的 `--prompt-template` 路径仍会加载。
- `--theme <path>`<br>
  加载一个主题文件或目录，可重复。
- `--use-theme <name[/name]>`<br>
  为本次运行选择初始交互主题。
- `--no-themes`<br>
  禁用已发现和已配置的主题。显式的 `--theme` 路径仍会加载。
- `-nc`、`--no-context-files`<br>
  禁用 `AGENTS.md` 和 `CLAUDE.md` 的发现。

资源路径只作用于当前进程。相对路径从当前工作目录解析。

<a id="prompt-and-display-options"></a>

## Prompt 与进程

```sh
pi --append-system-prompt ./instructions.md
```

已保存的配置见[配置](configuration.md)，项目信任见[安全](security.md#understand-project-trust)，进程控制见[环境变量](environment-variables.md)。

- `--system-prompt <text|path>`<br>
  用文本或已有文件的内容替换默认系统提示。
- `--append-system-prompt <text|path>`<br>
  把文本或已有文件追加到系统提示，可重复。
- `--tui-mode <mode>`<br>
  使用 `fullscreen`（默认）或 `regular` 终端模式。
- `--verbose`<br>
  显示详细的交互式启动信息，覆盖 `quietStartup`。
- `-a`、`--approve`<br>
  为本进程信任项目本地配置和资源。
- `-na`、`--no-approve`<br>
  为本进程忽略受信任门控的项目本地配置和资源。
- `--offline`<br>
  禁用自动网络活动，包括模型目录刷新。等价于 `PI_OFFLINE=1`。
- `-h`、`--help`<br>
  显示帮助（包括已加载扩展注册的标志），然后退出。
- `-v`、`--version`<br>
  显示 Pi 版本，然后退出。

扩展可以注册额外的长格式选项。未知的短选项会被拒绝。

## 包命令

```sh
pi install npm:@scope/package
```

来源格式、过滤、安装和项目作用域见 [Pi 包](packages.md)。

### 常见任务

| 任务               | 命令                  |
| ------------------ | --------------------- |
| 安装包             | `pi install <source>` |
| 列出已配置的包     | `pi list`             |
| 移除包及其设置条目 | `pi remove <source>`  |
| 配置加载哪些包资源 | `pi config`           |

给 `install`、`remove`、`uninstall` 或 `config` 加上 `--local` 或 `-l`，可以使用项目设置而不是全局设置。

<a id="update-pi-or-packages"></a>

### 更新 Pi 或包

不带目标运行 `pi update` 会更新 Pi 自身。

| 任务                     | 命令                     |
| ------------------------ | ------------------------ |
| 更新 Pi                  | `pi update`              |
| 更新所有已安装的包       | `pi update --extensions` |
| 更新一个已安装的包       | `pi update <source>`     |
| 刷新模型目录             | `pi update --models`     |
| 更新 Pi 和所有已安装的包 | `pi update --all`        |

当所选的更新包含 Pi 时，加上 `--force` 可以重新安装 Pi。

`pi update` 无法更新由其他包管理器提供的 Pi（例如 Nix）。请用该包管理器更新 Pi，例如 `nix profile upgrade pi`。包和模型目录更新仍然可用。

<a id="custom-update-command"></a>

#### 自定义更新命令

如果 Pi 由包装脚本或其他包管理器提供，设置 `PI_SELF_UPDATE_COMMAND`，让 `pi update` 运行它的更新命令：

```sh
export PI_SELF_UPDATE_COMMAND="mise use -g npm:{packageName}@{version}"
```

只有 pi.dev 有更新的发布时，`pi update` 才会运行它，并把 `{packageName}`、`{version}` 和 `{installSpec}`（`{packageName}@{version}`）替换为该发布的值。值按空格拆分。参数含空格时，改用 `~/.pi/agent/settings.json` 里的 `selfUpdateCommand` 设置，它是 argv 数组，例如 `["nix", "profile", "upgrade", "pi"]`。

### 别名和命令选项

- `pi uninstall <source>` 是 `pi remove <source>` 的别名。
- `pi update --self`、`pi update self` 和 `pi update pi` 是 `pi update` 的别名。
- `pi update --extension <source>` 是 `pi update <source>` 的别名。
- `-a`、`--approve` 为一个命令信任项目本地文件。`-na`、`--no-approve` 忽略受信任门控的项目本地文件。
- 给命令追加 `-h` 或 `--help` 可以查看它的确切用法和选项约束。

<a id="credential-commands"></a>

## 凭证命令

`pi auth login <provider>` 在终端登录某个 Provider 后退出，不启动会话。它用账号登录并打开浏览器，和 `/login <provider>` 一样。没有账号登录的 Provider 会要求 API Key。登录 Radius 时，如果还没有全局服务器使用该登录，还会把 Radius MCP 服务器加到 `~/.pi/agent/mcp.json`。它需要交互式终端。

| 选项           | 说明                                                                                                            |
| -------------- | --------------------------------------------------------------------------------------------------------------- |
| `--api-key`    | 保存 API Key，而不是用账号登录；读取 Key 时不回显                                                               |
| `--no-browser` | 不打开浏览器；使用 Provider 的其他登录方式，例如设备码，适合 SSH。有多种方式时会询问。不能与 `--api-key` 一起用 |

`pi auth logout <provider>` 移除 `pi auth login` 或 `/login` 保存的凭证，和 `/logout` 一样。环境变量和 `models.json` 配置不变。没有已保存凭证时以状态 `0` 退出，所以可以重复执行。

```sh
pi auth login radius
pi auth logout radius
pi auth check --provider openai --json
```

其他认证命令需要 `--provider <provider>` 或 `--model <model>`。受支持的方式见 [Providers](providers.md)。

| 命令                         | 说明                                                                    |
| ---------------------------- | ----------------------------------------------------------------------- |
| `pi auth check`              | 输出 `ready`、`not_ready` 或 `invalid`；分别以状态 `0`、`1` 或 `2` 退出 |
| `pi auth print-api-key`      | 输出解析出的 API Key                                                    |
| `pi auth print-bearer-token` | 输出解析出的 OAuth bearer token                                         |

| 选项                      | 适用于               | 说明                                                        |
| ------------------------- | -------------------- | ----------------------------------------------------------- |
| `--provider <provider>`   | 全部                 | 为某个 Provider 解析凭证                                    |
| `--model <model>`         | 全部                 | 从模型解析凭证；可以与 `--provider` 组合                    |
| `--json`                  | `auth check`         | 把结构化结果写成 JSON                                       |
| `--credentials`           | `auth check`         | 就绪时输出解析出的凭证                                      |
| `--no-refresh`            | `auth check`         | 不刷新已过期的 OAuth 凭证；默认会刷新                       |
| `--min-expiry <duration>` | `print-bearer-token` | 要求 Token 剩余有效期，使用 `ms`、`s`、`m` 或 `h`，如 `30m` |

输出凭证的命令会把 secret 写到 stdout。

<a id="mcp-commands"></a>

## MCP 命令

这些命令在会话之外工作，因此 agent 可以通过 `bash` 运行它们。见 [MCP 服务器](mcp.md)。

| 命令                                                   | 说明                                                                                                                                                                                                                                                                                                         |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `pi mcp add <server> [options] -- <command> [args...]` | 在 `mcp.json` 中添加或替换 stdio 服务器；`--env KEY=VALUE`（可重复）和 `--cwd <dir>` 设置环境和工作目录。命令之后的参数会传给它                                                                                                                                                                              |
| `pi mcp add <server> [options] --url <url>`            | 添加或替换 streamable HTTP 服务器；`--header KEY=VALUE`（可重复）、`--bearer-token-env-var <NAME>`（发送 `Authorization: Bearer ${NAME}`）、`--oauth-client-id`、`--oauth-client-secret`、`--oauth-callback-port`、`--oauth-client-name` 和 `--oauth-client-registration`（`auto`、`cimd` 或 `dcr`）配置认证 |
| `pi mcp remove <server>`                               | 从 `mcp.json` 移除服务器；已存储的 OAuth 凭证会保留                                                                                                                                                                                                                                                          |
| `pi mcp list [--json]`                                 | 连接每个已启用的服务器并打印状态、工具和错误；配置条目无效或已启用服务器未连接时以 `1` 退出                                                                                                                                                                                                                  |
| `pi mcp login <server> [-l] [--timeout <seconds>]`     | 登录 OAuth 服务器：打开授权页并等待浏览器；终端也可以接受粘贴的重定向 URL。`--timeout` 限制整个登录过程，包括对授权服务器的请求（默认 300 秒）。`-l` 要求服务器定义在项目的 `.pi/mcp.json` 中                                                                                                                |
| `pi mcp logout <server> [-l]`                          | 删除服务器已存储的 OAuth 凭证                                                                                                                                                                                                                                                                                |

`add` 和 `remove` 修改 `~/.pi/agent/mcp.json`，加上 `--local`（`-l`）则修改当前目录的 `.pi/mcp.json`。`add` 还接受 `--exposure <mode>`（见 [控制工具暴露](mcp.md#control-tool-exposure)）和 `--description <text>`，并且不会连接；运行 `pi mcp list` 检查服务器。

项目 `.pi/mcp.json` 文件只对已经受信任的项目读取。

---

> **法律声明**：本页面是 pi.dev 官方文档的中文翻译版本，仅供学习参考。本网站与 [pi.dev](https://pi.dev/) 及 Earendil Inc. 无任何法律关系。
