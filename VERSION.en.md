**English** | [简体中文](VERSION.md)

# Codex Pixel Office version statement

## Current version

| Item | Statement |
|---|---|
| Product version | `v1.2.2` |
| Release stage | Release / source release |
| Statement date | 2026-09-26 |
| Default branch | `main` |
| Version rules | [Semantic Versioning 2.0.0](https://semver.org/) |

`v1.2.2` adds “叫人来加班” (start a new session), chat interrupt, and improvements to session polling and chat timeout handling, on top of the existing `v1.1.0` tag. Earlier versions already added the native Windows WebView2 desktop shell, PowerShell/CMD launch and Start menu install, `codex.exe` / `codex.cmd` resolution, and Windows child-process tree cleanup. The Linux GTK desktop and the browser mode with no third-party dependencies remain. The external interfaces and Codex’s internal state format can still change. After you upgrade Codex, check compatibility.

> [!NOTE]
> The product token in the HTTP `Server` header inside `server.py`, and the `Version=1.0` field in the desktop entry, are not the application’s semantic version. `v1.2.2` in this file is the current product version.

## Included in this version

- Automatically reads recently active, unarchived Codex main sessions and sub-agents.
- Collapses real activity into five states: `working`, `thinking`, `tool`, `waiting`, and `idle`.
- Status-driven pixel-employee actions, continuous movement, free roam, and event reactions.
- Different desks for main sessions and sub-agents, and a parent/child display.
- A boss NPC that stays in the meeting room, plus office zoom, pan, filters, and day/night mode.
- Continues the selected original session through the local `codex exec resume`.
- Chooses a Codex model per session and streams a filtered public activity summary.
- “叫人来加班” new-session start, and chat interrupt.
- Improved session polling and chat timeout handling.
- A Linux GTK4 / WebKitGTK 6 window and a Windows pywebview / WebView2 window.
- A Linux XDG menu entry, a Windows Start menu entry, and browser launch scripts on both.
- Windows `codex.exe` / `codex.cmd` resolution, hidden-console launch, and process-tree cleanup after a timeout.
- Automated tests for session parsing, HTTP security boundaries, chat lifetime, and the Linux/Windows desktop startup protocol.

## Support

| Component | Current support |
|---|---|
| Python | 3.11 or newer (uses the standard-library `tomllib`) |
| Codex data | A local `CODEX_HOME` that contains `state_5.sqlite` and rollout JSONL |
| Codex chat | An installed, signed-in Codex CLI that supports `codex exec resume --json` |
| Linux desktop | A Linux graphical session; PyGObject, GTK4, WebKitGTK 6 |
| Windows desktop | Windows 10/11; .NET Framework 4.6.2 or newer, pywebview 6.2.1, Microsoft Edge WebView2 Runtime |
| Browser mode | A current browser; the status service needs only the Python standard library |
| Default network boundary | The `127.0.0.1` loopback address |

This project does not promise compatibility with every historical Codex CLI version, every Linux distribution, every Windows version, or every Python / WebView2 combination.

## Stability and known limits

1. **The Codex state format is not a stable public API.** The project reads `state_5.sqlite` and rollout JSONL. An upstream structure change can require a parser update.
2. **Internal interfaces can change.** The local HTTP routes, JSON fields, and frontend local-storage format are not a stable public extension API.
3. **The Windows desktop depends on WebView2.** The app checks .NET, the minimum version of a system-installed WebView2, and the final renderer. It refuses to fall back to the deprecated MSHTML engine, which cannot run the current frontend syntax. If the Runtime is missing, install the Evergreen Runtime from Microsoft. You are responsible for the Fixed Runtime version. Its directory must be on a local disk, and it may need extra AppContainer file permissions.
4. **Chat depends on the local Codex environment.** Sign-in, the model catalog, tool permissions, the approval policy, and the sandbox all come from the original Codex CLI configuration.
5. **This is not a multi-user remote control panel.** Even if the status page is bound to a LAN address by hand, the chat and model routes still accept only a loopback client on this machine.
6. **The project is GPL-3.0-only.** Copying, modifying, and distributing it must follow the GNU GPLv3 terms in [LICENSE](LICENSE).
7. **There is no signed Windows installer.** The Windows entry points run from source. The Start menu shortcut points at the current repository’s absolute path.

## Version numbers

The project uses semantic versions `MAJOR.MINOR.PATCH`:

- `PATCH`: a backward-compatible bug fix, documentation change, security hardening, or small visual adjustment.
- `MINOR`: a backward-compatible feature, action, interface capability, or new way to run.
- `MAJOR`: a breaking change, during the stable phase, to configuration, interfaces, data formats, or runtime requirements.

During a `0.x` technical preview, a larger compatibility change may land in a `MINOR` bump. Each release should state the migration impact in its notes.

## Release checklist

A later formal release should do all of the following:

1. Update the version number and release date in this file and in the README.
2. Run the full tests on Linux and on Windows, and confirm they pass.
3. Check the minimum launch path for Linux GTK, Windows WebView2, and browser mode.
4. Create a Git tag in the form `vX.Y.Z` for the release commit.
5. Record new features, fixes, compatibility changes, and security notes in the release notes.

## Privacy and security commitments

- The state database is opened read-only.
- The default service listens only on the loopback address.
- Chat and model routes accept only a client on this machine.
- The UI does not show hidden reasoning, full commands, or tool arguments.
- The project does not bypass Codex approval, sandbox, or tool-permission settings on its own.

If the security boundary changes, raise at least the `MINOR` version and say so clearly in the version statement and the README.

## Brand

Codex Pixel Office is an independently developed third-party tool. It is not an official OpenAI product, and it does not represent OpenAI’s approval or endorsement. Codex, OpenAI, and related marks belong to their respective owners.
