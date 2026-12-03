# 配置终端

> 本页面是 [Pi 官方文档](https://pi.dev/docs/latest/terminal-setup) 的中文翻译。仅供学习参考。

大多数现代终端无需额外设置就能配合 Pi 工作。当修饰键、滚动、链接、图片、颜色或输入法（IME）候选框位置表现不符合预期时，请使用本页。

Pi 使用扩展键协议，让终端能把 `Shift+Enter`、`Alt+Enter` 这类组合与普通的 `Enter` 区分开。终端代理、多路复用器和 IDE 内置终端可能改变或丢弃这些信息。

## 排查问题

| 症状                                                                                 | 从这里开始                                                                            |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| `Shift+Enter` 变为提交而不是插入换行                                                 | 下面你所用终端的小节；tmux 请见[在 tmux 中运行 Pi](tmux.md)                           |
| `Alt+Enter` 不排队 follow-up                                                         | [WezTerm](#wezterm)、[Alacritty](#alacritty) 或 [Windows Terminal](#windows-terminal) |
| 全屏滚动异常缓慢                                                                     | [iTerm2](#iterm2)                                                                     |
| 链接可点但没有悬停预览                                                               | [Ghostty](#ghostty)                                                                   |
| 未检测到内联图片或颜色                                                               | [覆盖检测到的能力](#override-detected-capabilities)                                   |
| IME 候选框出现在错误位置                                                             | [WezTerm](#wezterm) 或 [IntelliJ IDEA](#intellij-idea-integrated-terminal)            |
| 修饰键只在 tmux 内失效                                                               | [在 tmux 中运行 Pi](tmux.md)                                                          |
| Pi 退出后，移动鼠标或打字会把 `[<35;12;5M` 或 `[;;;129:3u` 这类文本打进 shell 提示符 | [Pi 被杀死后恢复终端](#recover-the-terminal-after-pi-was-killed)                      |

用 `/hotkeys` 查看 Pi 当前生效的快捷键。修改它们见[快捷键](keybindings.md)。

## Kitty

Kitty 无需额外配置就支持所需的键盘协议。

## iTerm2

常规终端模式无需额外配置即可工作。

### 修复全屏滚动缓慢

在全屏模式下，视口由 Pi 接管，因此 iTerm2 发送的是鼠标滚轮事件，而不是滚动终端原生历史。快速触控板手势因此每次大约只能移动一行。

要改变这种行为：

1. 打开 **iTerm2 > Settings > Advanced**。
2. 搜索 **Trackpad scrolls fast?**。
3. 把它设为 **No**。

这是 iTerm2 的全局设置，也可能改变原生触控板滚动。底层行为记录在 [iTerm2 issue 9619](https://gitlab.com/gnachman/iterm2/-/work_items/9619)。

## Apple Terminal

可用时 Pi 会启用增强键报告。如果 Terminal.app 对 `Shift+Enter` 仍然发送普通的 Return 或 `ESC` + Return，Pi 会使用本地 macOS 修饰键回退，并把它当作 `Shift+Enter`。未按住 Shift 的 `ESC` + Return 仍是 `Alt+Enter`。

该回退仅在 Pi 与 Terminal.app 运行在同一台 Mac 上时有效。Pi 通过 SSH 运行在另一台机器上时，它无法读取本地修饰键状态。

## Ghostty

如果 `Alt+Backspace` 不工作，把下面的映射加入 Ghostty 配置：

```text
keybind = alt+backspace=text:\x1b\x7f
```

配置文件在 macOS 上是 `~/Library/Application Support/com.mitchellh.ghostty/config`，在 Linux 上是 `~/.config/ghostty/config`。

旧的 Claude Code 配置里可能包含：

```text
keybind = shift+enter=text:\n
```

这会发送一个原始换行符，Pi 无法把它与 `Ctrl+J` 区分开。如果添加该映射只是因为旧的 Claude Code 安装，请删除它。Pi 已经把 `Ctrl+J` 绑定为换行替代键，所以该映射可能看起来有效，实际上却阻止 Pi 和 tmux 收到真正的 `Shift+Enter` 事件。

### 在全屏模式下打开链接

链接在全屏模式下仍可点击，但 Pi 接管鼠标输入时，Ghostty 不会显示它平常的悬停下划线或 URL 预览。在 macOS 上按住 `Shift+Command`，在 Linux 上按住 `Shift+Ctrl`，即可使用 Ghostty 原生的链接处理。

## WezTerm

WezTerm 通常通过 xterm 扩展键报告 `Shift+Enter`。要显式启用 Kitty 键盘协议，请创建 `~/.wezterm.lua`：

```lua
local wezterm = require 'wezterm'
local config = wezterm.config_builder()
config.enable_kitty_keyboard = true
return config
```

### 在 macOS 上转发 Alt+Enter

在 macOS 上 WezTerm 默认把 `Option+Enter` 绑定到全屏。要把它用于 Pi 的 follow-up 队列，请把下面的条目加入你的 `config.keys` 表：

```lua
{
  key = 'Enter',
  mods = 'ALT',
  action = wezterm.action.SendString('\x1b[13;3u'),
}
```

完整的最小配置是：

```lua
local wezterm = require 'wezterm'
local config = wezterm.config_builder()
config.keys = {
  {
    key = 'Enter',
    mods = 'ALT',
    action = wezterm.action.SendString('\x1b[13;3u'),
  },
}
return config
```

### 在 WSL 中定位 IME 候选框

如果 CJK 输入法候选框在 WSL 中不跟随 Pi 的文本光标，请显示硬件光标：

```bash
export PI_HARDWARE_CURSOR=1
pi
```

也可以在 Pi 设置中把 `showHardwareCursor` 设为 `true`。

## Alacritty

Alacritty 通常能报告 `Shift+Enter`。在 macOS 上，`Option+Enter` 可能以普通 `Enter` 到达。把下面的内容加入 `~/.config/alacritty/alacritty.toml`，把它转发给 Pi：

```toml
[[keyboard.bindings]]
key = "Enter"
mods = "Alt"
chars = "\u001b[13;3u"
```

修改文件后重启 Alacritty。

## VS Code 内置终端

VS Code 1.109.5 及更新版本默认在内置终端中启用 Kitty 键盘协议。

对于更旧的版本，把 `Shift+Enter` 终端绑定加入 `keybindings.json`：

```json
{
  "key": "shift+enter",
  "command": "workbench.action.terminal.sendSequence",
  "args": { "text": "\u001b[13;2u" },
  "when": "terminalFocus"
}
```

用户的 `keybindings.json` 文件通常位于：

- macOS：`~/Library/Application Support/Code/User/keybindings.json`
- Linux：`~/.config/Code/User/keybindings.json`
- Windows：`%APPDATA%\\Code\\User\\keybindings.json`

## Zed 内置终端

把这些绑定加入 Zed 的 `keymap.json`：

```json
{
  "context": "Terminal",
  "bindings": {
    "shift-enter": ["terminal::SendText", "\u001b[13;2u"],
    "ctrl--": ["terminal::SendText", "\u001b[45;5u"],
    "ctrl-alt-]": ["terminal::SendText", "\u001b[93;7u"]
  }
}
```

## Windows Terminal

Windows Terminal 使用 Pi 在 Windows 和 WSL 上的默认快捷键。完整列表见[快捷键](keybindings.md)。

### 转发 Shift+Enter

Pi 在 Windows 上原生运行时，会检查本地 Shift 键状态。按住 Shift 时，普通 Return 或 `ESC` + Return 会被当作 `Shift+Enter`。这一回退在 WSL 或 SSH 中无效。如果 `Shift+Enter` 仍然提交，就显式转发它。

用 `Ctrl+Shift+,` 或 **Settings > Open JSON file** 打开 Windows Terminal 的 `settings.json`。把下面的对象加入它的 `actions` 数组：

```json
{
  "command": { "action": "sendInput", "input": "\u001b[13;2u" },
  "keys": "shift+enter"
}
```

完全关闭并重新打开 Windows Terminal，然后验证 `Shift+Enter` 在 Pi 中插入新行。

### 用 Alt+Enter 处理 follow-up

Windows Terminal 默认把 `Alt+Enter` 绑定到全屏。因此 Pi 在 Windows 和 WSL 上使用 `Ctrl+Q` 处理 follow-up。

要改用 `Alt+Enter`，请配置 Windows Terminal 转发该键，并在 Pi 的 `keybindings.json` 中把 `app.message.followUp` 绑定到 `alt+enter`。见[快捷键](keybindings.md#assign-keybindings)。

## xfce4-terminal 和 Terminator

这些终端无法可靠地区分带修饰键的 Enter 和普通 `Enter`。因此 `Ctrl+Enter`、`Shift+Enter` 等自定义绑定可能不工作。

需要这些快捷键时，请使用支持现代扩展键的终端，例如 Kitty、Ghostty、WezTerm、iTerm2、Windows Terminal，或兼容的 Alacritty 构建。

## IntelliJ IDEA 内置终端

IntelliJ IDEA 的内置终端无法可靠地区分 `Shift+Enter` 和普通 `Enter`。请用 `Ctrl+J` 换行，或在支持现代扩展键的终端中运行 Pi。

如果 IME 候选框不跟随文本光标，请显示硬件光标：

```bash
export PI_HARDWARE_CURSOR=1
pi
```

## 覆盖检测到的能力

Pi 会自动检测 OSC 8 超链接、内联图片协议和 truecolor 支持。终端代理或多路复用器可能让该检测不准确。

| 能力      | 环境变量                                      | 设置                                                |
| --------- | --------------------------------------------- | --------------------------------------------------- |
| 超链接    | `PI_HYPERLINKS=1\|0\|auto`                    | `terminal.hyperlinks: true\|false\|"auto"`          |
| 内联图片  | `PI_IMAGE_PROTOCOL=kitty\|iterm2\|none\|auto` | `terminal.images: "kitty"\|"iterm2"\|false\|"auto"` |
| Truecolor | `PI_TRUE_COLOR=1\|0\|auto`                    | `terminal.trueColor: true\|false\|"auto"`           |

设置优先于环境变量。未设置的值或 `auto` 保留自动检测。

GNU screen 只有在 `~/.screenrc` 中设置 `truecolor on`（screen 4.7 或更新）时才转发 truecolor，因此当 `TERM` 以 `screen` 开头时 Pi 使用 256 色。如果已经开启，设置 `PI_TRUE_COLOR=1`。

只强制启用整条终端链路都支持的能力。不受支持的转义序列会破坏渲染。规范的取值定义见[环境变量](environment-variables.md#pi-process-configuration)和[设置](settings.md)。

<a id="recover-the-terminal-after-pi-was-killed"></a>

## Pi 被杀死后恢复终端

Pi 运行时会打开按键、鼠标和粘贴报告，全屏模式还会打开备用屏幕。退出时会关掉它们。如果 Pi 被杀死（`kill -9`、任务管理器、内存不足），它们会保持开启，shell 会把这些报告打进提示符。

真正的修复是找出什么在杀 Pi 并停掉它。在终端里查找 `JavaScript heap out of memory`，或结束该进程的脚本或 IDE，并把找到的情况[开一个 issue](https://github.com/earendil-works/pi/issues)。

要复位终端，在受影响的窗格里运行下面的命令。再启动并退出一次 Pi 不够。

bash 或 zsh：

```bash
printf '\e[<16u\e[=0;1u\e[>4;0m\e[?2004;1000;1002;1003;1004;1006l\e[?7;25h'
```

PowerShell：

```powershell
$e = [char]27; [Console]::Write("$e[<16u$e[=0;1u$e[>4;0m$e[?2004;1000;1002;1003;1004;1006l$e[?7;25h")
```

如果提示符仍显示 Pi 的最后一屏，再运行 `printf '\e[?1049l'` 或 `[Console]::Write("$([char]27)[?1049l")`。只在这种情况下运行：否则会扰乱 shell 的行编辑器。

如果在该窗格里无法输入，在另一个标签页启动 Pi 并告诉它："Reset my other terminal tab with the reset sequence from Pi's terminal-setup docs." 然后在修好的标签页按 `Ctrl+C` 清掉这一行。

<a id="program-status"></a>

## 程序状态

Pi 用[程序状态协议（OSC 7501）](https://www.superlogical.com/rex/docs/build/program-status)报告自己的状态，因此终端和 agent 仪表盘可以显示它是在工作中、在等你、已完成还是失败：

| 状态      | 何时                                               |
| --------- | -------------------------------------------------- |
| `working` | 一次 agent 运行或压缩正在进行。消息是会话名。      |
| `blocked` | 某个扩展对话框或登录在等你。消息是对话框标题。     |
| `done`    | 一次运行完成。消息是会话名。                       |
| `error`   | 一次运行以不再重试的错误结束。消息是错误的第一行。 |
| `idle`    | Pi 已启动，或者你取消了运行。                      |

报告从不包含 Prompt 或模型输出。Pi 只在终端回应协议的支持查询后才发送它们；tmux 和 screen 不会转发它们。设置 `PI_PROGRAM_STATUS=1` 可跳过询问直接发送报告，设置 `PI_PROGRAM_STATUS=0` 可关闭它们。

<a id="program-resume"></a>

## 程序恢复

Pi 用 [Program Resume Protocol (OSC 7577)](https://www.superlogical.com/rex/docs/build/program-resume) 告诉终端在终端重启后如何把会话带回来。支持它的终端会在环境中设置 `OSC7577_TOKEN`；只有设置了它，Pi 才会报告。

这条命令包含恢复会话所需的一切，因为终端运行它时没有 Pi 的环境：会话 ID（从会话目录外部打开的会话则是文件路径），文件夹不是默认值时的 `--agent-dir` 和 `--session-dir`，以及 Pi 启动时按输入原样带上的限制和资源标志（工具、扩展、Skill、Prompt 模板、主题、上下文文件、系统 Prompt、项目信任、`--models`）。例如 `pi --session <id> -t read,grep`。终端在会话目录中运行它。其他标志会省略，因为会话自己保留模型、thinking 级别和名称。退出时 Pi 打印的命令与此相同，但不重复这些标志。

启动、恢复或 fork 会话时，以及新会话有了第一条消息之后，Pi 会更新这条命令。新会话还没有消息时、退出时（`Ctrl+D`、按两次 `Ctrl+C`、`/quit`），以及 Pi 带着标志启动后你打开另一个目录的会话时（标志里的相对路径会指向别处），Pi 会移除这条命令。终端关闭或重启并结束 Pi 时，Pi 会把命令留在原地，以便终端恢复它。

终端只在有规则信任一条命令时才恢复它。带 `flags` 表的 Rex 规则对 Pi 还不起作用（Node 会改写 Rex 用来核对它们的命令行），所以你用到的每一种标志组合都要加一条规则，标志顺序与你输入的一致。在 Rex 的 `init.lua` 中：

```lua
-- One rule per command: the words after `pi`, as Pi reports them.
local function trust_pi(name, ...)
	rex.set("resume.trust.pi_" .. name, { command = { "pi", ... } })
end

local id = rex.match.uuid
trust_pi("plain", "--session", id)
trust_pi("readonly", "--session", id, "-t", "read,grep,find,ls")
trust_pi("readonly_noext", "--session", id, "-t", "read,grep,find,ls", "--no-extensions")
-- A separate profile set with PI_CODING_AGENT_DIR and PI_CODING_AGENT_SESSION_DIR: absolute paths, before --session
trust_pi("work", "--agent-dir", "/home/you/.pi/work/agent", "--session-dir", "/home/you/.pi/work/agent/sessions", "--session", id)
```

以没有任何规则列出的组合启动的 Pi，会回到普通 shell，而不是丢掉标志后恢复。

Pi 在启动时从自己的环境中移除 `OSC7577_TOKEN`，因此它启动的 shell、编辑器和扩展进程不能替换它的命令，也不能注册自己的命令。是否恢复、何时恢复由终端决定。

---

> **法律声明**：本页面是 pi.dev 官方文档的中文翻译版本，仅供学习参考。本网站与 [pi.dev](https://pi.dev/) 及 Earendil Inc. 无任何法律关系。
