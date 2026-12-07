# claude-inline-images-otty

[简体中文](README.md) | **English**

A Claude Code mod that shows images inline in your terminal. It is a fork of
[Mechazawa/claude-inline-images](https://github.com/Mechazawa/claude-inline-images) 1.3.0 that also draws the images at
full resolution in [Otty](https://otty.sh).

It gives Claude a `show_image` tool. When you ask Claude to show you an image, the tool draws the file in the
transcript. The image does not go into Claude's context. Claude uses `Read` when it must look at the image itself.

It also draws the images you paste into the prompt, under your message in the transcript, and the images Claude
opens with `Read`, under the Read line.

![Claude Code in Ghostty, showing a JPEG inline with show_image](docs/screenshot.png)

Claude Code does not draw real images in iTerm2, so there the mod uses a fallback: colored half-block characters,
two pixels per cell.

![Claude Code in iTerm2, showing the same image as half blocks](docs/screenshot-iterm2.png)

## What this fork changes

The original mod draws real images only in Ghostty, kitty and Orca. Every other terminal gets half blocks, Otty
included, although Otty speaks the kitty graphics protocol.

Otty answers Claude Code's version query (XTVERSION) as `otty(<version>)`, which Claude Code does not take for a
terminal with kitty graphics, so Claude Code draws images in Otty only when `CLAUDE_CODE_FORCE_TERMINAL_IMAGES` is
set. With that set, outside tmux and ssh, this fork draws each image in Otty with the kitty graphics protocol, straight
from its file. In every other terminal it draws what the original draws.

It also adds the `showToolLine` setting, which leaves out the line Claude Code writes above each `show_image` image.
See [The show_image line](#the-show_image-line).

## Install

At the prompt of a Claude Code session in the terminal, type:

```
/plugin install inline-images --marketplace nocetfy/claude-inline-images-otty
```

Answer `y` to add the marketplace, then select a scope. The tool is available from the next prompt.

Or from a shell:

```bash
claude plugin marketplace add nocetfy/claude-inline-images-otty
claude plugin install inline-images@claude-inline-images-otty
```

Uninstall the original first if you have it. Both are named `inline-images`, so both would give Claude a
`show_image` tool and draw each image twice:

```bash
claude plugin uninstall inline-images@claude-inline-images
claude plugin marketplace remove claude-inline-images
```

### In Otty

Add this to `~/.claude/settings.json`, then quit and restart the Claude session (`/reload-plugins` is not enough):

```json
{ "env": { "CLAUDE_CODE_FORCE_TERMINAL_IMAGES": "1" } }
```

Without it, images show as half blocks. Setting Otty's `xtversion` to `kitty` or `ghostty` also makes Claude Code
draw images, but the mod cannot read that setting and keeps drawing half blocks, so set the variable as well.

### In Orca

[Orca](https://github.com/stablyai/orca) 1.4.230 or later draws the images with the kitty graphics protocol when
Claude Code knows the terminal can draw images. Orca tells Claude Code this in the Claude terminals it starts itself.
When you start `claude` from a plain shell in Orca, add this to `~/.claude/settings.json`, then quit and restart the
Claude session (`/reload-plugins` is not enough):

```json
{ "env": { "CLAUDE_CODE_FORCE_TERMINAL_IMAGES": "1" } }
```

Orca only reads image files from the project folder or the system temp folder (`$TMPDIR`), and only files up to
2 MiB. So in Orca the mod copies each image into the temp folder before drawing it. Larger images, images inside tmux
and all images without the setting show as half blocks.

## Usage

Ask Claude to show you a file:

```
show me ~/Downloads/screenshot.jpg
```

Claude calls `show_image` with these inputs:

| Input | Description |
| --- | --- |
| `path` | Absolute or working-directory-relative path of the image |
| `columns` | Width in terminal columns, 120 by default |

The image keeps its aspect ratio. It is never wider than the transcript.

To change the size limits, open `/config` and set these:

| Setting | Description |
| --- | --- |
| `inline-images.defaultColumns` | Width of `show_image` when Claude gives none, 120 by default |
| `inline-images.maxColumns` | Maximum width of every image, 255 by default |
| `inline-images.maxRows` | Maximum height of every image, 40 by default |

### Pasted images

When you paste an image into the prompt, the mod draws it 40 columns wide under your message. Images pasted
before the mod was loaded are not drawn.

To turn this off, open `/config` and set `inline-images.showPastedImages` to `false`.

### Images Claude reads

When Claude opens an image with `Read` (a screenshot it took, a chart it made), the mod draws that image 60 columns
wide under the Read line in the transcript. Reads are usually folded into one line such as `Read 3 files`; the images
go under that line. Images read before the mod was loaded are not drawn.

To turn this off, open `/config` and set `inline-images.showReadImages` to `false`.

### Copying an image

Every image the mod draws has a `[ copy ]` button under it. Press it to put the image on the clipboard, then paste it
into another app. The mod copies with `osascript` on macOS, and with `wl-copy` or `xclip` on Linux. These run on the
machine where Claude Code runs, so in a session over SSH the image goes to that machine's clipboard.

To turn this off, open `/config` and set `inline-images.showCopyButton` to `false`.

### Opening an image

Next to `[ copy ]` is an `[ open ]` button. Press it to open the image in your default image viewer, for example
Preview on macOS. The mod uses `xdg-open` on Linux and `open` on macOS. Like the copy button, it runs on the machine
where Claude Code runs.

To turn this off, open `/config` and set `inline-images.showOpenButton` to `false`.

### Collapsing an image

Press `[ collapse ]` to hide an image and keep only its buttons. Press `[ expand ]` to show it again.

To turn this off, open `/config` and set `inline-images.showCollapseButton` to `false`.

### The show_image line

Above each `show_image` image, Claude Code writes a line for the call, such as
`● inline-images - show_image (MCP)(path: "/tmp/chart.png", columns: 70)`. To leave it out, open `/config` and set
`inline-images.showToolLine` to `false`. The line still shows while the call runs, when it fails and in the ctrl+o
transcript.

With `showToolLine`, `showCollapseButton`, `showCopyButton` and `showOpenButton` all `false`, only the image is drawn.

## Requirements

- Claude Code 2.1.275 or later.
- A terminal with 24-bit color. [Ghostty](https://ghostty.org), [kitty](https://sw.kovidgoyal.net/kitty/) and
  [Otty](https://otty.sh) (with the setting [above](#in-otty)) show the image at full resolution with the kitty
  graphics protocol. Other terminals, such as iTerm2, and all terminals inside tmux show the image as colored
  half-block characters, two pixels per cell.
- An image tool. The mod uses it to read the image size, to convert JPEG, GIF, WebP, HEIC and TIFF files to PNG for
  the kitty graphics protocol, and to convert images to BMP for the half blocks. It uses the first one it finds:
  1. `sips`, which macOS includes.
  2. [ImageMagick](https://imagemagick.org), version 6 or 7. On Linux, install it, for example with
     `sudo apt install imagemagick`. For HEIC files, also install `libheif-plugin-libde265`.
  3. [ffmpeg](https://ffmpeg.org) with `ffprobe`.

  Converted and copied files go to a private `claude-inline-images.XXXXXX` folder in `$TMPDIR`, or in `/tmp` when
  `TMPDIR` is unset.

## Development

Run Claude Code with the mod loaded from this folder:

```
claude --plugin-dir .
```

Check and test it:

```
claude plugin validate .
claude plugin test .
```

The original repository is the `upstream` remote. To take its changes:

```bash
git remote add upstream https://github.com/Mechazawa/claude-inline-images.git  # once
git fetch upstream
git merge upstream/master
```

[CHANGELOG.md](CHANGELOG.md) lists what each version of this fork changes.

## License

[MIT](LICENSE). The mod is by Mechazawa and its contributors; this fork adds the Otty support.
