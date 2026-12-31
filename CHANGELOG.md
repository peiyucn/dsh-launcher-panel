# Changelog

All notable changes to this project will be documented in this file.

English | [简体中文](CHANGELOG.zh-CN.md)

## [0.4.8] - 2026-12-31

### Fixed

- Source mode now builds the checkout with the official client profile without requiring Apple signing certificates, so starting dsh from source no longer fails at the Computer Use helper step.

## [0.4.7] - 2026-11-20

### Fixed

- With no dsh installed, the panel no longer reports `✓ dsh is up to date`; it shows `ℹ dsh is not installed yet`, so Start installs dsh as expected. A `dsh.pkgPath` recorded on another machine is no longer treated as a reachable folder on macOS and Linux.
- The install location is recorded in `dsh.pkgPath` / `dsh.srcPath` only when you pick a custom folder. Choosing the default location leaves them empty, so the launcher-managed location keeps following this machine; a recorded location that does not exist here is ignored and cleared on the next Start instead of warning on every Start.

## [0.4.6] - 2026-11-18

- The **DeepSeek API Status** card lays the API entries out as pills in a left column and keeps a single `Last checked` block in a right column, separated by a divider; the label and time are on separate lines. The card reports one time for the whole card instead of one per model row.
- The account balance stays on a single line, so a long balance or error message no longer wraps character by character.
- No other user-perceivable changes: internal tooling and lint moved to the shared baseline.

## [0.4.5] - 2026-11-14

- The **DeepSeek API Status** card monitors the official **chat service** again: a `DeepSeek Chat` row shows its status and last-read time, incidents that affect it are listed with the model incidents, and clicking the row opens chat.deepseek.com in the configured browser. The chat section's file-upload and search services stay out of the card.

## [0.4.4] - 2026-11-14

- The **DeepSeek API Status** card now monitors only the model APIs: the search/fetch API rows and the chat-service section (with its `Open chat` link) are gone, and only incidents that affect a model API are reported. Each model gets its own row with the time its status was last read.
- The delete button is disabled while a launcher-managed instance is running, matching the edit button; detected read-only instances can still be removed while their process runs.

## [0.4.3] - 2026-11-05

- Fixed: a detected (read-only) instance can now be removed from the panel even while its dsh process is running; removal only drops the launcher's record and never stops or touches that process (previously it asked the user to stop an instance the launcher does not manage).

## [0.4.2] - 2026-11-05

- **dsh 0.2.2 support**: the source checkout is pinned to the latest official release tag (fresh clones check it out automatically; an old launcher-managed checkout switches to the tag automatically when no instance is running), update checks now compare HEAD against the tag, and the version label no longer shows -N-gsha.
- Since dsh 0.2.2 the launcher verifies **Node >= 24.9** before starting and stops with an upgrade hint when it is older (earlier dsh lines still allow Node 22); the README requirement is updated accordingly.

## [0.4.1] - 2026-11-03

- The **DeepSeek API Status** section is expanded by default when the panel opens; it can still be collapsed with the section header.
- No other user-perceivable changes: internal refactor of the detected-instance support. Process listing and dsh command-line matching are shared in one module, the launch token and package/version of a detected dsh are resolved in a single process scan, and the read-only state is extracted from the runtime state machine. Behaviour and settings are unchanged.

## [0.4.0] - 2026-11-03

- **Detected instances**: the `+` menu and the `Detect Running dsh` command scan once (on demand) for dsh web servers on this machine that the launcher did not start, such as a systemd, docker or manually started install. Selected servers become read-only instances: the launcher observes them and opens their Web UI in a new tab, and never starts, stops, restarts or updates them. The launch token is resolved automatically from the process (systemd journal, docker logs or a redirected log file), with no configuration; when it cannot be resolved the tab still shows the running state and explains why. Detected instances can be renamed and deleted; the panel shows their own package path and dsh version. In a Remote-SSH window the Web UI opens through VS Code's port forwarding, so the tab reaches the remote host rather than the local machine. **Copy takeover info** opens a Markdown preview of a token-free briefing (and copies the same text) for handing the instance to an agent that converts it into a launcher-managed instance.
- dsh is now detached from the VS Code extension host: reloading or closing the window no longer stops a running server. Use Stop in the panel or the command palette to end it.
- New `dsh.packageImportMethod` setting (default `copy`): pnpm installs dsh's files as independent copies instead of hardlinks. On machines where security software filters file access, hardlinked files can be much slower to open, which delays each Stop→Start; the copy layout avoids that per-open overhead at the cost of a little extra disk space. Changing the setting takes effect on the next Start: the same version is reinstalled in place with the new method (keep the terminal open; skipped while another instance is running); if it fails, deleting the install folder and starting again recovers with a clean install. The **Reinstall dsh (apply install method)** command forces it immediately. **Upgrading from 0.3.x triggers this one-time conversion on the first Start** (the old install was hardlinked, the new default is copy): this is expected and normal — keep the terminal task open until it finishes, then Start continues as usual.

