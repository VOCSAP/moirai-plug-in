# moirai-plug-in

**English** | [Français](README.fr.md)

A Claude Code marketplace named `moirai`. It publishes one plugin, `moira`, which wires [moira](https://github.com/VOCSAP/moirai) into Claude Code. `moira` is a Windows CLI that keeps a registry of the folders agents create or modify, and allows a recursive delete (`moira rm`) only on those folders.

**The two go together.** This plugin does nothing without the `moira` binary, and the binary observes nothing without its hooks. Install both: the binary from the [moirai repository](https://github.com/VOCSAP/moirai), the hooks from this plugin.

## What the plugin does

- **Hooks.** It registers `moira hook <Event>` on the ten events moira accepts: `PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PostToolBatch`, `Stop`, `SubagentStop`, `UserPromptSubmit`, `SessionEnd`, `SessionStart`, `SubagentStart`. The three tool events use the matcher `Write|Edit|MultiEdit|NotebookEdit|Bash|PowerShell`; the other seven have an empty matcher. `SessionStart` and `SubagentStart` observe nothing: each injects a short instruction telling the model to point `TEMP`, `TMP` and `TMPDIR` at a `moira mktemp` folder before it runs tools that create temporary folders, since moira never sees a folder made by a child process. Each entry is in exec form (`"command": "moira"`, `"args": ["hook", "<Event>"]`, `"timeout": 5`), with no shell. This is the wiring described in section 4 of the moirai INSTALL guide, without editing `settings.json`.
- **Skill `moira-cleanup`.** At the end of a task, or before a handoff, it lists the session's moira folders (`moira ls`) and deletes the disposable ones (scratch, build output, probe folders) with `moira rm` only. A folder that holds the only copy of work or of results you asked for is kept, and so is a folder `moira rm` refuses; both are named in the report.

## Prerequisite

`moira.exe` must be on the `PATH`. Build or download it by following the [moirai INSTALL guide](https://github.com/VOCSAP/moirai/blob/main/INSTALL.md), then check:

```bash
moira paths
```

The exec form needs a real executable: `moira` must resolve to `moira.exe`, not to a `.cmd` or `.bat` shim.

The `PreToolUse` entry carries `"onFailure": "block"` (Claude Code 2.1.295 or later): a plugin installed without a working binary is a configuration error, so it fails closed. If `moira` is missing from the `PATH`, broken, or slower than its 5 s timeout, every Write, Edit, MultiEdit, NotebookEdit, Bash and PowerShell call is refused with `PreToolUse:<Tool> hook error: [moira hook PreToolUse]: failed; blocking because onFailure is "block"`, until the binary is fixed. Fix it from your own terminal, since the agent's tool calls are refused; or disable the plugin with `/plugin`. The nine other events stay non-blocking: if they fail, only some observations are lost. Once moira ships a `moira doctor` command, use it to diagnose the installation.

## Install

In Claude Code:

```text
/plugin marketplace add VOCSAP/moirai-plug-in
/plugin install moira@moirai
```

Restart the session or run `/reload-plugins` so the hooks load.

## What the plugin cannot carry

A plugin cannot ship `permissions.deny` rules nor auto-mode rules (only the `agent` and `subagentStatusLine` settings keys take effect). These stay optional manual steps in your own `settings.json`: the `Bash(rm -rf:*)` deny rules and the `autoMode.soft_deny` exception that names `moira rm` as the route for recursive deletes. See sections 5 and 6 of the [moirai INSTALL guide](https://github.com/VOCSAP/moirai/blob/main/INSTALL.md) and the plan it links to.

## Do not wire moira twice

A hook declared both in `settings.json` and in a plugin runs twice (measured on Claude Code 2.1.318). If you already have the `moira hook` entries in `settings.json`, remove them before installing the plugin, and keep one source only.

## Uninstall

```text
/plugin uninstall moira@moirai
/plugin marketplace remove moirai
```

If you want to go back to the manual wiring, add the ten entries of the INSTALL guide to `settings.json` afterwards. moira's data folders are left untouched.

## License

MIT OR Apache-2.0, as moira: [LICENSE-MIT](LICENSE-MIT) and [LICENSE-APACHE](LICENSE-APACHE).
