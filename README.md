<p align="center">
  <img src="assets/agent-pets.svg" width="240" height="220" alt="Claude, Codex, and Antigravity connected by curved two-way arrows" />
</p>

[![CI](https://github.com/danyiimp/codex-mcp-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/danyiimp/codex-mcp-bridge/actions/workflows/ci.yml)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

<p align="center">
  <a href="https://www.npmjs.com/package/@minhspark/codex-mcp-bridge"><img src="https://raw.githubusercontent.com/buidangminh23/codex-mcp-bridge/analytics/stats-npm-version.svg" height="20" alt="npm" /></a>
  <a href="https://www.npmjs.com/package/@minhspark/codex-mcp-bridge"><img src="https://raw.githubusercontent.com/buidangminh23/codex-mcp-bridge/analytics/stats-npm-downloads.svg" height="20" alt="npm downloads" /></a>
  <a href="https://www.npmcharts.com/compare/%40minhspark%2Fcodex-mcp-bridge?minimal=true"><img src="https://raw.githubusercontent.com/buidangminh23/codex-mcp-bridge/analytics/stats-npm-downloads-month.svg" height="20" alt="npm downloads / month" /></a>
  <br />
  <a href="https://github.com/buidangminh23/codex-mcp-bridge/network/dependents"><img src="https://raw.githubusercontent.com/buidangminh23/codex-mcp-bridge/analytics/stats-used-by.svg" height="20" alt="Used by repositories (GitHub)" /></a>
  <a href="https://skills.sh/buidangminh23/codex-mcp-bridge/codex-bridge"><img src="https://skills.sh/b/buidangminh23/codex-mcp-bridge?label=skills.sh" height="20" alt="skills.sh installs" /></a>
  <a href="https://buidangminh23.github.io/codex-mcp-bridge/"><img src="https://raw.githubusercontent.com/buidangminh23/codex-mcp-bridge/analytics/stats-github-views.svg" height="20" alt="GitHub views / source window" /></a>
  <a href="LICENSE"><img src="https://raw.githubusercontent.com/buidangminh23/codex-mcp-bridge/analytics/stats-npm-license.svg" height="20" alt="license" /></a>
</p>

Connect **Claude, Codex, and Antigravity** through MCP. Send work between native Desktop conversations or use independent CLI background workers.

Supports Windows, macOS, and Linux. Native Desktop integration supports Windows and macOS.

Adds persistent session creation in both directions, project/model/effort and permission controls, and recovery tools for uncertain requests. A combined MCP server registers directly with Codex and Claude Code.

**Install from GitHub (no CCS or package-registry login required):**

```bash
npm install -g github:danyiimp/codex-mcp-bridge#v1.18.0-csb.1
```

The combined server is registered with `cross-session-bridge-install` as described in [Standalone Cross Session Bridge](#standalone-cross-session-bridge). The original bridge entrypoints are still available.

https://github.com/user-attachments/assets/98b23989-826f-4d7d-9dcb-ad7dd2739095

## Release notifications

To receive new release notifications, open [this repository](https://github.com/danyiimp/codex-mcp-bridge), select **Watch → Custom → Releases**, then click **Apply**. Choose GitHub or email delivery in your [notification settings](https://github.com/settings/notifications).

Starring the repository or downloading/installing a package does not subscribe you to release notifications. Notifications do not update your installed copy; follow the installation instructions to update.

[View release notes](https://github.com/danyiimp/codex-mcp-bridge/releases).

## Installation

### Package — npm

The repository-linked copy is [@danyiimp/codex-mcp-bridge](https://github.com/danyiimp/codex-mcp-bridge/packages)
on npm.pkg.github.com. The npmjs.com package `@minhspark/codex-mcp-bridge` belongs to the original project; install this package from GitHub using the command above when registry authentication is unavailable.
GitHub's npm registry requires authentication with a classic token with read:packages,
even for public packages. Authenticate locally and never commit a token:

```bash
npm login --scope=@danyiimp --registry=https://npm.pkg.github.com --auth-type=legacy
npm install -g @danyiimp/codex-mcp-bridge --registry=https://npm.pkg.github.com
```

Then follow the platform registration and verification instructions below.

[Windows](#windows-powershell) · [macOS](#macos-terminal) · [Linux / WSL](#linux--wsl-bash) · [Claude Code registration](#register-claude-code) · [Verify](#verify-the-installation) · [Troubleshooting](#troubleshooting)

Choose the mode for the conversations you want to connect:

| Platform | Mode | Required clients |
|---|---|---|
| Windows / macOS | Native Desktop tasks | Signed-in Codex Desktop and a Claude **Code** session in Claude Desktop |
| Linux / WSL | CLI / app-server | Signed-in Codex CLI and a running Claude Code CLI session |

The bridge requires **Node.js 22+**; Node 24 LTS is a suitable starting point. If Node is already managed by a version manager, use that installation. Install the bridge under the same OS user as the clients. A global npm install does not require cloning this repository.

For Desktop mode, install [Codex Desktop](https://developers.openai.com/codex/app) and [Claude Desktop](https://claude.com/download), sign in, and save the intended local project in Codex Desktop. Open that same directory in Claude Desktop's Code tab. A normal Claude chat is not a Code session.

Managed local connections use a Rust supervisor on Windows, macOS and Linux (x64 and arm64). Node.js runs the tools. Source installs use Node.js when the executables are absent. Existing connections switch supervisors when the MCP host reconnects. See [upgrading and selecting a supervisor](REFERENCE.md#upgrading-an-install-you-already-have).

### Windows (PowerShell)

Install Node.js and Codex CLI under the same Windows account.

Open a **new PowerShell window** so it receives the updated PATH, then run:

```powershell
node --version
npm.cmd --version
codex.exe --version
codex.exe login
npm.cmd install -g github:danyiimp/codex-mcp-bridge#v1.18.0-csb.1
$env:CODEX_EXE = (Get-Command codex.exe).Source
codex-native-relay-install.cmd --desktop-tasks
codex-mcp-bridge-install.cmd --desktop-tasks
$env:CODEX_BRIDGE_DESKTOP_TASKS = "1"
claude-mcp-bridge-install.cmd
```

The `.cmd` suffix selects npm's Windows launchers without changing PowerShell's execution policy. `CODEX_EXE` must point to the real `codex.exe`, not an npm `.ps1` shim. If WinGet is unavailable, install [App Installer](https://learn.microsoft.com/en-us/windows/package-manager/winget/) or use the vendors' installers.

Continue with [Claude Code registration](#register-claude-code), then [verification](#verify-the-installation).

### macOS (Terminal)

With [Homebrew](https://brew.sh/) installed:

```bash
brew install node@24
export PATH="$(brew --prefix node@24)/bin:$PATH"
node --version
npm --version
npm install -g @openai/codex@latest github:danyiimp/codex-mcp-bridge#v1.18.0-csb.1
codex --version
codex login
codex-native-relay-install --desktop-tasks
codex-mcp-bridge-install --desktop-tasks
CODEX_BRIDGE_DESKTOP_TASKS=1 claude-mcp-bridge-install
```

Run the command directly in an interactive terminal. It installs the package, applies Claude/Codex/Antigravity settings, and verifies the background relay. Windows installs into `%APPDATA%\npm` without administrator rights. Existing permissions, project grants, custom settings, and disabled services are preserved.

For native handoffs on Windows and macOS, sign in to both Desktop apps. Send from your project in Codex Desktop or Claude Desktop's **Code tab**. Codex tasks and folders can be created on the first send. For work sent to Claude, keep a Code session open in the project folder: messages go directly to it. The shared Claude chat connector uses a separate local app-server route.

Setup supplies a missing Codex CLI. Install and authenticate Claude Code and `agy` separately for their workers; CLI authentication is separate from Desktop sign-in.

[Windows setup](docs/new-windows-setup.md) · [macOS setup](docs/new-macos-setup.md) · [Project permissions](docs/project-onboarding.md)

### Independent background workers

Codex ↔ Claude, Codex ↔ Antigravity, and Claude ↔ Antigravity workers communicate through a per-user service, even while Desktop apps are closed or unresponsive. Workers use separate CLI sessions and require an authenticated provider, a running service, and an authorized project.

- MCP tools: `worker_status`, `list_workers`, `send_to_worker`, `read_worker_delivery`.
- Terminal: `worker-relay status`, `worker-relay list`, `worker-relay send`, `worker-relay read`.
- Authorize a selected project with `bridge-projects allow-project <absolute-project-path>`.

On Windows, add `.cmd` to terminal commands. Provider quotas and tool permissions still apply. [Worker setup and authorization](docs/project-onboarding.md)

### Manage work across computers

Use [`send_to_fleet_session`](REFERENCE.md#cross-machine-ai-sessions) to start new work in a Codex Desktop task on another computer, or to continue an idle or running session by its `sessionId`. Keep the original `requestId` for retries. An active session can receive a distinct follow-up from its verified sender once the previous delivery is confirmed. The dashboard's memory setting applies only to queued worker jobs.

Run `worker-relay dashboard` inside the local project to open the operator dashboard. Add an existing macOS/Linux remote Codex profile with `worker-relay dashboard --host mac`. Run the same command again to reopen the dashboard. From a source checkout use `node scripts/worker-relay.mjs dashboard`. The dashboard listens on loopback, and the coordinator keeps scheduling when its browser windows close.

Create a job with one or more sequential steps. Auto prefers this computer when a worker is ready and the OS reports at least 2 GiB of memory available to the worker. Other eligible computers are ranked by available RAM. Adjust the memory floor beside the machine list while the dashboard is running. Set the startup floor with `--min-free-gib`. Pin a job to a machine, change its destination while queued, or cancel the remaining queued steps. An active step finishes on the machine that accepted it. Later steps receive earlier results and can move when the two working trees are clean at the same Git revision. Share any required artifacts separately. Interrupted deliveries keep their original receipt ID for recovery.

Install this version of the bridge and set up the background relay on each worker. Each checkout needs an existing project grant and the same Git origin. Test the configured SSH alias using the operator's key and verified host key. For Windows SSH targets or multiple custom checkout mappings, use `worker-relay dashboard --config /path/to/fleet.json` with a local configuration:

```json
{
  "version": 1,
  "hosts": [
    { "id": "laptop", "sshHost": "laptop", "platform": "darwin", "cwd": "/Users/<user>/project" },
    { "id": "workstation", "sshHost": "workstation", "platform": "win32", "cwd": "D:\\Projects\\project" }
  ]
}
```

Open a new Bash terminal so fnm's shell setup loads, then run:

```bash
eval "$(fnm env --use-on-cd --shell bash)"
fnm install 24
fnm default 24
fnm use 24
node --version
npm --version
npm install -g @openai/codex@latest github:danyiimp/codex-mcp-bridge#v1.18.0-csb.1
codex login
curl -fsSL https://claude.ai/install.sh | bash
export PATH="$HOME/.local/bin:$PATH"
claude --version
CODEX_BRIDGE_DESKTOP_TASKS=0 claude-mcp-bridge-install
```

Start `claude` once and complete sign-in, then exit back to the shell. Register the forward bridge below, then reopen Claude or reconnect its MCP server:

```bash
bridge_root="$(npm root -g)/@danyiimp/codex-mcp-bridge"
claude mcp add --scope user codex-bridge \
  -e CODEX_BIN="$(command -v codex)" \
  -e CODEX_BRIDGE_DESKTOP_TASKS=0 \
  -e CODEX_BRIDGE_AUTOSTART=1 \
  -e CODEX_BRIDGE_THREAD_POLICY=roots \
  -e CODEX_BRIDGE_ALLOWED_ROOTS="$HOME" \
  -- "$(command -v node)" "$bridge_root/src/mcp-supervisor.mjs" index.mjs
```

Use an existing writable project under your home directory, or replace `$HOME` in the allowed roots with the intended project directories. Keep both CLI clients running under the same Linux user. The bridge starts its local app-server on demand; no native relay installer is needed. This mode does not provide native Desktop project assignment. WSL and Windows have separate paths and client registrations; use the Windows instructions to connect Windows Desktop tasks.

### Register Claude Code

**Claude Desktop configuration and Claude Code's MCP registry are separate.** If the sending Code session does not have `codex-bridge`, register it below. These are first-registration commands; if `claude mcp get codex-bridge` already returns an entry, preserve its custom environment and access settings when updating it.

Install the Claude Code CLI if `claude --version` is unavailable. The [official setup guide](https://code.claude.com/docs/en/setup) provides these native installers:

**Windows PowerShell:**

```powershell
irm https://claude.ai/install.ps1 | iex
```

**macOS / Linux:**

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Open a new terminal after installation. Linux users who completed the preceding section are already registered. For **Windows Desktop mode**:

```powershell
$bridgeRoot = Join-Path ((npm.cmd root -g).Trim()) '@danyiimp/codex-mcp-bridge'
$nodeBin = (Get-Command node.exe).Source
$codexBin = (Get-Command codex.exe).Source
claude mcp add --scope user codex-bridge `
  -e "CODEX_BIN=$codexBin" `
  -e CODEX_BRIDGE_DESKTOP_TASKS=1 `
  -e CODEX_BRIDGE_AUTOSTART=0 `
  -e CODEX_BRIDGE_THREAD_POLICY=roots `
  -e "CODEX_BRIDGE_ALLOWED_ROOTS=$env:USERPROFILE" `
  -- $nodeBin (Join-Path $bridgeRoot 'src/mcp-supervisor.mjs') index.mjs
```

For **macOS Desktop mode**:

```bash
bridge_root="$(npm root -g)/@danyiimp/codex-mcp-bridge"
claude mcp add --scope user codex-bridge \
  -e CODEX_BIN="$(command -v codex)" \
  -e CODEX_BRIDGE_DESKTOP_TASKS=1 \
  -e CODEX_BRIDGE_AUTOSTART=0 \
  -e CODEX_BRIDGE_THREAD_POLICY=roots \
  -e CODEX_BRIDGE_ALLOWED_ROOTS="$HOME" \
  -- "$(command -v node)" "$bridge_root/src/mcp-supervisor.mjs" index.mjs
```

These examples allow projects under the current user's home. For projects elsewhere, supply their actual absolute directories, separated by `;` on Windows or `:` on macOS/Linux. `--scope user` makes the registration available across projects; it does not override the allowed roots.

### Verify the installation

```bash
codex-bridge-setup --check
worker-relay status
```

On Windows use `codex-bridge-setup.cmd --check` and `worker-relay.cmd status`. The first command checks saved settings; the second checks the independent service and CLI readiness.

Check native connections with the tools available inside each client:

| Client | Status tool |
| --- | --- |
| Claude Code | `codex_bridge_status` |
| Codex | `claude_bridge_status`, `native_relay_status` |
| Codex / Claude with Antigravity | `antigravity_bridge_status` |
| Antigravity | `agent_bridge_status` |

Confirm a reply on each route used. Saved configuration alone does not verify live delivery.

## Standalone Cross Session Bridge

The combined server is a separate MCP entrypoint in this package. A regular Claude Code installation with its default `~/.claude` configuration is enough; CCS is not required. If CCS is installed, the bridge discovers its profiles and lets you select one explicitly. The upstream entrypoints and the platform setup above remain available. On macOS and Windows, install the native relay using the platform instructions, ensure the `claude` CLI is installed and signed in, then register the combined server for both clients:

```bash
cross-session-bridge-install --both
```

In PowerShell use `cross-session-bridge-install.cmd --both`. `--codex` or `--claude` registers just one side; add `--remove` to undo that registration. The installer discovers the real Codex and Claude executables and records their absolute paths, so a restricted MCP `PATH` does not change which clients run. You can set `CODEX_EXE` and `CLAUDE_BIN` to explicit executable paths before installation. Reconnect the `cross-session-bridge` MCP server in existing Codex and Claude Code tasks, then call `bridge_status` to check `apiVersion`, capabilities and `autoReload`.

From a Codex Desktop task, call `create_claude_session` with an absolute project `cwd`, a `message`, and a stable `request_id`. It starts a persistent native Claude Code background session and returns its `sessionId`. Choose `model` (`fable`, `opus`, `sonnet`, `haiku`), `effort` (`low`, `medium`, `high`, `xhigh`, `max`), and `permission_mode` (`manual`, `acceptEdits`, `plan`, `dontAsk`, `bypassPermissions`) when needed. The default permission mode is `manual`; explicit `bypassPermissions` requires a verified full-access Codex caller. Claude must already trust the project. Use `profile: "default"` for a normal installation, `"CLAUDE_CONFIG_DIR"` when that environment variable selects another Claude configuration, or `"CCS:<profile-name>"` for a discovered CCS profile. CCS profiles launch through `ccs <profile-name>`, preserving CCS routing and account environment. `mcp_mode: "none"` skips the new session's external MCP servers.

To make an installed CCS profile the local default, run the installer with `CROSS_SESSION_BRIDGE_CLAUDE_PROFILE=CCS:work`. Omitted `profile` on create and read then selects that profile; an explicit `profile` still overrides it. The installer records the CCS executable and any `HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY` and `NO_PROXY` variables (including lowercase forms) from its shell into the Codex MCP registration, because GUI-launched workers do not necessarily inherit shell proxy settings. Run the installer again after changing those local proxy settings. CCS remains optional for installations that use the default Claude profile.

Read a new session with `read_claude_session(target=sessionId, cwd=..., profile=...)`; continue its live conversation with `send_to_claude_session` using the exact ID. `get_claude_request(cwd=..., request_id=...)` recovers an uncertain creation without starting another session. The request ID is scoped to the calling Codex task and canonical project directory. Reading returns bounded text and native status separately; acceptance is not task completion. Attach interactively with the returned command if the session needs a user decision.

From Claude Code, `create_oai_session` creates a persistent Codex Desktop task; `read_oai_session` and `get_oai_request` recover its result, and `send_to_oai_session` continues it. The bridge starts these tasks with full access (`approval_policy: never`, `danger-full-access` sandbox, network enabled), so give them work you intend to run with those permissions. Pin `model` and `effort` on creation or follow-up when appropriate. Claude's own sessions keep the permission mode selected at creation.

### One shared process for every Claude session and Codex thread (macOS)

Claude Code and Codex start each MCP server once per session or loaded thread, so the stdio registration above costs a node supervisor and worker in every one of them (about 65–150 MB of RSS each). `src/bridge-daemon.mjs` serves all of them from one process on two private Unix sockets in `~/.local/share/cross-session-bridge/`: `daemon.sock` for Claude sessions and `codex-daemon.sock` for Codex threads. Each caller runs only `scripts/bridge-shim.py` (a few MB of Python). Run the daemon under launchd with `KeepAlive` and the same environment the stdio registration had (`CLAUDE_BIN`, `CODEX_BIN`, `CCS_BIN`, `CROSS_SESSION_BRIDGE_CLAUDE_PROFILE`, proxy variables), then register the shim:

```toml
# ~/.codex/config.toml
[mcp_servers.cross-session-bridge]
command = "/usr/bin/python3"
args = ["/path/to/codex-mcp-bridge/scripts/bridge-shim.py", "cross-session-bridge"]
```

```sh
claude mcp add --scope user cross-session-bridge -- /usr/bin/python3 /path/to/codex-mcp-bridge/scripts/bridge-shim.py
```

A Claude session is identified by the shim's parent pid and its `CLAUDE_CONFIG_DIR`, verified against that profile's session registry exactly as the stdio worker verified its own parent. A Codex tool call is still attributed to its thread by the host's `x-codex-turn-metadata` and checked against the thread's rollout. A thread's Claude reply address is a peer entry under its own shim's pid, so it disappears with the thread, and replies are forwarded into that thread only. When the source changes, the daemon exits once nothing is in flight, saves each bound thread's reply address and receipts, and restores them when the shims reconnect to the restarted daemon. Calls in flight during a restart fail and are never resent.

`codex-native-relay` stays a stdio companion launched by Codex Desktop (`<bundled node> src/mcp-supervisor.mjs native-relay-companion.mjs`). Codex Desktop accepts a client on its native tools pipe only when that process, its parent and its grandparent carry the vendor's code signature; a daemon started by launchd is refused with `dynamic_app_tools_peer_rejected reason=untrusted-process-ancestry`.

This combined entrypoint has been verified on macOS with Claude Code's native `--background` support. The original upstream CLI/app-server mode remains documented for Linux/WSL; the combined Desktop task path needs the native Desktop relay.

## Use

- **Claude → Codex** — “Start a new Codex task in this project and review the changes.”
- **Codex → Claude** — “Send this brief to Claude Desktop in this project. Start a Code session if needed.”
- **Split a job:** “Split this work across Claude, Codex and Antigravity.” In any of the three apps, the agent calls [`plan_work`](REFERENCE.md#split-work-across-agents), shows who does what on which model, then sends each part. Reviews go to a different agent than the author when one has quota, and tasks that change the same files run one after another. After a failure or a poor result, the agent plans again with what happened, and the task moves to another account or a stronger model when the rules allow it.
- **Background work:** “Send this task to a Claude worker in this project.”
- **Another computer:** from an existing AI session, use [`send_to_fleet_session`](REFERENCE.md#cross-machine-ai-sessions) to send new work to a new Codex task in the mapped project, or pass `sessionId` to continue related work. To inspect a particular Codex Desktop task from Codex, use [`remote_codex` over SSH](REFERENCE.md#codex-to-codex-over-ssh).

Native Desktop handoffs can create a missing directory inside the sender's verified project and record workspace trust for that exact folder. Codex checks the saved local project before creating the task. Claude receives work only in a session that is already open in the exact folder; the bridge never creates one. Set `prepareProject: false` to require an existing Codex destination. Project restrictions and app permissions still apply. [First-send options](docs/daily-handoffs.md#first-send)

Antigravity Desktop can send and receive in a conversation with multiple folders. The first folder in the conversation is its working directory. The bridge checks that the local inventory and live Antigravity metadata agree on the project and the ordered folders. Every folder must be registered in the project. Additional folders do not expand the set of eligible destinations.

For automatic delivery to Antigravity Desktop, use `create_antigravity_conversation` to start a new conversation in the project (with optional `model` and `title`), or `list_antigravity_conversations` and `send_to_antigravity_conversation` to continue an existing Desktop conversation (including one that is still running; the message is queued into the running turn) on the model it already uses. Antigravity may not run the model you ask for; `modelApplied` on the receipt says whether it was confirmed. The native sidecar sends the message directly. Keep the request ID and pass `waitSec` or check `read_antigravity_delivery` for the reply. Inside Antigravity Desktop or CLI, use `agent_bridge_status` to verify the sender before a return handoff. Native tool approvals still apply.

Antigravity App replies stay in their App conversation. Independent workers return separate delivery receipts.

Continue unfinished work in its original conversation. If delivery times out or is uncertain, inspect the original receipt before sending again. [Daily handoffs](docs/daily-handoffs.md)

## ChatGPT plugin

```text
[From Claude Code · my-app · edit coordination]

## Goal
Avoid conflicting edits while Claude Code patches `src/export.ps1`.

## Task
1. Do not modify `src/export.ps1` or `README.txt` until told otherwise.
2. Write any unsaved edits to those files to disk now.

## Reply format
Exactly one line: `DONE — changed: <files>` or `DONE — no changes`.
```

## Important behavior

- Desktop mode uses the native relay and the apps' permissions; it does not fall back to an external app-server.
- Account switches are checked before delivery. Missing identity or incompatible permissions block sending.
- Access settings are preserved on reinstall. Review allowed workspaces before enabling the bridge.
- CLI/app-server setup, all tools, and advanced settings are in the [reference](https://github.com/danyiimp/codex-mcp-bridge/blob/main/REFERENCE.md).

## Update

```bash
npm install -g github:danyiimp/codex-mcp-bridge#v1.18.0-csb.1
```

Supervisor-based installs reload compatible updates when idle. Older installs or changed MCP settings need a one-time reconnect; see [upgrade instructions](https://github.com/danyiimp/codex-mcp-bridge/blob/main/REFERENCE.md#upgrading-an-install-you-already-have).

On Windows use `codex-sites-connector.cmd` and a Windows project path. Open the printed pairing URL, enter the confirmation code from the connector if the page asks for it, and select **Connect this computer**. Never open a pairing link that someone else sent you. Keep Codex Desktop and the connector running.

The hosted service stores account/connector identifiers, prompts, and returned results; its operator, Bui Dang Minh, can access these records. Disconnecting revokes access but does not erase history or stop dispatched tasks. Request deletion through [support](https://github.com/buidangminh23/codex-mcp-bridge/issues) without posting private content publicly. Availability follows [OpenAI's Sites access rules](https://help.openai.com/en/articles/20001547-hosting-a-plugin-with-chatgpt-sites).

### Optional workflow skill

Install the hosted workflow's Markdown instructions with:

```bash
npx skills add buidangminh23/codex-mcp-bridge --skill codex-bridge
```

Use `npx.cmd` on Windows. The skill requires the hosted plugin and a paired connector; it does not install the local bridges.

## Troubleshooting

Rerun the installation command to update, or `codex-bridge-setup` to repair settings. Use `--dry-run` to preview changes and `--check --json` to inspect configuration. Add `.cmd` on Windows.

| Error / symptom | What to check and how to fix it |
|---|---|
| `node`, `npm`, or a bridge command is not found | Open a new terminal. Check `node --version` and `npm --version`. On Windows run `Get-Command node.exe` and `npm.cmd prefix -g`; the global prefix must be on PATH. On macOS/Linux run `command -v node` and `npm prefix -g`; its `bin` directory must be on PATH. Reload your Node version manager's shell setup if used. |
| `EBADENGINE`, missing `WebSocket`, or Node older than 22 | Switch to Node 24 with the installer/version manager above, reinstall the bridge under that Node, then refresh MCP registrations that reference an old executable. |
| PowerShell says `npm.ps1` or an installer script cannot be loaded | Use `npm.cmd` and the bridge installer's `.cmd` command shown above. For Codex use `codex.exe`; keep machine execution policies unchanged. |
| `EACCES` on macOS/Linux | Use a user-owned Node version manager, then reinstall globally under that Node. See npm's [permission error guide](https://docs.npmjs.com/resolving-eacces-permissions-errors-when-installing-packages-globally/). |
| `EPERM`, `EBUSY`, or a file is in use on Windows | Let active work finish, close the process named in the error if it owns the package files, and retry the same npm command. Check the reported path's permissions or security-software event if it persists. |
| `E404` for the bridge | Check the exact package name `@danyiimp/codex-mcp-bridge`. Run the registry checks below; a private mirror may not contain the package. |
| `ETIMEDOUT`, `ECONNRESET`, DNS, proxy, or certificate errors | Run the registry checks below. Correct the configured proxy or use the CA certificate supplied by the network administrator. Keep TLS verification enabled. |
| Claude installer returns HTML, `403`, or a curl error | Use the alternatives and error-specific fixes in [Claude Code installation troubleshooting](https://code.claude.com/docs/en/troubleshooting). |

## Documentation

```bash
npm config get registry
npm ping
npm view @danyiimp/codex-mcp-bridge version --registry=https://npm.pkg.github.com
npm cache verify
```

## Optional active-install statistics

The package and usage badges above refer to the upstream project. This fork keeps its separate release workflow.

Usage reporting is **off by default**. Use `codex-mcp-bridge telemetry status` to inspect it, or `telemetry enable` / `telemetry disable` to change it. Reports include a random installation ID, UTC day, version, and OS; no chats, paths, accounts, or credentials. Versions after 2.13.0 send them to `bridge-stats.minhspark.com`, a Cloudflare Worker with a D1 database ([source](https://github.com/buidangminh23/codex-mcp-bridge/tree/main/sites/bridge-stats)), which publishes only aggregate counts and deletes reports after 90 days. Versions up to 2.13.0 keep reporting to the previous service until you update. `DO_NOT_TRACK=1` or `CODEX_BRIDGE_TELEMETRY=0` disables reporting.

Start with `codex doctor` for Codex installation problems and `claude doctor` for Claude Code. Then inspect the MCP registrations and the status tools in [verification](#verify-the-installation).

| Error / symptom | Fix |
|---|---|
| `codex binary not found`, `ENOENT`, or Windows `EINVAL` during registration | Locate the actual executable. Set `CODEX_EXE` before rerunning the installer: PowerShell `$env:CODEX_EXE = (Get-Command codex.exe).Source`; macOS/Linux `export CODEX_EXE="$(command -v codex)"`. On Windows, do not point it at `codex.ps1` or `codex.cmd`. |
| Tools appear in Claude Desktop but not in its Code task | Complete the separate [Claude Code registration](#register-claude-code), then reconnect `/mcp` in that Code session. |
| Installer refuses an entry with custom access/timeout settings | Keep those settings. Update only the existing entry's `command` and `args` to the values printed by the installer, then reconnect. |
| Desktop task still reports `app-server` | Rerun `codex-mcp-bridge-install --desktop-tasks`; set `CODEX_BRIDGE_DESKTOP_TASKS=1` in the separate Claude Code registration too. Refresh the reverse registration with the same setting and reconnect the actual sending task. |
| Relay is installed but unavailable | Open Codex Desktop and reconnect `codex-native-relay`. Check `codex mcp get codex-native-relay` and the in-task `native_relay_status`; a registered entry alone is insufficient. |
| `RELAY_THREAD_UNCONFIGURED` | Rerun `codex-native-relay-install --desktop-tasks` without `--no-bootstrap` to create the missing executor. |
| macOS `untrusted-code-signing-identity` or `NATIVE_DELIVERY_UNCONFIRMED` | Inspect the client logs and the installer's `relay runtime:` line. Rerun the relay installer with Codex Desktop installed; if runtime detection fails, set `CODEX_NATIVE_RELAY_NODE` to the actual app-bundled runtime. Relaunch the companion after active work finishes. Inspect any original delivery before retrying. |
| Linux says native relay unavailable | Use the Linux CLI setup with `CODEX_BRIDGE_DESKTOP_TASKS=0` on both registrations. Native Desktop relay support is Windows/macOS only. |
| No Claude sessions or no matching saved project | Keep the intended Code session open under the same OS user. In Desktop mode, use a Claude Desktop Code session and an existing saved Codex project with the exact local path. Check both clients are signed in. |
| `NOT AUTHORIZED` / workspace refused | Inspect `CODEX_BRIDGE_ALLOWED_ROOTS` and `CODEX_BRIDGE_THREAD_POLICY`. Add the intended writable project path to the relevant registration and reconnect; retain unrelated restrictions. |
| Account identity unavailable / changed | Complete sign-in in the intended clients and recheck their status. Desktop routing requires supported local account identity; API-key or unsupported credential storage is not a substitute. See [account requirements](https://github.com/danyiimp/codex-mcp-bridge/blob/main/REFERENCE.md#switching-desktop-accounts). |
| Runtime is stale or update pending | Check the configured installation path and `autoReload` status. Active calls and unresolved deliveries defer a reload. Let them finish; reconnect once for legacy registrations or changed environment variables. |
| Task is “open in another application” | For Desktop tasks, use the native mode above. For CLI/app-server tasks, let the owning turn finish and release its subscription before opening elsewhere. |
| CLI mode cannot connect after reboot | Check `codex_bridge_status`, the configured endpoint, and whether autostart is enabled. The CLI setup uses `ws://127.0.0.1:8791`. If manually starting `codex app-server --listen ws://127.0.0.1:8791`, first confirm no server already owns that endpoint. |
| CLI server says the model needs a newer Codex | Update Codex, then restart the specific old app-server after its active work finishes. Updating files does not replace an already running process. |
| Send timed out / reply unconfirmed | Read the original task or delivery receipt before retrying. A timeout does not cancel the task, and retrying can send it twice. |

For unresolved failures, [open an issue](https://github.com/danyiimp/codex-mcp-bridge/issues) with the OS, Node/bridge/client versions, the failing command, and the relevant redacted status/error. Leave out tokens, credentials, and private conversations. More detail is in the [technical reference](https://github.com/danyiimp/codex-mcp-bridge/blob/main/REFERENCE.md#troubleshooting).

## Development

```bash
npm ci
npm test
```

On Windows, use `node --test --test-concurrency=2` (also avoids npm versions that reject forwarded flags). CI tests Node 22 and 24 on Linux, macOS, and Windows. Tests use isolated fixtures and do not spend model quota. Upstream telemetry reporting is disabled.

[Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [MIT license](LICENSE)
