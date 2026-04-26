# Claudian Studio Patched

Patched distribution of the `claudian-opencode` Obsidian plugin.

This package is based on `Claudian Studio 2.0.3` and includes a set of local fixes focused on OpenCode, Codex, and Claude integration.

## Included fixes

- OpenCode no longer forces `--pure`, so OMO plugins, skills, and slash commands can load.
- OpenCode now inherits local CLI environment better, including XDG paths and cached OMO runtime assets.
- OpenCode settings include:
  - current environment model sync
  - provider filtering for model lists
  - counts per provider
  - commands and skills overview
  - hidden skills / commands
  - MCP server overview
- Codex settings now include:
  - current environment model sync from `~/.codex/config.toml`
  - commands and skills overview
  - MCP server overview from Codex config
- Claude settings now include:
  - current environment model sync from `~/.claude/settings.json`
  - commands and skills overview
- Provider/model dropdown UI was improved:
  - horizontal provider tabs
  - click-to-open behavior instead of hover-only
  - cleaner OpenCode icon handling
  - improved provider tab styling
- Input text readability was improved.

## Package contents

- `manifest.json`
- `main.js`
- `styles.css`

## Install

Copy these files into your vault plugin directory:

```text
.obsidian/plugins/claudian-opencode/
```

Then restart Obsidian or disable and re-enable the plugin.

## Notes

- This is a patched local distribution, not an official upstream release.
- The plugin id remains `claudian-opencode` so it installs over the existing plugin.
- The manifest version is marked as `2.0.3-steve.1` to distinguish it from the upstream package.

## GitHub upload status

This package is ready to publish, but GitHub upload from the current machine is blocked until authentication is repaired.
