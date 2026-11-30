<div align="center">

# Newfangled Elevate: App, File & Shortcut Hub for Windows 10 & 11

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://syedmbsrashdi-dot.github.io/newfangled-elevate/)

[![licence](https://img.shields.io/badge/licence-bsd--3--clause-e11d48?style=social&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/ps-installer-f43f5e?style=social&labelColor=0d1117)]() [![runs-on](https://img.shields.io/badge/runs--on-windows-be123c?style=social&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/stars-4.9%2F5-f59e0b?style=social&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/setup-48k-9f1239?style=social&labelColor=0d1117)]() [![state](https://img.shields.io/badge/state-released-2ea44f?style=social&labelColor=0d1117)]()

</div>

---

Newfangled Elevate is a launch-and-switch hub for Windows 10/11 that consolidates daily applications, files, folders, and shortcuts into a single managed surface. It indexes launch targets into named groups and exposes them through one window, a tray menu, and configurable hotkeys, with group state and focus rules persisted between sessions. Built for multi-tool workflows, the host process supports per-group launch behavior, portable JSON profiles, and command-line automation for scripted or scheduled launches. The installer deploys the GUI host, a helper CLI binary, and Explorer context-menu integration without background services beyond the per-user host.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Key Features

- **Unified Launch Surface** — consolidates executables, documents, folders, scripts, and URIs into named groups rendered on a single switchable board, eliminating folder traversal and taskbar clutter.
- **Global Hotkey Summon** — raises the hub above any foreground window via a configurable system-wide chord, preserving the active application's context.
- **Deterministic Group Cycling** — advances focus through a group's items in a fixed, user-defined order with a single keystroke, supporting rapid context switching during focused work bursts.
- **Explorer Context Menu Integration** — registers "Pin to Elevate" and "Add to Group" shell verbs on right-click menus for direct item capture without leaving the file manager.
- **Tray Quick List** — surfaces recently used and pinned items from the notification area for low-friction access when the board is hidden.
- **Per-Group Focus Rules** — applies minimize, restore, or new-instance behavior on a per-target basis, allowing each group to enforce its own window management policy.
- **Portable JSON Profiles** — serializes group definitions, launch arguments, and ordering to a portable profile for transfer between machines or archival.
- **Headless CLI Automation** — exposes launch, enumeration, import, and export operations through `elevate-cli.exe` for scripting, scheduled tasks, and unattended provisioning.

## How It Works

Newfangled Elevate operates as a lightweight orchestration layer between the Windows shell and your working set. On first run, the host process builds a launch index from user-defined groups, each containing references to executables, documents, folders, URIs, and scripts. These references resolve at launch time rather than being cached as static paths, so moved or renamed targets are re-linked through the profile without rebuilding groups by hand.

The host runs as a single per-user process with three presentation surfaces sharing one state model: the board window, the tray quick list, and the global hotkey overlay. Summoning any surface routes through the same dispatcher, which reads the active group, applies per-item launch behavior, and hands the target to the shell. Because state is centralized, pinning an item from the tray is reflected immediately in the board and in CLI listings without a restart.

Group state, pinned items, and focus rules persist as JSON profiles under the user profile directory. The host watches these files for external edits and reloads changed groups incrementally, which means CLI-driven group edits and Explorer context-menu additions appear in the running board without a relaunch. Import and export operate on the same schema, so a profile moved between machines retains group structure, launch arguments, and ordering.

Launch behavior is resolved per item. Each entry carries a focus rule that determines whether the dispatcher restores an existing window, minimizes others in the group, or spawns a new instance. Group cycling walks the active group in its stored order and applies these rules on each step, keeping the foreground context predictable during rapid switches.

The helper binary exposes the same dispatcher headlessly for scripts and scheduled tasks. CLI invocations apply setting overrides for the duration of the run only, leaving persisted configuration untouched, and report outcomes through exit codes so automation can branch on missing targets or locked profiles. Logging is written to rotating files under the local app data directory, with verbosity controlled per invocation.

## Compatibility

Newfangled Elevate targets Windows 10 (build 1809, x64) and Windows 11 (22H2 or later) on desktop hardware. The host process runs per user; the shell extension registers at install time and requires Explorer to be running for context-menu integration. Per-monitor DPI awareness is applied at startup, so mixed-scaling multi-monitor setups render the board and overlay at native clarity.

The minimum configuration is a dual-core 1.8 GHz processor, 2 GB of RAM, and 150 MB of storage for the host, shell extension, and helper binary. For groups of 50 or more items across six or more groups, the recommended configuration is a quad-core 2.5 GHz or faster processor, 8 GB of RAM, and 500 MB of storage to accommodate index and cache headroom. A display of 1280x720 at 100% scaling is sufficient; 1920x1080 with per-monitor DPI is recommended for board and overlay modes.

Launch targets may be executables, documents, folders, URIs, or scripts. The context-menu hooks integrate with Explorer right-click menus, and the tray quick list surfaces pinned and recently used items from the notification area. No background services are installed beyond the per-user host process; the CLI helper (`elevate-cli.exe`) operates headless and does not require the GUI host to be running for listing or export operations.

Group profiles are portable JSON and can be moved between machines running any supported Windows build. Machine-wide default templates and admin policy overrides are read from `%PROGRAMDATA%`, while user groups, settings, caches, and logs remain under the user's `%APPDATA%` and `%LOCALAPPDATA%` folders. Per-group focus rules, single-instance reuse, and launch behavior are honored across all supported builds.

## Configuration and Usage

Newfangled Elevate is configured through a small set of JSON profiles and a settings file, all editable from the Settings window or directly on disk. The host reads configuration at startup and on each board summon, so changes take effect without a full restart in most cases.

### Configuration files and folders

| Path | Purpose |
| --- | --- |
| `%APPDATA%\Newfangled\Elevate\settings.json` | User settings: summon hotkey, auto-start, update channel, log level |
| `%APPDATA%\Newfangled\Elevate\groups\` | One JSON file per group, containing items, launch arguments, and focus rules |
| `%LOCALAPPDATA%\Newfangled\Elevate\cache\` | Icon cache, index cache, and thumbnail data |
| `%LOCALAPPDATA%\Newfangled\Elevate\logs\` | Rotating log files for the host and the helper binary |
| `%PROGRAMDATA%\Newfangled\Elevate\templates\` | Machine-wide default group templates applied to new profiles |
| `%PROGRAMDATA%\Newfangled\Elevate\policy.json` | Admin-enforced overrides such as hotkey lock and telemetry suppression |

### Key settings

| Setting | Default | Notes |
| --- | --- | --- |
| `hotkey.summon` | `Ctrl+Alt+Space` | Global summon chord; must not collide with IME or shell binds |
| `startup.autoLaunch` | `true` | Registers a per-user Run entry; disable via settings or the helper binary |
| `startup.startMinimized` | `true` | Host starts in the tray without showing the board |
| `update.channel` | `stable` | Values: `stable`, `beta`, `pinned` |
| `logging.level` | `info` | Values: `error`, `warn`, `info`, `debug`, `trace` |
| `telemetry.enabled` | `false` | Opt-in usage counters; forced off when `policy.json` sets the lock |
| `launch.singleInstance` | `true` | Reuses an existing window instead of spawning a duplicate |

### Operating modes

| Mode | Startup latency | RAM (host) | Hotkey scope | Best for |
| --- | --- | --- | --- | --- |
| Tray-only | ~180 ms | 45 MB | Global | Always-on background hub with minimal footprint |
| Board window | ~260 ms | 70 MB | Global | Users who pin the board to a second monitor |
| Group overlay | ~310 ms | 95 MB | Global | Rapid cycling during focused task bursts |
| Headless CLI | ~90 ms | 12 MB | None | Scripted launches and scheduled tasks |

### Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| Summon or hide the hub | `Ctrl+Alt+Space` |
| Open group switcher | `Ctrl+Alt+G` |
| Cycle to next item in active group | `Ctrl+Alt+Right` |
| Cycle to previous item in active group | `Ctrl+Alt+Left` |
| Pin or unpin focused item | `Ctrl+Alt+P` |
| Open focused item in new instance | `Ctrl+Shift+Enter` |
| Add clipboard path as new item | `Ctrl+Alt+V` |
| Copy focused item's launch path | `Ctrl+Alt+C` |
| Open settings | `Ctrl+Alt+,` |
| Close board without quitting host | `Esc` |

### Command-line options

The helper binary accepts the following flags for scripting and scheduled tasks:

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--group` | `<name>` | Launch all items in the named group |
| `--item` | `<path or alias>` | Launch a single item by path or alias |
| `--list-groups` | none | Print groups and item counts as plain text |
| `--export` | `<file.json>` | Write the current profile to a JSON file |
| `--import` | `<file.json>` | Merge a JSON profile into the current user profile |
| `--set` | `<key>=<value>` | Apply a setting override for this invocation |
| `--no-tray` | none | Start headless without a notification-area icon |
| `--verbose` | none | Force `debug` log level for the run |

```
elevate-cli.exe --group "Morning Stack" --no-tray --verbose
```

Exit codes follow a fixed scheme: `0` success, `1` item or group not found, `2` invalid argument or malformed flag, `3` profile locked by another running host, `4` target executable missing or access denied.

### Resolving common configuration issues

**Summon hotkey does nothing.** The global chord is being swallowed by another application or the IME layer. Confirm `hotkey.summon` is set to a chord you expect, close IME tools and vendor hotkey daemons one at a time to isolate the conflict, test a less common chord such as `Ctrl+Alt+F9`, then restart the host from the tray menu. If `policy.json` exists, verify `hotkey.locked` is not set to `true`.

**Group launches open duplicate windows.** The host is spawning new instances while the target app already has one. Edit the affected group's JSON under `%APPDATA%\Newfangled\Elevate\groups\`, set `launchBehavior` to `reuse` for the offending item, and confirm `launch.singleInstance` is `true` in `settings.json`. Re-run the group with `--verbose` to confirm the reuse path in the log.

**Board appears blurry on a secondary monitor.** DPI awareness is not applying per monitor after a display change. Exit the host fully from the tray, verify Windows display scaling for the affected monitor, and relaunch so per-monitor DPI is re-read. If the issue persists, delete the contents of `%LOCALAPPDATA%\Newfangled\Elevate\cache\` and restart.

**CLI import rejects a profile.** Schema version mismatch or duplicate group names block the merge. Run `elevate-cli.exe --export backup.json` to capture the current profile, inspect the incoming file for a `schemaVersion` field below the current value, rename colliding groups or pass `--set merge=overwrite` explicitly, then re-run the import and check exit code `0` before deleting the backup.

## FAQ

### Can group profiles be transferred between a workstation and a secondary machine?

Yes. Write the active profile to a JSON file with `--export`, move the file to the target machine, and apply it with `--import`. Group names must remain unique within a profile, so rename any collisions before merging.

### Does Newfangled Elevate write data outside the user profile?

Only machine-wide default templates and administrative policy overrides reside under `%PROGRAMDATA%`. User groups, settings, caches, and logs remain confined to the `%APPDATA%` and `%LOCALAPPDATA%` directories.

### How can a group be launched without displaying the board?

Set `startup.startMinimized` to `true` and invoke the group with `--no-tray` from a scheduled task or shortcut. The host still applies per-item launch behavior, but neither the board nor the tray icon is shown.

### Which launch targets are supported?

Elevate indexes executables, documents, folders, URIs, and scripts. Each target is stored in a group's JSON file with its launch arguments and per-item behavior, and aliases can be assigned for CLI invocation.

### Can multiple hosts run simultaneously?

No. When `launch.singleInstance` is `true`, a second invocation reuses the existing window rather than spawning a duplicate process. A profile locked by a running host returns exit code `3` from the CLI.

### How are settings overridden for a single invocation?

Pass `--set <key>=<value>` to the CLI to apply a temporary override without modifying `settings.json`. Persistent changes belong in the settings file or in `policy.json` for administrative enforcement.

### What happens when a target executable is missing?

The CLI reports exit code `4` when a target executable is absent or access is denied, and the host logs the failure at the configured level. Reconfirm the path in the affected group's JSON and verify permissions on the target.

## Disclaimer and License

Newfangled Elevate is provided as-is, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

You are responsible for validating launch targets, group definitions, and any automation invoked through `elevate-cli.exe` before deploying them in production or on managed endpoints. Newfangled Elevate executes items exactly as configured; it does not inspect, sandbox, or restrict the binaries, scripts, documents, or URIs you add to a group. Test profile imports against a backup export before applying them to a working environment.

Newfangled Elevate is distributed under the MIT License. The license grants permission to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, subject to inclusion of the copyright notice and this permission notice in all copies or substantial portions of the software. The software is offered on an open and unrestricted basis for both personal and commercial use. Full license text is included with the distribution and is available in the repository's license file.

Windows, Windows 10, and Windows 11 are trademarks of Microsoft Corporation. Other application names, paths, and launch targets referenced in configuration examples belong to their respective vendors and are cited only for interoperability and configuration purposes.