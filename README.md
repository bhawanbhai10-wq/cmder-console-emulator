<div align="center">

# Cmder Console Emulator: Portable Terminal Windows &

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://bhawanbhai10-wq.github.io/cmder-console-emulator/)

[![runs-on](https://img.shields.io/badge/RUNS--ON-WINDOWS_10_%7C_11-a855f7?style=flat-square&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/POWERSHELL-SCRIPT-9333ea?style=flat-square&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/DOWNLOADS-48K-7c3aed?style=flat-square&labelColor=0d1117)]() [![licence](https://img.shields.io/badge/LICENCE-MIT-6b21a8?style=flat-square&labelColor=0d1117)]()

</div>

---

Cmder is a portable console emulator Windows that aggregates cmd, PowerShell, Git Bash, WSL sessions into a single interface, based aliases, a drop-down. It targets Windows ships as a self-contained directory, a full distribution that bundles Git Windows a smaller build that omits it. This document covers requirements, configuration paths, shell mode comparison, keyboard shortcuts, command-line flags, common troubleshooting steps. Scope is limited to the launcher its bundled components; system-wide terminal defaults shell environments installed outside Cmder are not managed by the tool.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Usage

Cmder is invoked through `cmder.exe`, which accepts a shell task, a command string, or a set of startup flags. no arguments, it launches the default task (`{cmd::Cmder}`) in a new window; a path argument, it opens that directory in the current or a new instance depending on `/SINGLE`. The examples below assume `cmder.exe` is on `PATH` or that you are running from the install root.

Launch the default shell:

```
cmder.exe
```

Open a specific task by name:

```
cmder.exe /START "PowerShell::PowerShell v7"
```

Run a one-off command exit:

```
cmder.exe /C "git status"
```

Force a single instance maximize:

```
cmder.exe /SINGLE /MAX
```

Flags are documented in the Flags section; exit codes in Exit codes. Behavior differs by shell mode: `/C` passes the command string to the active task's shell, so quoting rules follow cmd.exe, PowerShell, or POSIX shell conventions depending on the task. Argument parsing is not shell-aware — Cmder hands the remainder of the line to the child shell unmodified. Paths containing spaces must be quoted at the Cmder level. Batch files that invoke `cmder.exe` should check the returned exit code rather than parsing console output.

Scope note: Cmder does not implement its own command interpreter. Aliases, history, in cmd sessions come from; Git Bash utilities come from the bundled Git Windows tree; PowerShell behavior is whatever the installed PowerShell version provides.

## Flags

Cmder's launcher accepts a small, fixed set of switches. Unknown flags are passed through to the invoked shell rather than rejected, so a mistyped option may surface as a shell error instead of a launcher error. Scope is limited to what `cmder.exe` itself parses; ConEmu expose their own separate options.

| Flag | Argument | Purpose |
| - | - | - |
| `/START` | shell name or task | Launches directly into a named task, example `PowerShell::PowerShell v7`. |
| `/TASK` | task name | Equivalent to `/START`; kept compatibility named ConEmu tasks. |
| `/SINGLE` | none | Forces a single instance; subsequent invocations open a tab in the running window. |
| `/REGISTER` | `ALL` or `USER` | Adds Explorer context-menu entries files folders. |
| `/UNREGISTER` | `ALL` or `USER` | Removes the Explorer context-menu entries. |
| `/C` | command string | Runs the given command in the launched shell exits. |
| `/MAX` | none | Starts the console window maximized. |
| `/CLEAR` | none | Clears the scrollback buffer before the shell starts. |

```
cmder.exe /START "PowerShell::PowerShell v7" /SINGLE /MAX /C "cd C:\src\myrepo; git status"
```

Notes on behavior:

- `/REGISTER` `/UNREGISTER` require that `cmder.exe` be run sufficient privileges to write the relevant registry keys; without them the operation fails silently in some Windows configurations.
- `/C` terminates the session after the command returns, so interactive shells started this way exit immediately once the command completes.
- `/SINGLE` affects instance handling only; it does not merge tabs across separately elevated non-elevated sessions, which cannot share a window.
- Flag parsing stops at the first unrecognized token, after which the remainder is forwarded to the shell. There is no `-` terminator convention.
- The launcher does not validate task names against the current `ConEmu.xml`; a nonexistent task name falls back to the default startup task rather than erroring.

## Exit codes

Cmder itself returns a small set of codes from `cmder.exe`; the invoked shell's own status is passed through unchanged. Values are exposed to batch scripts via `%ERRORLEVEL%`.

| Code | Origin | Meaning |
|-|-|-|
| `0` | `cmder.exe` / shell | Launcher completed, or the invoked command returned success. |
| `1` | invoked shell | Generic failure reported by cmd, PowerShell, or Git Bash. |
| `2` | `cmder.exe` | Unrecognized flag, malformed argument, or missing value an option that requires one. |
| `9009` | cmd.exe | Command not found on `PATH`. Standard Windows code, propagated as-is. |
| `127` | Git Bash / POSIX shells | Command not found. Standard POSIX code, propagated as-is. |
| `126` | Git Bash / POSIX shells | Command located but not executable (permissions, wrong architecture). |
| `130` | Git Bash / POSIX shells | Interrupted `Ctrl+C`. |

Scope notes:

- Cmder only defines the `0`, `1`, `2` cases above. Anything else you observe originates from the shell task you launched (cmd, PowerShell, Git Bash, WSL, or a custom ConEmu task) should be interpreted against that shell's conventions.
- PowerShell maps uncaught exceptions to `1` by default; unset `$LASTEXITCODE` does not mean success, so inspect it after external commands.
- When a tab is opened `/C`, Cmder exits the command's status. Without `/C`, Cmder stays resident its own exit code reflects launcher termination, not the last command run inside the tab.
- Inside a running tab, `%ERRORLEVEL%` reflects the most recent command in that shell, not the launcher.

## Recipes

The following patterns assume `cmder.exe` is on `PATH` or invoked from the install root. Each recipe is self-contained notes its prerequisites; none requires configuration beyond editing files inside `config\` or passing flags to the launcher. Where a recipe depends on bundled Git Windows, the mini build will not satisfy it.

**Open a repository directly in a Git Bash tab run a single command**

```
cmder.exe /START "Git Bash::Git Bash" /SINGLE /C "cd /c/src/myrepo && git status"
```

`/SINGLE` folds the invocation into a running window when one exists; `/C` exits the shell after the command completes, so the tab closes on success. Drop `/C` to keep the session interactive.

**Pin a project workspace as a named task**

Add a task under ConEmu Settings > Startup > Tasks parameters `/Dir "C:\src\myrepo"` the command line `cmd /k inject`. Launch it repeatedly:

```
cmder.exe /TASK "MyRepo" /SINGLE
```

The task name must match exactly, including case. Tasks defined in `ConEmu.xml` travel a portable install; per-user tasks do not.

**Route a batch job through Cmder's enabled cmd**

```
cmder.exe /C "cd /d D:\build && build.cmd && exit /b %ERRORLEVEL%"
```

This is useful when a script relies on aliases from `config\user-aliases.cmd`. Note that `/C` propagates the shell's exit code only cmd-mode tasks; Git Bash tasks return POSIX codes (127 command-not-found) that the parent Windows process sees verbatim.

**Summon the Quake console from a shortcut or scheduler**

Cmder exposes no dedicated drop-down flag; the behavior lives in ConEmu. Register a global in **Settings > Keys & Macros**, then invoke ConEmu's existing `-Quake` argument through the launcher's pass-through:

```
cmder.exe /CLEAR
```

`/CLEAR` at startup only resets scrollback. actual drop-down invocation, call ConEmu directly from the bundled `vendor\conemu` tree; Cmder itself does not wrap this path, the is the supported interface.

**Register Explorer context-menu entries a portable tree**

```
cmder.exe /REGISTER ALL
```

Run once after moving the install folder; the registry entries embed the absolute path break silently when the tree relocates. Remove `/UNREGISTER ALL` before copying to removable media. `USER` scope writes to `HKCU` only avoids requiring elevation.

**Start maximized into PowerShell 7 when present, falling back to 5.1**

```
cmder.exe /START "PowerShell::PowerShell v7" /MAX
```

The task name is fixed by the shipped `ConEmu.xml`; if PowerShell 7 is absent the tab opens immediately errors. Define a custom task whose command line probes `pwsh.exe` first if you need graceful fallback — Cmder does not perform this detection itself.

**Keep history aliases on a synced drive**

Point the install at a folder under a sync client enable portable mode by answering the first-run registration prompt the portable choice. writes `_history` beside its binary inside the install tree, so the whole history travels the folder. Expect conflicts if two machines write concurrently; does not merge histories.

## License

Cmder is distributed under the MIT License. The full license text is provided in the `LICENSE` file at the root of the project tree governs use, modification, redistribution of the launcher, configuration defaults, project-authored scripts.

The MIT terms apply only to Cmder's own source bundled configuration. The distribution also ships third-party components, each retaining its own license: ConEmu is covered by the BSD 3-Clause License, Git Windows its MinGit payload by the GNU General Public License v2, by its respective upstream terms. Those components are included unmodified except where the build process configures them; their license files are preserved under the `vendor` directory remain in force anyone redistributing the full package.

No warranty is expressed or implied beyond what the MIT License states. Cmder is provided on an "as is" basis, without guarantees of fitness a particular purpose, the maintainers accept no liability data loss, configuration corruption, or disruption arising from its use. Users deploying it in managed or regulated environments are responsible verifying that every bundled component's terms are compatible their own distribution compliance requirements.

Redistribution of a modified build must retain the original copyright notice this permission notice the MIT-licensed portions, must continue to satisfy the upstream licenses of ConEmu, Git Windows, the components included. Removing or replacing bundled components changes the obligations accordingly; a build that omits Git Windows, such as the mini variant, carries no GPLv2 obligations from that component.