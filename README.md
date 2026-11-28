<h1 align="center">Kitty Terminal Pro - GPU-Accelerated Terminal Multiplexer for Windows 10/11</h1>

<p align="center"><i>Kitty Terminal Pro runs GPU-rendered terminal sessions with split panes, tab groups, and saved session layouts on Windows 10/11. This page documents requirements, configuration paths, keyboard shortcuts, CLI flags, and fixes for admins and power users who manage multiple shells and remote SSH connections from one window.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-44cc11?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Kitty Terminal Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sulli8873.github.io/kitty-terminal-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#backend-comparison">Backend Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Kitty Terminal Pro is a Windows terminal host that renders session output through the GPU, organizes shells into panes and tabs, and saves those arrangements for reuse. It runs local PowerShell, CMD, and WSL sessions alongside SSH connections.

### What It Does

Kitty Terminal Pro draws every pane through a GPU compositor, so scrolling and high-throughput output stay responsive with many splits open. It multiplexes local shells and remote SSH sessions in a single window and persists pane layouts across restarts.

### Who It Is For

It targets administrators, developers, and power users who keep several shells and SSH targets open at once and need deterministic keyboard control. Users who only open one console occasionally will not use most of it.

### What Ships in the Build

The installer deploys the terminal host binary, a companion `kitty.exe` launcher for CLI-driven sessions, a default `kitty.conf`, and the SSH helper used for saved remote profiles. A single user-scope install supports per-user and machine-wide placement.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 or later |
| CPU | Dual-core x64, SSE4.2 | Quad-core x64 with AVX2 |
| RAM | 2 GB | 8 GB |
| GPU or display | DirectX 11 capable GPU, 1366x768 | DirectX 12 GPU, 1920x1080 |
| Storage | 250 MB free | 1 GB free for logs and session data |
| ConPTY support | Windows 10 1809 build or newer | Windows 11 default ConPTY |

## Key Features

* **GPU pane rendering** , composites all visible panes on the GPU to keep scroll output smooth at high volume.
* **Split panes and tabs** , divides a window into horizontal and vertical panes and groups them under tabs.
* **Session layouts** , saves pane and tab arrangements to named layout files for one-command restore.
* **SSH profiles** , stores remote host definitions and opens them as panes through the bundled SSH helper.
* **Shell integration** , detects PowerShell, CMD, and WSL profiles and lists them in the new-session picker.
* **CLI session launch** , opens tabs, splits, and saved layouts from scripts via `kitty.exe`.
* **Config hot reload** , reapplies `kitty.conf` when saved without restarting the host.
* **Scrollback search** , finds matches in pane scrollback and jumps between hits.

## Configuration

| Path | Purpose |
|------|---------|
| `%APPDATA%\KittyTerminalPro\kitty.conf` | Main user configuration file |
| `%LOCALAPPDATA%\KittyTerminalPro\sessions\` | Saved session layout files |
| `%LOCALAPPDATA%\KittyTerminalPro\logs\` | Rotating diagnostic logs |
| `%APPDATA%\KittyTerminalPro\ssh\profiles.json` | Saved SSH host profiles |
| `%PROGRAMDATA%\KittyTerminalPro\defaults.conf` | Machine-wide defaults applied before user config |
| `%LOCALAPPDATA%\KittyTerminalPro\cache\` | Shader and font caches, safe to delete |

| Setting | Default | Notes |
|---------|---------|-------|
| `font_face` | `Cascadia Mono` | Accepts any installed monospace family |
| `font_size` | `11.5` | Point size, fractional values allowed |
| `update_channel` | `stable` | Values: `stable`, `beta` |
| `telemetry_enabled` | `false` | Opt-in crash and usage reporting |
| `log_level` | `warn` | Values: `error`, `warn`, `info`, `debug` |
| `startup_layout` | `none` | Layout name loaded on launch |
| `confirm_close` | `true` | Prompts when closing panes with running jobs |

## Backend Comparison

| Backend | Render latency (typical) | Pane memory per split | Input method | When to pick |
|---------|--------------------------|-----------------------|--------------|--------------|
| GPU compositor (default) | 4 to 7 ms | ~14 MB | DirectInput + WM_KEYDOWN | High pane counts, heavy scroll output |
| GPU compositor, software fallback | 18 to 30 ms | ~9 MB | WM_KEYDOWN | No DX11 GPU or remote desktop sessions |
| ConPTY passthrough shell | n/a | ~6 MB | Inherited from host | WSL and legacy console apps needing raw ConPTY |
| SSH remote panes | 12 to 40 ms (network) | ~16 MB | Local keymap, remote I/O | Remote administration over saved profiles |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| New tab | `Ctrl+Shift+T` |
| Close pane | `Ctrl+Shift+W` |
| Split pane vertically | `Ctrl+Shift+Right` |
| Split pane horizontally | `Ctrl+Shift+Down` |
| Move focus to next pane | `Ctrl+Shift+O` |
| Cycle to next tab | `Ctrl+Tab` |
| Open command palette | `Ctrl+Shift+P` |
| Search scrollback | `Ctrl+Shift+F` |
| Copy selection | `Ctrl+Shift+C` |
| Paste clipboard | `Ctrl+Shift+V` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--layout` | `<name>` | Opens a saved session layout by name |
| `--session` | `<path>` | Loads a specific session file from disk |
| `--title` | `<string>` | Sets the window title on launch |
| `--ssh` | `<profile>` | Opens an SSH profile from `profiles.json` in a new tab |
| `--working-dir` | `<path>` | Sets the initial directory for new panes |
| `--config` | `<path>` | Uses an alternate config file |
| `--log-level` | `error\|warn\|info\|debug` | Overrides `log_level` for the run |
| `--no-gpu` | none | Forces software fallback rendering |