## [0.3.7] - 2026-11-03

- Start in pkg mode is faster: the launcher runs the installed dsh CLI directly instead of going through `pnpm exec`, and an already-installed start no longer probes pnpm or runs `pnpm --version`. In testing the removed packaging layer cost 1.8–2.3 seconds per start and up to about 7 seconds on a full boot.
- The first readiness probe now runs immediately, so a server that is already answering is detected without waiting an extra poll interval (up to 0.5 seconds per start).
- Source mode no longer runs a second `git describe` during the same start.
- Each Start records per-stage timings in the launcher log (`start: preflight/prepare/profile/server spawned/settled`), so a slow start can be attributed to the launcher, the profile, or dsh itself.

## [0.3.6] - 2026-11-01

- The DeepSeek status section is now titled **DeepSeek API Status**. Its status-page link moved into the section header as an arrow icon right after the title; the account row no longer carries it.
- Expanding the card now shows the official **chat-service** section: `chat-service`, `file-upload-service` and `search-service` each report their live status, and chat-service incidents appear with the other warnings.
- A new **Open chat** button (chat icon) opens `chat.deepseek.com` in the configured browser, putting the free DeepSeek chat one click away from the panel.
- Development dependencies (minimatch, qs, glob) were upgraded to patched versions. They are not part of the packaged extension, so there is no user-perceivable change.

## [0.3.5] - 2026-10-31

- Stop no longer asks for confirmation. A server the launcher started but does not track in this window (for example after a VS Code reload) is now identified by its command line and stopped directly — this also fixes cases where confirming the old dialog left the server running. A port held by a process that cannot be identified as the instance's DSH server is not killed: the reason is reported in the panel and activity log instead.
- Stop reacts immediately: the button and status line show "Stopping…" on click, and the instance state switches to stopping before the process scan.
- The panel console's startup output now contains only the current launch; with `dsh.clearServerLogOnStart` off, earlier runs no longer leak into it.
- Periodic plugin chatter (model listings) is filtered from the console and the launch token is masked; the complete text stays in the instance's `server.log`.

## [0.3.4] - 2026-10-27

- The panel console and its log files now follow each instance: a tab shows only that instance's launcher activity and startup output. Each instance owns `logs/instances/<id>/client.log` and `server.log`, and Clear only clears the current instance. Extension-wide events (install, update, detection, window activity) stay in the shared `logs/client.log`.
- Each VS Code window keeps its own active instance. Switching the active instance in another window no longer changes this window's tab; `dsh.activeInstance` is only the initial value for a newly opened window.
- Stop on an instance whose server was adopted or whose port is held by a process the launcher did not start now asks for confirmation before killing that process; previously it could kill the port owner silently.
- Update and setup failures now show up in the activity feed and as error messages instead of being silently dropped, and a terminal step that hangs is reported after 15 minutes instead of holding the start/update lock for the rest of the session.
- The status bar menu now lists every instance (name, port, state, home) with per-instance actions Open / Start / Restart / Stop / Make Active. New commands `dsh.instance.start`, `dsh.instance.stop` and `dsh.instance.restart`; `dsh.instance.open` accepts an instance id.
- Unexpected exits now report the exit code and the log path, and a startup error no longer leaves the panel stuck at Starting.
- A failed panel refresh no longer reports Stopped or disables Start: it keeps the last known instances and shows an unknown status. Refreshes are coalesced, so slow probes no longer pile up.
- A source checkout path with a trailing separator or surrounding whitespace is now recognised on Windows.
- The activity feed and launcher logs are bounded (line length, line count and file size), and the instance-brand bundle is written atomically and never overwrites files it does not own.

## [0.3.3] - 2026-10-26

