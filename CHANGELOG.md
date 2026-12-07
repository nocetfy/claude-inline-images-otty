# Changelog

This fork's versions are the upstream version with an `-otty.N` suffix. For 1.3.0 and earlier, see
[Mechazawa/claude-inline-images](https://github.com/Mechazawa/claude-inline-images).

## 1.3.0-otty.2 (2026-12-07)

### Added

- The `showToolLine` setting. Turned off, the line Claude Code writes above each `show_image` image
  (`● inline-images - show_image (MCP)(path: …)`) is left out once the image is drawn. It still shows while the call
  runs, when it fails and in the ctrl+o transcript. With it and the three button settings off, only the image is drawn.

## 1.3.0-otty.1 (2026-12-07)

### Added

- In Otty, images are drawn at full resolution with the kitty graphics protocol, straight from their files, when
  `CLAUDE_CODE_FORCE_TERMINAL_IMAGES` is set, outside tmux and ssh. Otty answers Claude Code's version query as
  `otty(<version>)`, so Claude Code draws images there only with that flag. Before, the mod drew half blocks in Otty.

### Changed

- `CLAUDE_CODE_FORCE_TERMINAL_IMAGES` is read as Claude Code reads it: `1`, `true`, `yes` or `on`, in any case. Orca
  took only `1`.
- The marketplace is `claude-inline-images-otty` (nocetfy/claude-inline-images-otty). The plugin keeps the name
  `inline-images`, so its `show_image` tool keeps its name and its settings keep their keys.