```bash
kitty.exe --layout ops-dashboard --ssh prod-bastion --working-dir C:\repos\infra --log-level debug
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Normal exit |
| 1 | Config parse error |
| 2 | Layout or session file not found |
| 3 | SSH profile resolution failed |
| 4 | GPU init failed and software fallback unavailable |

## Troubleshooting

### Panes render as blank or black rectangles

The GPU compositor initialized but the swap chain failed, typically on older drivers or over RDP.

1. Run `kitty.exe --no-gpu` to confirm software fallback renders correctly.
2. Update the display driver to the current vendor release.
3. Set `render_backend software` in `%APPDATA%\KittyTerminalPro\kitty.conf`.
4. Delete `%LOCALAPPDATA%\KittyTerminalPro\cache\` and relaunch.

### Hot reload ignores saved kitty.conf edits

The config watcher missed the write, usually because the file was replaced by an editor atomic save.

1. Confirm the file path resolves to `%APPDATA%\KittyTerminalPro\kitty.conf`.
2. Open the command palette and run `Reload Configuration`.
3. Check `%LOCALAPPDATA%\KittyTerminalPro\logs\` for a parse error at startup.
4. If a syntax error is logged, fix the offending line and reload again.

### SSH profile opens then closes immediately

The bundled SSH helper exited before a session was established, often due to host key or auth method mismatch.

1. Run the profile with `--log-level debug` and inspect the helper output line.
2. Verify the host key prompt behavior in `profiles.json` matches your policy.
3. Re-enter credentials in the profile editor and save.
4. Test the same host with `ssh` from a plain pane to isolate the helper.

### Session layout restores wrong pane sizes

Saved layouts store absolute pixel geometry and can shift after a monitor or DPI change.

1. Re-save the layout at the current display scale.
2. Set `layout_anchor` to `grid` in `kitty.conf` for resolution-independent sizing.
3. Restart the host so the new anchor applies.
4. Reopen with `kitty.exe --layout <name>` and verify splits.

## FAQ

### Can I run Kitty Terminal Pro side by side with Windows Terminal?

Yes. Both register their own shell integration and neither depends on the other's settings, so you can keep Windows Terminal as the default handler while launching Kitty Terminal Pro from a shortcut or `kitty.exe`.

### Does the GPU renderer work inside an RDP session?

It runs, but pane latency rises and the software fallback may be selected automatically. Set `render_backend software` explicitly for consistent behavior over RDP.

### Are session layouts portable between machines?

Layout files in `%LOCALAPPDATA%\KittyTerminalPro\sessions\` are plain text and portable, but SSH profiles reference local credential entries. Copy the layout and re-create profiles on the target machine.

## Notes

Kitty Terminal Pro is distributed by its publisher; Windows, PowerShell, and WSL are trademarks of Microsoft Corporation. Refer to the vendor's release notes for version-specific behavior, and confirm shortcut and CLI changes against the shipped `kitty.conf` before deploying to managed machines.