- The panel console now shows only each launch's startup output. A running dsh no longer keeps filling it with its periodic plugin log lines (model listings and similar); the complete log stays in the instance's `server.log`, linked from the panel.
- `dsh.pkgPath`, `dsh.srcPath`, `dsh.nodePath`, `dsh.runMode` and `dsh.port` are machine-local settings and are no longer synchronized between machines. A `dsh.pkgPath` left over from another machine whose drive does not exist here is ignored in favour of the managed location.

## [0.3.2] - 2026-10-26

- A first run no longer gets stuck when VS Code has not registered the extension's settings yet (typically right after installing or updating it without reloading the window). The `Default` instance stays usable and the panel warns that a window reload is needed to save it, instead of showing an empty instance list and then refusing to create one with "already used".
- Start now works with pnpm 12: its npm package ships a native `pnpm.exe`, so on Windows the pnpm shim points at that executable instead of a Node script. The launcher runs it directly, and also accepts `%~dp0`-style, unquoted and relative shim paths. When pnpm really cannot be launched, it says why and suggests reinstalling pnpm instead of reporting a registry/network failure.

## [0.3.1] - 2026-10-26

- The starting status no longer mentions Web UI.

## [0.3.0] - 2026-10-25

- The launcher can manage multiple DSH instances. Each instance has its own DSH home and profile, and the launcher assigns its Web UI port (`Default` keeps 3080). Tabs start/stop/open instances and can create, edit or delete them; deleting an instance never deletes DSH data. Existing single-instance settings migrate to a `Default` instance.
- New setting `dsh.instanceBrand` (default on) shows the instance name under the official DeepSeek Harness wordmark in the Web UI, in the current DSH language. The launcher maintains a tiny local client bundle in each instance profile; there is no manual plugin installation.
- A fresh install can start from an empty `~/.dsh`: the first Start initializes the target profile before launching the instance.
- The panel got a visual refresh: framed sections, a borderless Settings area, a collapsed DeepSeek section, and the DSH Launcher Panel naming.

## [0.2.17] - 2026-10-22

- No user-visible changes: this release only bumps a development-time dependency that is not shipped inside the extension, to clear Dependabot alerts.

## [0.2.16] - 2026-10-21

- The "DeepSeek API Status" card now names each API service recognizably: DeepSeek's new Search and Fetch API services appear as `search` and `fetch` instead of two identical `api` rows, and model services use one consistent form (`deepseek-v4-pro`, `deepseek-v4.1-flash`).
- The status bar whale's menu now opens with a one-line summary of the current run — state, run mode, dsh version and, while the server is up, its web address — above the actions.

## [0.2.15] - 2026-10-02

- No user-visible changes: this release only bumps development-time dependencies that are not shipped inside the extension, to clear Dependabot alerts.

## [0.2.14] - 2026-09-30

- Starting in pkg mode works again. The launcher resolved `pnpm` to the bare name and spawned that directly, which Windows cannot run — Node's `spawn` does not expand `PATHEXT`, so it only ever finds a real `.exe`. Start therefore failed instantly, leaving just "no process id was reported" with an empty server log. `pnpm` is now resolved to a **launchable path**: a real `.exe` when there is one, otherwise the `.cmd` shim unwrapped to the Node entry it wraps.
- "Check updates" in pkg mode reads the registry again — it had the same bare-name problem and so always came back as a failure.
- The loading overlay is just the spinner: the "Loading…" line under it is gone (it stays as the accessible name, so screen readers still announce it).
- The spinner is neutral grey instead of blue, matching dsh's own `StateDot` colour.

## [0.2.13] - 2026-09-27

- Checking for updates in source mode no longer downloads anything — it lists the release tags and compares commits, so it stays fast however far behind the checkout is.
- Update checks and source-mode updates report what they are doing: a failure says why instead of a bare "Update check failed", a slow GitHub or npm answer no longer counts as a timeout, and the release-tag fetch is announced before it starts.
- When git fails because it still points at a local proxy you have closed, the panel names that dead proxy instead of giving a vague network error.
- Start is more reliable: it stays disabled while an update runs; it no longer goes through a shell, so a path containing a space works and `dsh.nodePath` is only ever a path; and a log folder that cannot be created now reports the failure instead of leaving the panel on "Starting…".
- Update no longer overwrites a `package.json` the launcher did not write — pointing `dsh.pkgPath` at your own project could lose that project's scripts and dependencies.
- The activity log no longer shows question marks and boxes when a stop finds a process that already exited.
- The panel recovers from a failing action. A command that threw used to leave the panel on stale data, and could leave Check updates greyed out for the rest of the session; the failure is now reported in the activity log and the panel refreshes anyway.
- Spinners no longer turn forever: a "checking" or "loading" row that threw before finishing used to keep its spinner running until VS Code was reloaded.
- Chinese public holidays are off-peak in full, following the updated rule (previously only weekends were, so a holiday on a weekday showed as Peak). The 2026 calendar ships with the extension.

