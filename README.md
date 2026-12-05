**English** | [简体中文](README.zh-CN.md)

<div align="center">
  <img src="static/assets/app-icon.png" alt="Codex Pixel Office icon" width="128" />
  <h1>Codex Pixel Office</h1>
  <p><strong>Turn real Codex sessions into a pixel office that thinks, collaborates, and works.</strong></p>
  <p>Watch main sessions and sub-agents from a local-first desktop, click a pixel colleague to continue the conversation, and look over your AI team from the boss’s point of view.</p>

  <p>
    <a href="VERSION.en.md"><img src="https://img.shields.io/badge/version-v1.2.2-f2a65a?style=flat-square" alt="Version v1.2.2" /></a>
    <img src="https://img.shields.io/badge/Python-3.11%2B-3776ab?style=flat-square&logo=python&logoColor=white" alt="Python 3.11 or newer" />
    <img src="https://img.shields.io/badge/Linux-GTK4-7fe719?style=flat-square&logo=gtk&logoColor=1b1f23" alt="Linux GTK4 desktop app" />
    <img src="https://img.shields.io/badge/Windows-WebView2-0078d4?style=flat-square&logo=windows&logoColor=white" alt="Windows WebView2 desktop app" />
    <img src="https://img.shields.io/badge/Privacy-local--first-35b27f?style=flat-square" alt="Local-first" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--only-663399?style=flat-square" alt="GPL-3.0-only license" /></a>
  </p>

  <p>
    <a href="#quick-start">Quick start</a> ·
    <a href="#highlights">Highlights</a> ·
    <a href="#how-it-works">How it works</a> ·
    <a href="#privacy">Privacy and security</a> ·
    <a href="VERSION.en.md">Version</a> ·
    <a href="#license">License</a> ·
    <a href="README.zh-CN.md">简体中文</a>
  </p>
</div>

<p align="center">
  <img src="static/assets/worker-00.png" alt="Pixel employee 1" width="42" />
  <img src="static/assets/worker-01.png" alt="Pixel employee 2" width="42" />
  <img src="static/assets/worker-02.png" alt="Pixel employee 3" width="42" />
  <img src="static/assets/worker-03.png" alt="Pixel employee 4" width="42" />
  <img src="static/assets/worker-04.png" alt="Pixel employee 5" width="42" />
  <img src="static/assets/worker-05.png" alt="Pixel employee 6" width="42" />
  <img src="static/assets/worker-06.png" alt="Pixel employee 7" width="42" />
  <img src="static/assets/worker-07.png" alt="Pixel employee 8" width="42" />
  <img src="static/assets/boss.png" alt="Office boss" width="45" />
</p>

<p align="center">
  <img src="preview.png" alt="Codex Pixel Office main view: pixel office, session desks, status counts, and chat sidebar" width="100%" />
</p>

> [!NOTE]
> Codex Pixel Office is an independently developed local tool. It is not an official OpenAI product. Monitoring only reads Codex session state that already exists on this machine. The model picker may run one read-only catalog query (`codex debug models --bundled`). Content is sent to Codex, and a session is created or continued, only when you send a message or use “叫人来加班”.

The office interface is in Simplified Chinese. The steps below quote the labels you will see on screen.

<a id="highlights"></a>

## ✨ Highlights

