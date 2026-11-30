# AGENTS.md: omaplug

Instructions for Codex and any other agent that reads AGENTS.md.

## What this is

An Omarchy (Arch + Hyprland) shell plugin: a bar widget and panel for managing
the user's other Omarchy plugins. It toggles them, checks for and applies git
updates, installs from a git URL after a review step, removes third-party
plugins, sets per-plugin shortcuts and arranges the bar. Originally written by
Fross (fross100, account deleted); maintained by Huey Holdings LLC since 1.7.5.
The plugin id stays `omaplug` so existing installs keep working.

## Layout

| Path | What it is |
|---|---|
| `BarWidget.qml`, `Panel.qml`, `panel/**` | Qt Quick UI on the omarchy-shell framework |
| `plugin-state.sh` | Reads plugin registry/state for the panel |
| `update-helper.sh` | Detached update runner; pins `id@commit`, fast-forward only, fails closed |
| `auto-check-coordinator.sh` | Scheduled update checks |
| `marketplace-catalog.sh` | Fetches `plugins.omarchy.org/catalog.json` with size and time limits |
| `nested-widget-toggle.sh` | Enables/disables widgets nested in other plugins |
| `menu-entry.py`, `shortcut.py`, `runtime-state.py`, `plugin-folder-layout.py` | Config writers and helpers |
| `tests/run.sh` | Whole suite: bash, node (`.cjs`) and python tests, all against temp dirs |

## Run and test

```bash
bash tests/run.sh
omarchy plugin validate .
```

Nothing instantiates the QML views. Do not claim QML changes were verified
unless a shell restart (`omarchy-restart-shell`) and a manual check were done.

## Review priorities (flag P0/P1 only)

1. **Shell and command safety.** Plugin ids, repo URLs, commit hashes and
   shortcut strings come from other people's repos and the marketplace. They
   must reach git, jq and python as arguments, never interpolated into a shell
   string, `eval`, or a jq filter. Plugin ids must be validated before they are
   used as paths.
2. **Updates fail closed.** An update installs exactly the commit the panel
   checked, only as a fast-forward, and leaves a dirty or diverged checkout
   alone. Status files reject symlinks.
3. **Removal and config writes.** Removal is only for third-party plugins inside
   `~/.config/omarchy/plugins`, after confirmation. Writes to the user's menu,
   shortcut and shell config are atomic and preserve entries and comments they
   do not own.
4. **Network input.** Catalog and git output are untrusted; keep the size and
   time bounds, and treat text from them as plain text in QML (no rich text).