## [0.2.12] - 2026-09-13

- The Dashboard's run-mode switch (pkg / src) is now a pair of ordinary pill buttons instead of two round icon buttons: the selected mode is filled with the accent colour, matching the rest of the panel's buttons.
- The dsh version is written the same way everywhere in the panel, as `v<version>`: in source mode the version row no longer carries the `dsh-` prefix (it shows `v0.1.2-rc.1` or `v0.1.2-rc.1-99-g76fda72`, matching pkg mode), and the Update button and activity log read `v<version>` too.

## [0.2.11] - 2026-09-12

- No user-visible changes: this release only updates build-time dependencies. The extension behaves exactly as 0.2.10.

## [0.2.10] - 2026-09-10

- The Dashboard's loading animation is now DeepSeek Harness's own dot-matrix style: the status dot while starting, installing or stopping, the in-progress mark in the console, and the panel's opening loading state.
- Check updates / Update now recognises a stable dsh release that follows the same version's release candidate (0.1.5 after 0.1.5-rc.1) instead of reporting dsh as up to date.
- When the server exits before opening its port without printing anything, the console now explains that the configured Node cannot run dsh's CLI (Node 24.0/24.1 — dsh needs Node 22.18+ or 24.2+) and what to do.
- Source mode on macOS/Linux needs a C toolchain (current dsh builds a native helper); the README's Environment section says so.
- The README no longer claims that dsh's minimal mode does not work on Windows — current dsh supports it.

## [0.2.9] - 2026-09-04

- The DeepSeek API status card and balance query no longer stop working after dsh rewrites its credential store: the API key is found again even when the default model is switched away from DeepSeek.

## [0.2.8] - 2026-09-04

- Start no longer overwrites a foreign package.json: when `dsh.pkgPath` points at a folder of your own that has dsh installed, the launcher leaves its manifest alone (it only ever writes its own install manifest).

## [0.2.7] - 2026-09-04

- pkg mode starts the installed dsh as-is: the channel (`dsh.npmChannel`) only decides what to install on first run and what the Update button targets — switching channels no longer reinstalls or downgrades at Start, and starting works offline.
- Start no longer stalls on a background reinstall that could fail on registry issues and block a working install.

## [0.2.6] - 2026-09-03

