# Edge Profile Monitor standing instructions

## Standing release rules

Follow the [shared release standard](https://github.com/TechSavageWorks/.github/blob/main/docs/CROSS_AGENT_HANDOFF.md#standing-release-rules) for every release. Where this app ships on Windows, build, validate, sign as required, publish, and verify its Windows release before starting the related README, tour, screenshots, or demo. Required release metadata stays in the release path. For apps without a Windows deliverable, ship the primary deliverable first.

Reduce runner wait, reuse only matching verified results, cache pinned dependencies and compiler outputs where safe, and run independent work in parallel. Aim for 5–8 minutes from release start to verified publication where feasible, without skipping required tests, signing, or platform checks.

Read first: this file, then [docs/REPOSITORY_STANDARDS.md](docs/REPOSITORY_STANDARDS.md) (the shared TechSavage1989 repository standard, identical in every app repo; change it everywhere or nowhere). Where they differ, this file wins.

## What this is
Edge Profile Monitor is a small Windows tray app that opens each Microsoft Edge profile's new windows on the monitor, and in the spot, where that profile's last window was. Windows 10/11, .NET Framework 4.8, one portable signed `EdgeProfileMonitor.exe`.

## Layout
- `src/Program.cs` entry point (single instance), tray icon, the `Watcher` (WinEvent hooks on Edge windows) and the options window.
- `src/Core.cs` settings (`%APPDATA%\EdgeProfileMonitor\config.json`), Start with Windows (HKCU Run value `EdgeProfileMonitor`) and the Edge window placement logic.
- `src/Native.cs` Win32 P/Invoke.
- `.github/workflows/release.yml` builds, signs (Azure Artifact Signing) and publishes.
- `docs/` the shared standard and `docs/images/logo.png` (converted from `src/app.ico`).

## Build
- `dotnet build src/EdgeProfileMonitor.csproj -c Release` (or `src\build.bat` on Windows).
- Release: Actions > Release > Run workflow with a version such as `1.1.0`. Assets are `EdgeProfileMonitor.exe` and `SHA256SUMS`; don't rename them.

## Rules
- Profiles are told apart by the window's AppUserModelID; the profile name shown is only guessed from the title, for display.
- Windows already open at start, session-restore bursts and tabs dragged out are never moved.
- The mutex `Local\EdgeProfileMonitor.Single` and event `Local\EdgeProfileMonitor.Show` let a second launch open the running copy's options window; keep them.
- Docs-only changes don't bump the version or publish anything.

## Cloud agent handoffs

For Claude Code and Codex Cloud, follow the [shared handoff standard](https://github.com/TechSavageWorks/.github/blob/main/docs/CROSS_AGENT_HANDOFF.md). Record approved project scope in the issue or draft PR before editing. Push small, reviewed checkpoints during the work and before long builds; include actual test results, blockers, and the next step. Have one writer per task branch, and preserve this repository’s existing release rules. The GitHub checkpoint captures pushed work only.
