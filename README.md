# Claudian-Studio

Patched distribution of the `claudian-opencode` Obsidian plugin.

This package is based on `Claudian Studio 2.0.3` and includes a set of local fixes focused on OpenCode, Codex, and Claude integration.

Modified from the upstream project:
[github.com/YishenTu/claudian](https://github.com/YishenTu/claudian)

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

## Upstream updates

The current GitHub repository is a release-oriented repo that contains built plugin files. It is good for distribution, but it is not the ideal place to merge upstream source changes from `YishenTu/claudian`.

Recommended workflow for future upstream updates:

1. Keep a separate source repo that tracks the upstream project.
2. Add the upstream remote:

```bash
git remote add upstream https://github.com/YishenTu/claudian.git
git fetch upstream
```

3. Rebase or merge your patch branch on top of the updated upstream branch.
4. Rebuild the plugin from source.
5. Replace `manifest.json`, `main.js`, `styles.css`, and `README.md` in this release repo.
6. Commit, push, and upload a new release zip.

If you want a lower-friction maintenance path, the next best step is to create a dedicated source fork of the upstream project and keep this repository only for packaged releases.