- Source mode shows an honest version: `git describe` output (e.g. `dsh-v0.1.2-rc.1` or `dsh-v0.1.2-rc.1-99-g76fda72`) instead of the checkout manifest's version, which only changes when a release is cut.
- Source-mode updates pin the newest official `dsh-v…` release tag (resolved straight from git: fetch that one tag, then a detached checkout) instead of `git pull` on master; the update check compares the checkout against that tag.
- Source mode detects when a checkout moved past its last build (the commit hash in dsh's own client build record vs. HEAD) and prompts to rebuild — previously only dependency changes triggered a rebuild, so a tag switch could serve stale web-client artifacts.
- Settings renamed for clarity: `dsh.mode` → `dsh.runMode`, `dsh.channel` → `dsh.npmChannel`, `dsh.path` → `dsh.srcPath`; values stored under the old keys migrate automatically on activation.
- `dsh.npmChannel` now accepts `alpha` (`latest` / `next` / `alpha`); it is an npm-only setting — source mode ignores it and always tracks the newest official release tag.
- Settings are ordered by relevance in the Settings UI.

## [0.2.5] - 2026-09-02

- Release-audit fixes: Stop no longer force-kills whatever owns the port when a tracked server exists (avoids taking down unrelated apps); the dsh version row no longer flashes a placeholder during first-run installs; a failed status refresh no longer unlocks the Check-updates button early or mislabels Start as "Install & Start"; concurrent busy operations each clear only their own spinner.
- The Browser dropdown now supports keyboard navigation (arrow keys / Home / End, Enter picks).
- Error messages mask user paths consistently (install/clone progress keeps full paths so you can see where things land).

## [0.2.4] - 2026-09-02

- The Dashboard visual style now follows the official DSH design style.

## [0.2.3] - 2026-09-01

- Added the `dsh.autoOpenBrowser` setting (Settings UI, default on): when off, Start no longer opens a browser tab automatically — keep your existing tab (the official page shows a reconnect prompt after a restart). The Start button's "New Tab" click still opens one per `dsh.browser`.

## [0.2.2] - 2026-08-29

- The launcher follows dsh 0.1.2-alpha.1's one-time-token web URL without breaking older versions: it extracts the token from the server output and probes both URLs, preferring the plain URL when the running dsh serves it and falling back to the token URL when the plain one answers 401 (a valid token answers with a 303 cookie-minting redirect, which the probe stops at and the browser completes) — previously the panel stayed on Starting forever and the browser never opened; the token is only used to open the browser and never shown in the status bar or panel URL.
- Source mode runs `pnpm run clean` before building (when the checkout provides the script): after a git pull upgrades a checkout to a version that removed packages, stale `lib/` leftovers no longer break the build with missing-export errors; the clean step is skipped for older checkouts without the script and a failed clean warns but does not block the build.
- A failed update check is reported as failed instead of "up to date": when the registry lookup or `git fetch` cannot run (for example a network timeout), the panel console now says "Update check failed" rather than wrongly claiming dsh is current.

## [0.2.1] - 2026-08-26

- The status bar shows the whale icon only (no "DSH" text) and opens a quick-pick command menu on click: Open Web UI / Open Dashboard / Stop while running, Open Dashboard / Stop while starting or installing, Start & Open Web UI / Open Dashboard when stopped, plus Open Settings.
- The whale artwork is Twemoji's spouting whale (Twitter, Inc., CC-BY 4.0 — see NOTICE) shown as a monochrome silhouette with the eye and a belly band punched through: consistent in the activity bar, the status bar icon font and the marketplace icon; the view title is plain "DSH WebUI" text.
- While starting or installing, the spout above the whale pulses between two animation frames every 150 ms (replacing the braille dots).
- Fixed: the status bar item no longer paints its text in the brand blue only — on themes with a blue status bar the text was invisible. When the server is running it now uses its own blue background with white foreground (theme colors `dsh.statusBar.runningBackground` / `dsh.statusBar.runningForeground`, overridable per theme), keeping readable contrast on every theme.

## [0.2.0] - 2026-08-23

- Source mode: a freshly cloned checkout is set up (`pnpm install` + build) automatically — the extra "Setup now?" prompt right after the clone is gone (existing checkouts still ask before being set up).
- Source mode builds the web UI with dsh's official client profile, so the top-left shows the same DeepSeek Harness brand as the packaged dsh instead of "DSH Local Build <commit>"; a checkout built before this change is rebuilt once automatically.
- The managed dirs (package/source/logs) now default to `<home>/.dsh-launcher-panel` (`%USERPROFILE%\.dsh-launcher-panel` on Windows) instead of the platform data dir (`%LOCALAPPDATA%` / Library/Application Support / XDG data home), where enterprise policies can block writes; the pkg install folder is named `package`, mirroring the `source` checkout.
- Choosing the install location on first install now writes it into `dsh.pkgPath` / `dsh.path` even when the default location is chosen, so the actual path is visible in Settings and stays pinned if the managed default ever changes.
- The DeepSeek pricing pill follows the updated peak/off-peak rule: weekends (Beijing time) are billed at the off-peak rate all day, effective 2026-08-23 00:00 Beijing time.
- Stop now terminates in-flight setup commands (clone / install / build); stopping during a start no longer deadlocks later starts or briefly reports the server as running.
- Added a `DSH Launcher Panel: Stop` command so the server can also be stopped from the command palette.
- Source mode reuses an existing deepseek-harness checkout when the chosen install location already is one, instead of trying to clone into it; a non-empty, non-checkout folder now fails with a clear message.
- pkg mode refuses to install dsh into a folder that already contains other files, so pointing `dsh.pkgPath` at an existing project can no longer overwrite its manifest.
- The panel now distinguishes Installing (first-run setup) / Starting / Stopping states, driven by an explicit server lifecycle state machine (the internal `starting`/`stopRequested` flags are gone).
- pkg run mode (default) installs dsh into a launcher-managed directory via `pnpm install` and runs `pnpm exec dsh web`, approving build scripts non-interactively (the same thing npm does by default). npx was dropped because npm's peer resolver hangs on dsh's dependency graph.
- Source mode clones deepseek-harness automatically into a managed directory (`dsh.path` is an optional override) and runs it via tsx.
- On the first install with no location configured, the user can pick the default or a custom folder (`dsh.pkgPath` / `dsh.path`); the install path is only shown once a location is chosen.
- The panel shows status + dsh version (with Update and Check update buttons) + the install location (labeled `package` or `source` by mode) + data together at the top (the separate Requirements card is gone); node and launcher versions sit at the bottom.
- The Start button reads "Install & Start" when dsh isn't installed yet.
- Update is unified across modes (pkg reinstalls the latest, source pulls the checkout).
- Log files live in the managed `logs` folder alongside the package/source dirs (previously under %TEMP%).
- When pnpm is missing, Start installs it automatically without prompting; the DeepSeek API Status card shows model names without the trailing "api".
- Fixed: source-mode setup counts as "starting"; Stop during setup is honoured; `--no-open` is decided from the exact version being run.
- Tests are TypeScript (run via tsx against the source directly).

## [0.1.5] - 2026-08-20

- dsh ≥ rc.8 passes `--no-open`, keeping the panel's `dsh.browser` choice as the only opener (rc.8 opens the system browser on its own).
- Added `dsh.channel` (`latest` / `next`) so npx can follow the prerelease channel — rc.8 is published to `next`; set it to `next` to run rc.8 via npx.
- Update checks report network failures in the console instead of silently showing "no update".

## [0.1.4] - 2026-08-19

- Dashboard: both log files (launcher activity + server output) now appear as masked, clickable paths with their sizes, and the Clear button clears both.
- Added a `debug on/off` pill next to the Console title (source mode only) that toggles `dsh.sourceDebug` (`NODE_DEBUG=module`); module-loading noise is filtered out of the console and shown as a periodic count, with full detail kept in the server log.
- Added `dsh.clearServerLogOnStart` (default on) so each launch starts with a fresh server log instead of accumulating across runs.
- Requirements card now shows Node and DSH only (npm version removed — it always ships with Node).
- DeepSeek API Status card shows a Peak / Off-peak pricing pill (computed in UTC; tooltip shows local times).
- Start waits for the web server to actually serve a page before opening the browser, avoiding a blank tab, and reports how long it took once ready.
- Network-unreachable installs fail fast with a clear message; npx uses `--loglevel=http` so downloads stream into the console.
- Unified all spinners to the same braille dot-matrix style; activity entries are structured (busy flag) instead of string-matching icon characters.
- Log files now live in `%TEMP%\dsh-launcher-panel\` as `client.log` (launcher activity) and `server.log` (server output), keeping the lock-prone server log separate and shortening the paths shown in the panel.
- Panel title is now "🐳DSH WebUI: Dashboard".
- Fixed: the balance query parses `.credentials.yaml` in flow style (`{ KEY: value }`) as well as block style, so it no longer reports "no key" after model settings are re-saved.
- Fixed: Stop now interrupts an in-flight start (it was previously ignored while starting), and stopping kills the whole process tree on Windows so the server cannot restart on its own.
- Added a unit test suite (`npm test`, Node's built-in test runner) covering the path-masking, credential-parsing and status-parsing helpers.

## [0.1.3] - 2026-08-17

- Fixed: the balance query now reads the DeepSeek API key from every location dsh does (env, `.credentials.yaml`, `.env`), so it no longer reports "no key" when dsh is already configured.
- Code cleanup: removed dead code and enabled stricter compiler flags.

## [0.1.2] - 2026-08-17

- Balance button: secondary style and instant feedback (disabled + "querying…" + a console log with the result).
- Removed the unused `dsh.host` setting; the extension always targets 127.0.0.1, where dsh binds.
- Docs: added a panel screenshot and corrected the source-run and update descriptions.

## [0.1.1] - 2026-08-16

- The "Starting…" status now reads "Starting DeepSeek Harness Web UI…".
- Removed pop-up notifications for the DSH Update action; results now appear only in the panel console.
- Improved the extension description and search keywords.

## [0.1.0] - 2026-08-16

- Initial release: start DeepSeek Harness (dsh) from VS Code and open its web UI.
- Dashboard panel with live server status, console log, DeepSeek API status, and account balance.
- npx / source run-mode toggle: asks before restarting a running server, and stays in sync with the dsh.mode / dsh.path settings.
- dsh detection via npx (npm) or a local git clone (source), with one-click checkout setup.
- DSH Update (git pull) for source checkouts.
- Built-in / external browser choice for the web UI.
- Hidden console on Windows to avoid cmd window flashes.