| | |
|---|---|
| **🏢 Live pixel office**<br>Every 2 seconds the page syncs recently active Codex sessions, and each session takes its own desk. | **🧭 Main sessions and sub-agents**<br>Main sessions use gold standard desks. Sub-agents use smaller teal desks, and the parent relationship is kept. |
| **🎬 Status-driven movement**<br>Writing, thinking, tool calls, waiting, and idle each pick different actions, bubbles, and paths. | **☕ Free roam and a boss NPC**<br>Employees can walk to the coffee area, the meeting area, and the whiteboard. The boss patrols the meeting room and shows short reactions. |
| **💬 Chat, streaming, and interrupt**<br>The sidebar continues the real session with `codex exec resume`. You can interrupt the current turn and keep the text already received. | **🧠 A model per session**<br>The picker merges the Codex bundled catalog with models seen in local sessions. The choice is remembered per session and applies only to later messages. |
| **🌙 叫人来加班**<br>Create a new Codex session, or search unarchived history and call that session back. | **⚡ Entrance and focus**<br>After a new or resumed session succeeds, the office refreshes and selects the colleague who just started. |
| **🖥️ Desktop and browser**<br>Linux uses GTK4 / WebKitGTK. Windows uses WebView2. A browser can also open the page through a Python backend with no third-party packages. | **🔒 Local-first boundary**<br>The server listens on loopback by default, opens the state database read-only, and the chat routes always reject clients that are not on this machine. |

<a id="quick-start"></a>

## 🚀 Quick start

### Requirements

