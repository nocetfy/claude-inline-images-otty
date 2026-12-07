# claude-inline-images-otty

**简体中文** | [English](README.en.md)

Claude Code 插件（mod）：在终端里直接显示图片。它是 [Mechazawa/claude-inline-images](https://github.com/Mechazawa/claude-inline-images) 1.3.0 的分支，在 [Otty](https://otty.sh) 里也用 kitty 图形协议显示原图。

插件给 Claude 一个 `show_image` 工具。让 Claude 给你看一张图片时，它用这个工具把文件画在对话记录里。图片不会进入 Claude 的上下文；Claude 自己要看图片时用 `Read`。

插件还会把你粘贴到输入框的图片画在你的消息下面，把 Claude 用 `Read` 打开的图片画在 Read 那一行下面。

![Ghostty 里的 Claude Code，用 show_image 显示一张 JPEG](docs/screenshot.png)

iTerm2 里 Claude Code 不画真正的图片，插件改用彩色半块字符来画，每个字符格两个像素。

![iTerm2 里的 Claude Code，同一张图画成半块字符](docs/screenshot-iterm2.png)

## 和原版的区别

原版只在 Ghostty、kitty 和 Orca 里画真正的图片，其他终端一律画半块字符。Otty 支持 kitty 图形协议，也只能看到半块字符。

Otty 对 Claude Code 的版本查询（XTVERSION）回答 `otty(<版本号>)`，Claude Code 不认它是支持 kitty 图形的终端，所以只有设置了 `CLAUDE_CODE_FORCE_TERMINAL_IMAGES` 时，Claude Code 才在 Otty 里画图片。这个分支在 Otty 里、设置了这个变量、并且不在 tmux 里也不是经 ssh 连接时，直接用 kitty 图形协议画图片文件。在其他终端里和原版完全一样。

另外加了 `showToolLine` 设置，可以去掉 Claude Code 在每张 `show_image` 图片上面写的那一行，见 [show_image 那一行](#show_image-那一行)。

## 安装

在终端里的 Claude Code 会话中输入：

```
/plugin install inline-images --marketplace nocetfy/claude-inline-images-otty
```

回答 `y` 添加 marketplace，再选一个作用范围。从下一次提问起就能用这个工具。

也可以在 shell 里装：

```bash
claude plugin marketplace add nocetfy/claude-inline-images-otty
claude plugin install inline-images@claude-inline-images-otty
```

装过原版的先卸载它。两份插件都叫 `inline-images`，Claude 会有两个 `show_image` 工具，每张图也会画两遍：

```bash
claude plugin uninstall inline-images@claude-inline-images
claude plugin marketplace remove claude-inline-images
```

### 在 Otty 里

在 `~/.claude/settings.json` 里加上下面这项，然后退出并重新启动 Claude 会话（`/reload-plugins` 不够）：

```json
{ "env": { "CLAUDE_CODE_FORCE_TERMINAL_IMAGES": "1" } }
```

不加的话，图片显示成半块字符。把 Otty 的 `xtversion` 设成 `kitty` 或 `ghostty` 也能让 Claude Code 画图片，但插件读不到这个设置，仍然画半块字符，所以还是要设上这个变量。

### 在 Orca 里

[Orca](https://github.com/stablyai/orca) 1.4.230 及以后的版本，在 Claude Code 知道终端能画图片时用 kitty 图形协议画图。Orca 自己启动的 Claude 终端会告诉 Claude Code 这一点。在 Orca 的普通 shell 里启动 `claude` 时，把下面这项加到 `~/.claude/settings.json`，然后退出并重新启动 Claude 会话（`/reload-plugins` 不够）：

```json
{ "env": { "CLAUDE_CODE_FORCE_TERMINAL_IMAGES": "1" } }
```

Orca 只读取项目文件夹或系统临时文件夹（`$TMPDIR`）里的图片文件，并且只读 2 MiB 以内的文件。所以在 Orca 里插件先把每张图片复制到临时文件夹再画。更大的图片、tmux 里的图片，以及没有这项设置时的所有图片，都显示成半块字符。

## 用法

让 Claude 给你看一个文件：

```
show me ~/Downloads/screenshot.jpg
```

Claude 调用 `show_image`，参数如下：

| 参数 | 说明 |
| --- | --- |
| `path` | 图片的绝对路径，或相对于工作目录的路径 |
| `columns` | 宽度，单位是终端列数，默认 120 |

图片保持原来的宽高比，宽度不会超过对话记录。

要改尺寸上限，打开 `/config` 设置这几项：

| 设置 | 说明 |
| --- | --- |
| `inline-images.defaultColumns` | Claude 没给宽度时 `show_image` 的宽度，默认 120 |
| `inline-images.maxColumns` | 所有图片的最大宽度，默认 255 |
| `inline-images.maxRows` | 所有图片的最大高度，默认 40 |

### 粘贴的图片

往输入框里粘贴图片时，插件把它以 40 列宽画在你的消息下面。插件加载之前粘贴的图片不画。

要关掉，打开 `/config`，把 `inline-images.showPastedImages` 设为 `false`。

### Claude 读取的图片

Claude 用 `Read` 打开图片时（它截的屏、它画的图表），插件把图片以 60 列宽画在对话记录里 Read 那一行下面。多次读取通常折叠成一行，比如 `Read 3 files`，图片就画在这一行下面。插件加载之前读取的图片不画。

要关掉，打开 `/config`，把 `inline-images.showReadImages` 设为 `false`。

### 复制图片

插件画的每张图片下面都有一个 `[ copy ]` 按钮，按一下就把图片放进剪贴板，可以粘贴到别的应用里。macOS 上用 `osascript` 复制，Linux 上用 `wl-copy` 或 `xclip`。这些命令在运行 Claude Code 的机器上执行，所以经 SSH 的会话里，图片进的是那台机器的剪贴板。

要关掉，打开 `/config`，把 `inline-images.showCopyButton` 设为 `false`。

### 打开图片

`[ copy ]` 旁边是 `[ open ]` 按钮，按一下用默认的看图应用打开图片，比如 macOS 上的预览。Linux 上用 `xdg-open`，macOS 上用 `open`。和复制按钮一样，它在运行 Claude Code 的机器上执行。

要关掉，打开 `/config`，把 `inline-images.showOpenButton` 设为 `false`。

### 折叠图片

按 `[ collapse ]` 隐藏图片，只留下按钮；按 `[ expand ]` 再显示出来。

要关掉，打开 `/config`，把 `inline-images.showCollapseButton` 设为 `false`。

### show_image 那一行

Claude Code 每次调用 `show_image`，都会在图片上面写一行，比如 `● inline-images - show_image (MCP)(path: "/tmp/chart.png", columns: 70)`。不想要这一行，打开 `/config`，把 `inline-images.showToolLine` 设为 `false`。调用还没结束、调用失败时，以及 ctrl+o 的完整记录里，这一行照常显示。

把 `showToolLine`、`showCollapseButton`、`showCopyButton` 和 `showOpenButton` 都设为 `false`，就只显示图片本身。

## 依赖

- Claude Code 2.1.275 或更高版本。
- 支持 24 位色的终端。[Ghostty](https://ghostty.org)、[kitty](https://sw.kovidgoyal.net/kitty/) 和 [Otty](https://otty.sh)（要有[上面](#在-otty-里)那项设置）用 kitty 图形协议显示原图。其他终端（比如 iTerm2），以及 tmux 里的所有终端，把图片显示成彩色半块字符，每个字符格两个像素。
- 一个图片工具。插件用它读取图片尺寸，把 JPEG、GIF、WebP、HEIC 和 TIFF 转成 kitty 图形协议用的 PNG，以及把图片转成画半块字符用的 BMP。按下面的顺序，用找到的第一个：
  1. `sips`，macOS 自带。
  2. [ImageMagick](https://imagemagick.org) 6 或 7。Linux 上要自己装，比如 `sudo apt install imagemagick`；HEIC 文件还要装 `libheif-plugin-libde265`。
  3. [ffmpeg](https://ffmpeg.org) 和 `ffprobe`。

  转换和复制出来的文件放在 `$TMPDIR` 下一个只有你能访问的 `claude-inline-images.XXXXXX` 文件夹里；没有设置 `TMPDIR` 时放在 `/tmp` 下。

## 开发

从这个文件夹加载插件运行 Claude Code：

```
claude --plugin-dir .
```

检查和测试：

```
claude plugin validate .
claude plugin test .
```

原版仓库是 remote `upstream`。合并它的改动：

```bash
git remote add upstream https://github.com/Mechazawa/claude-inline-images.git  # 只需一次
git fetch upstream
git merge upstream/master
```

[CHANGELOG.md](CHANGELOG.md) 记录了这个分支每个版本的改动。

## 许可

[MIT](LICENSE)。插件由 Mechazawa 和其他贡献者编写，这个分支加上了 Otty 支持。