- Python 3.11 or newer, and a local Codex data directory that contains `state_5.sqlite`.
- To continue a session or choose a model, install and sign in to the [Codex CLI](https://github.com/openai/codex). Status monitoring does not require the CLI executable.
- Linux desktop mode needs PyGObject, GTK4, and WebKitGTK 6.
- Windows desktop mode needs Windows 10/11, .NET Framework 4.6.2 or newer, the Microsoft Edge WebView2 Runtime, and pywebview from `requirements-windows.txt`.
- Browser mode’s status page uses only the Python standard library. The repository includes Bash, PowerShell, and CMD entry points.

> [!TIP]
> On Arch Linux, install the desktop libraries with `sudo pacman -S python-gobject gtk4 webkitgtk-6.0`. Windows 11 usually already includes WebView2. If it is missing, install the Evergreen Runtime from the [Microsoft WebView2 page](https://developer.microsoft.com/microsoft-edge/webview2/).

### 1. Windows desktop window

For a first install, double-click `install-windows.cmd`, or run this in PowerShell:

```powershell
.\install-windows.ps1
```

The installer picks an available Python 3.11+, checks WebView2, installs pywebview, and creates a Start menu shortcut for the current user. After that, launch it from the Start menu, or double-click `run-windows.cmd` at any time.

To run from source without a Start menu shortcut, install only the dependency:

```powershell
py -3 -m pip install -r requirements-windows.txt
```

Then double-click `run-windows.cmd`, or run:

```powershell
.\run-windows.ps1
```

Useful options:

```powershell
.\run-windows.ps1 --fullscreen
.\run-windows.ps1 --active-minutes 60
.\run-windows.ps1 --codex-home "$env:USERPROFILE\.codex"
```

`uninstall-windows.cmd` removes the Start menu shortcut. The installer does not copy the source tree. If you move the project directory, install the shortcut again. If Windows PowerShell blocks a `.ps1` file because of the execution policy, use the matching `.cmd` entry. A corporate group policy can still require an administrator to allow it.

### 2. Linux desktop window

From the project directory you already have:

```bash
cd codex-pixel-office
./run-desktop.sh
```

Useful options:

```bash
# Open fullscreen
./run-desktop.sh --fullscreen

# Show sessions updated in the last 60 minutes
./run-desktop.sh --active-minutes 60

# Use a different Codex data directory
./run-desktop.sh --codex-home /path/to/.codex
```

Install a launcher in the Linux application menu:

```bash
./install-desktop.sh
```

After installation, search the application launcher for **Codex Pixel Office** or **Codex 像素办公室**. Remove that menu entry with:

```bash
./uninstall-desktop.sh
```

The install script does not need root. It writes only to the current user’s XDG application and icon directories, and it does not copy or move the project source. The launcher stores the absolute path of the source directory, so do not move or delete the repository after installing.

### 3. Browser mode

Linux:

```bash
./start.sh
```

That opens <http://127.0.0.1:8765> by default. To skip opening a browser:

```bash
CODEX_PIXEL_NO_BROWSER=1 ./start.sh
```

Custom port or active window:

```bash
CODEX_PIXEL_PORT=9000 ./start.sh --active-minutes 60
```

On Windows, double-click `start-windows.cmd`, or run this in PowerShell:

```powershell
.\start-windows.ps1
```

To skip opening a browser:

```powershell
$env:CODEX_PIXEL_NO_BROWSER = "1"
.\start-windows.ps1
```

<a id="using"></a>

## 🎮 How to use

1. Click **叫人来加班** in the top bar. Give it a working directory to create a new session, or search and continue an older unarchived session. You can also start the task in the Codex CLI or the Codex app first.
2. A new or restored session appears at a desk on the next sync and is selected automatically.
3. Filter the team with **全部 / 主会话 / 子代理**. Drag the canvas or use the wheel to zoom.
4. Click a pixel employee to see the model, working directory, parent session, current activity, and last update time.
5. Send a message in the right-hand chat box to continue that employee’s original Codex session.

The chat box supports:

- `Enter` to send, and `Shift + Enter` for a new line.
- In the **叫人来加班** dialog, `Ctrl + Enter` or `⌘ + Enter` sends.
- Each session keeps its own chat transcript and input draft for this run of the app.
- A session runs only one message at a time, so two requests cannot modify it together.
- Each session can choose the model used by later messages. Transcripts, drafts, and model choices stay in the current application process.
- Theme, the free-roam switch, and the fixed desk map are stored in the browser `localStorage`.

<a id="states"></a>

## 🚦 States and actions

| State | How it is chosen | What the office shows |
|---|---|---|
| `working` | Reading a request, writing a reply, handling a tool result, or coordinating agents | Stays at the desk, typing, reading, or reviewing code |
| `thinking` | The latest event is reasoning or organizing a plan | Reads context, paces, works at the whiteboard, or joins a sync |
| `tool` | A terminal, file, browser, MCP, or other tool call is still unfinished | Stays at the desk, using a terminal, checking a server, or searching |
| `waiting` | Waiting for user input, an external result, a sub-agent, or the next turn | Goes to the meeting area, the coffee area, or waits at the desk |
| `idle` | Still inside the active window, but the session has not been updated for about 5 minutes. If the active window is shorter than 5 minutes, that window is the cutoff. After the cutoff the session is `idle` even if the rollout tail still shows an unfinished tool | Rests, stretches, drinks coffee, wanders, or naps |

Characters pick a new sub-action every 8 seconds from the session status, activity, parent relationship, and a stable random seed. Writing and tool-call states stay at the fixed desk. Thinking, waiting, and idle can leave for shared areas when **自由活动** is on.

<details>
<summary><strong>Actions and reactions</strong></summary>

- Work: typing, reading context, code review, using a terminal, checking a server, searching.
- Thinking: pacing, whiteboard work, sync discussion.
- Rest: coffee, stretching, napping, and wandering.
- Reactions: a new session arriving, returning from a break, an error or approval signal, and a completion celebration.
- Continuous movement: employees walk between desks and shared areas. If the status changes mid-walk, they turn around from the current position.
- Reduced motion: the page follows the system `prefers-reduced-motion` setting.

</details>

<a id="how-it-works"></a>

## 🧩 How it works

```mermaid
flowchart LR
    DB["~/.codex/state_5.sqlite"] -->|read-only session metadata| Service["Local Python service"]
    Rollout["rollout JSONL tail"] -->|collapsed to a public status| Service
    Service --> Sessions["GET /api/sessions"]
    Sessions --> UI["Pixel office web UI"]
    UI --> LinuxDesktop["Linux · GTK4 + WebKitGTK 6"]
    UI --> WindowsDesktop["Windows · pywebview + WebView2"]
    UI --> Browser["A current browser"]
    UI -->|you send a message| Chat["POST /api/chat · loopback only"]
    UI -->|create a session| NewChat["POST /api/chat/new · loopback only"]
    UI -->|interrupt this turn| Interrupt["POST /api/chat/interrupt · loopback only"]
    UI -->|search old sessions| History["GET /api/sessions/history · loopback only"]
    Chat --> Resume["codex exec resume"]
    NewChat --> Exec["codex exec"]
    Interrupt --> Resume
    Interrupt --> Exec
    History --> DB
    Resume --> Original["The original Codex session"]
    Exec --> Original
```

The backend opens unarchived sessions with SQLite in read-only mode, and it reads at most the last 1 MiB of each rollout JSONL file. The activity classifier emits only an allowed status and a short description. It does not send prompts, reasoning text, full commands, or tool arguments to the interface.

### Run modes

| Mode | How to start | Extra dependencies | When to use it |
|---|---|---|---|
| Linux desktop window | `./run-desktop.sh` | PyGObject, GTK4, WebKitGTK 6 | A Linux window, including a fullscreen boss view |
| Windows desktop window | `run-windows.cmd` | .NET Framework 4.6.2+, pywebview, WebView2 Runtime | A native window on Windows 10/11 |
| Application menu | Linux `install-desktop.sh`; Windows `install-windows.cmd` | The desktop dependencies for that OS | Launch from the system application menu |
| Browser | Linux `./start.sh`; Windows `start-windows.cmd` | No third-party Python packages for the status page | Development, a light look, or skipping the desktop libraries |

<a id="privacy"></a>

## 🔐 Privacy and security

> [!IMPORTANT]
> The service listens on `127.0.0.1` by default. Even if you bind the status page to `0.0.0.0` yourself, `/api/chat`, `/api/chat/new`, `/api/chat/interrupt`, `/api/chat/models`, and `/api/sessions/history` still accept requests only from a loopback client on this machine.

- `~/.codex/state_5.sqlite` is opened with a SQLite read-only URI and `query_only`.
- A rollout path must stay inside the configured `CODEX_HOME`, so the server will not read a file outside that directory.
- The interface shows the session title, directory, model, role, time, and the collapsed activity type.
- Chat output is filtered through an allowlist. Hidden reasoning, full commands, and tool arguments are not shown.
- Chat messages, request bodies, single event lines, and total output all have size limits.
- Interrupt stops the Codex process tree for the current turn. It does not roll back file edits, commands, or external actions that already finished before the interrupt.
- Defaults: one message up to 12,000 characters, at most 4 chats in flight globally, 10 minutes per turn, and at most 2 MiB of output.
- Codex CLI sign-in, approval policy, sandbox, and tool permissions are whatever the original session and this machine already use.
- The service does not add flags that bypass approval or the sandbox.
- Static responses include a Content-Security-Policy, deny framing, and turn off sensitive browser permissions.

> [!WARNING]
> `CODEX_PIXEL_HOST=0.0.0.0` exposes the **status page, which has no login and no TLS**, to other devices on the same network. That page can include session titles, working directories, and model names. Use it only on a network you trust. Do not expose it to the public internet.

<a id="configuration"></a>

## ⚙️ Configuration

| Setting | Default | Where it applies | Meaning |
|---|---:|---|---|
| `CODEX_HOME` / `--codex-home` | `.codex` under the user directory | All modes | Directory that contains `state_5.sqlite`, `sessions/`, and Codex configuration |
| `--active-minutes` | `30` | All modes | Show only unarchived sessions updated within this many minutes |
| `CODEX_PIXEL_CODEX_BIN` / `--codex-bin` | `codex` | All modes | Explicit path to `codex.exe`, `codex.cmd`, or another Codex CLI binary |
| `--fullscreen` | off | Desktop mode | Open the office fullscreen |
| `CODEX_PIXEL_HOST` | `127.0.0.1` | Browser mode | HTTP listen address |
| `CODEX_PIXEL_PORT` | `8765` | Browser mode | HTTP listen port |
| `CODEX_PIXEL_NO_BROWSER` | `0` | Browser mode | Set to `1` to skip opening a browser |
| `CODEX_PIXEL_WEBVIEW2_RUNTIME` | empty | Windows desktop | Directory of a WebView2 Fixed Runtime you supply. Usually leave this unset |

The recommended runtime is the system Evergreen WebView2 Runtime. If you use a Fixed Runtime, you are responsible for a version of at least `86.0.622.0`, and the directory must be on a local disk rather than a UNC or network path. WebView2 120 and later, on some Windows 10 setups, also needs the AppContainer read and execute permissions described in the [Microsoft distribution notes](https://learn.microsoft.com/microsoft-edge/webview2/concepts/distribution#known-issues-for-fixed-version).

You can also run the backend directly when you want the full command line:

```bash
python3 server.py --host 127.0.0.1 --port 8765 --active-minutes 30
```

<a id="api"></a>

## 🔌 Local API

| Method | Path | Purpose |
|---|---|---|
| `GET` / `HEAD` | `/api/health` | Whether the service is up and the session database is readable. The status is `degraded` when the database is unavailable. This route does not report chat availability |
| `GET` / `HEAD` | `/api/sessions` | Active sessions, parent links, status counts, and update times |
| `GET` / `HEAD` | `/api/sessions/history?q=&limit=` | Safe metadata for unarchived history. Loopback clients only |
| `GET` / `HEAD` | `/api/chat/models` | Codex models available on this machine. Loopback clients only |
| `POST` | `/api/chat` | Continue one Codex session and return an NDJSON stream. Loopback clients only |
| `POST` | `/api/chat/new` | Create a Codex session in a local working directory and return an NDJSON stream. Loopback clients only |
| `POST` | `/api/chat/interrupt` | Interrupt the running Codex request for this turn’s `request_id`. Loopback clients only |

These routes exist for the local UI. They are not a stable public API.

<a id="layout"></a>

## 🗂️ Project layout

```text
codex-pixel-office/
├── desktop_common.py        # Shared desktop server lifetime and smoke-test protocol
├── desktop_app.py           # Linux GTK4 / WebKitGTK shell
├── windows_app.py           # Windows pywebview / WebView2 shell
├── server.py                # Session parsing, local HTTP API, and the Codex chat bridge
├── static/
│   ├── index.html           # Office and chat sidebar markup
│   ├── styles.css           # Pixel UI, responsive layout, and animation
│   ├── app.js               # Session sync, character behavior, interaction, and streaming chat
│   └── assets/              # Office background, employees, boss, and status icons
├── packaging/               # Linux desktop-entry template
├── tests/                   # Backend, Linux/Windows desktop, and security-boundary tests
├── tools/                   # Pixel asset generator
├── install-desktop.sh       # Install the current user’s application-menu entry
├── run-desktop.sh           # Start the desktop window
├── start.sh                 # Linux browser mode
├── *-windows.ps1 / *.cmd    # Windows run, install, and uninstall entry points
├── requirements-windows.txt # Windows desktop dependency
└── VERSION.md               # Current version, compatibility, and version policy
```

<a id="develop"></a>

## 🛠️ Development and tests

Run the full test suite:

```bash
python3 -m unittest discover -s tests -v
```

Start the development server:

```bash
python3 server.py --port 8765 --open-browser
```

On a machine with a graphical display, run the desktop smoke test:

```bash
./run-desktop.sh --smoke-test
```

On a real Windows machine, run the WebView2 smoke test:

```powershell
.\run-windows.ps1 --smoke-test
```

Browser mode needs only the Python standard library. Pillow is required only when you regenerate or check the pixel assets:

```bash
python3 -m pip install Pillow
python3 tools/make_pixel_assets.py
python3 tools/make_pixel_assets.py --check-only
```

The current tests cover backend and desktop behavior, including a real GTK/WebKit page smoke test, the Windows WebView2 page-ready protocol, `codex.cmd` command resolution, Windows process-tree cleanup, loopback startup under a proxy environment, read-only SQLite on unusual paths, the session cache and concurrent refresh, chat lifetime and hard timeout, the model catalog, input limits, the loopback restriction, Host-header checks, and static path-traversal protection.

<a id="faq"></a>

## 🩺 FAQ

<details>
<summary><strong>The office has no employees</strong></summary>

Confirm that Codex has created a session, and that `CODEX_HOME` points at the right directory. By default only unarchived sessions updated in the last 30 minutes are shown. `--active-minutes 60` widens that window.

</details>

<details>
<summary><strong>Employees are visible, but messages cannot be sent</strong></summary>

Confirm that `codex --version` runs and that the Codex CLI is signed in. Chat is available only from the machine running the service. If that session already has a message in progress, a new request is rejected until it finishes.

</details>

<details>
<summary><strong>The desktop window says there is no display, or a component is missing</strong></summary>

On Linux, confirm that the session has a working Wayland or X11 display, and install PyGObject, GTK4, and WebKitGTK 6. On Windows, run `install-windows.cmd` and confirm that the Microsoft Edge WebView2 Runtime is installed. Browser mode works without those desktop libraries.

</details>

<details>
<summary><strong>Windows cannot find pywebview or WebView2</strong></summary>

Install or update the WebView2 Runtime from the [Microsoft page](https://developer.microsoft.com/microsoft-edge/webview2/), then run `install-windows.cmd` to check the environment, install pywebview, and create the shortcut. The app refuses to fall back to the old MSHTML engine, which cannot run the current frontend syntax.

</details>

<details>
<summary><strong>PowerShell says the execution policy blocked a script</strong></summary>

Double-click the matching `*-windows.cmd`, or run it from CMD. Those entry points set `ExecutionPolicy Bypass` for the current process. If a corporate group policy still blocks them, ask an administrator. Do not permanently lower the execution policy for the whole machine.

</details>

<details>
<summary><strong>Windows and WSL show different sessions</strong></summary>

Native Windows reads `%USERPROFILE%\.codex` by default. WSL reads `~/.codex` in the Linux home directory. Run the pixel office in the same environment that created the sessions. Mixing rollout paths from the other environment is not recommended.

</details>

<details>
<summary><strong>Port 8765 is already in use</strong></summary>

On Linux, use `CODEX_PIXEL_PORT=9000 ./start.sh`. In Windows PowerShell, use `$env:CODEX_PIXEL_PORT="9000"; .\start-windows.ps1`.

</details>

<a id="docs"></a>

## 📚 Documentation

| | |
|---|---|
| This page | English overview. GitHub shows it by default |
| [README.zh-CN.md](README.zh-CN.md) | The same overview in Simplified Chinese |
| [VERSION.en.md](VERSION.en.md) | Version, support, and stability (English) |
| [VERSION.md](VERSION.md) | 版本声明（简体中文） |
| [releases/v1.2.2.en.md](releases/v1.2.2.en.md) | v1.2.2 release notes (English) |
| [releases/v1.2.2.md](releases/v1.2.2.md) | v1.2.2 发布说明（简体中文） |

<a id="version"></a>

## 📌 Version and compatibility

The declared version is **v1.2.2**. Supported range, known limits, and the semantic-version rules are in [VERSION.en.md](VERSION.en.md). The Chinese statement is [VERSION.md](VERSION.md).

The project depends on Codex’s local `state_5.sqlite` and rollout JSONL layout. If a future Codex CLI changes those structures, the parser may need to change with it.

<a id="license"></a>

## 📄 License and brand

This project is released under the **GNU General Public License v3.0 only** (SPDX: `GPL-3.0-only`). You may use, study, modify, and distribute it under the terms of GPLv3. If you distribute a modified version or a derivative work, keep the corresponding copyright and license notices and provide the corresponding source code under GPLv3. The full terms are in [LICENSE](LICENSE).

Copyright © 2026 qianmo.

Codex, OpenAI, and related marks belong to their respective owners. This project is an independent tool. It is not affiliated with or endorsed by OpenAI.

---

<p align="center">
  <strong>The AI team’s work no longer has to stay inside a terminal you cannot see.</strong><br>
  <a href="README.zh-CN.md">简体中文</a>
</p>
