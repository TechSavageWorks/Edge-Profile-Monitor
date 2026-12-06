<p align="center">
  <img src="docs/images/logo.png" width="112" alt="Edge Profile Monitor logo: an arrow from a grey monitor to a red monitor on a dark tile">
</p>

<h1 align="center">Edge Profile Monitor</h1>

<p align="center"><b>Each Microsoft Edge profile's new windows open on the monitor, and in the spot, where that profile's last window was.</b></p>

<p align="center">
  <a href="https://github.com/TechSavageWorks/Edge-Profile-Monitor/releases/latest"><img src="https://img.shields.io/github/v/release/TechSavageWorks/Edge-Profile-Monitor?label=latest&color=1765c5" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0b1f43" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/.NET%20Framework-4.8-0b1f43" alt=".NET Framework 4.8">
  <img src="https://img.shields.io/badge/code-signed-08b9f2" alt="Code-signed">
</p>

<p align="center">
  <a href="#download">Download</a> · <a href="#getting-started">Get started</a> · <a href="#features">Features</a> · <a href="#updates-and-settings">Updates</a> · <a href="#development">Development</a>
</p>

## Features

Edge Profile Monitor is for people who keep several Edge profiles (work, personal, a client) on different monitors and are tired of new windows opening on top of whichever Edge window was used last.

<table>
  <tr>
    <td width="33%" valign="top"><h3>🖥️ Right monitor</h3>A profile's new window opens on the monitor where that profile's last window was.</td>
    <td width="33%" valign="top"><h3>📐 Right spot</h3>Same position and size, or maximized if the last one was.</td>
    <td width="33%" valign="top"><h3>👤 Per profile</h3>Each Edge profile remembers its own place, learned as you use it.</td>
  </tr>
  <tr>
    <td valign="top"><h3>🤚 Stays out of the way</h3>Leaves open windows, session restore and tabs you drag out where they are.</td>
    <td valign="top"><h3>⏸️ Tray and pause</h3>Runs in the notification area; pause it or hide the icon any time.</td>
    <td valign="top"><h3>📦 Portable and signed</h3>One signed <code>EdgeProfileMonitor.exe</code>, no installer, no admin rights.</td>
  </tr>
</table>

### How it places windows

- **Learns by watching:** whenever you use, move, resize, maximize or restore a profile's Edge window, it remembers that monitor, position and size for that profile.
- **Moves before you see it:** a new window is moved to the right monitor while Edge is still creating it, so it appears there in the first place. If Edge puts it back, it's fixed as soon as it shows.
- **Never fights you:** windows already open when it starts are left alone, and so are windows that open together (Edge restoring a session) and tabs dragged out into a new window.
- **Missing monitor:** if the saved monitor isn't connected, the window opens wherever Edge puts it.

### Options window

- **Remembered profiles:** each profile with its monitor (or "not connected") and window size or "maximized". Profile names are read from Edge's window titles.
- **Paused**, **Start with Windows** and **Show icon in the system tray** tick boxes, and **Forget positions** to clear everything it learned.

## Download

<p>
  <a href="https://github.com/TechSavageWorks/Edge-Profile-Monitor/releases/latest"><b>⬇️ Get the latest release</b></a> · <a href="https://github.com/TechSavageWorks/Edge-Profile-Monitor/releases">All releases</a>
</p>

| File | What it is |
| --- | --- |
| `EdgeProfileMonitor.exe` | The program. Portable: put it anywhere and run it. Signed with Azure Artifact Signing. |
| `SHA256SUMS` | Hash of the program. |

## Requirements

- Windows 10 or 11.
- .NET Framework 4.8 (built into current Windows 10 and Windows 11).
- Microsoft Edge with more than one profile is where it helps.

## Getting started

1. Put `EdgeProfileMonitor.exe` in a folder you'll keep and run it. The options window opens the first time.
2. Tick **Start with Windows** if you want it running all the time.
3. Click into each profile's Edge window once, on the monitor you want it on. It shows up under **Remembered profiles**.
4. Open a new window from any profile: it lands where that profile's last window was.

## How to use

- **Open the options:** double-click the tray icon, or right-click it and pick **Options…**. With the tray icon hidden, run `EdgeProfileMonitor.exe` again.
- **Change where a profile opens:** just move or maximize that profile's window where you want it; the new place is remembered.
- **Pause:** tick **Paused** in the options, or pick **Paused** in the tray menu. Nothing is moved or remembered while paused.
- **Start over:** click **Forget positions** in the options.
- **Quit:** **Exit** in the tray menu, or **Exit program** in the options. **Close** only hides the options window.

## Updates and settings

Edge Profile Monitor doesn't check for updates or update itself. To update, quit it, replace `EdgeProfileMonitor.exe` with the one from the latest release and run it again. Your remembered positions are kept.

| What | Where |
| --- | --- |
| Settings and remembered positions | `%APPDATA%\EdgeProfileMonitor\config.json` |
| Start with Windows | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, value `EdgeProfileMonitor` |

## Troubleshooting

- **A new window still opens on the wrong monitor:** the profile may not be remembered yet. Click into that profile's window once, then check it's listed under **Remembered profiles**, and that **Paused** is off.
- **A profile shows "not connected":** the monitor it was saved on isn't attached. Use that profile's window on another monitor to remember the new place.
- **Can't find the tray icon:** run `EdgeProfileMonitor.exe` again to open the options window, then tick **Show icon in the system tray**.
- **Windows reopened by Edge at startup aren't moved:** that's on purpose; session restores are left as Edge lays them out.

## Development

Read [AGENTS.md](AGENTS.md) first. The repository standard is in [docs/REPOSITORY_STANDARDS.md](docs/REPOSITORY_STANDARDS.md).

Install the .NET SDK (`winget install Microsoft.DotNet.SDK.8`), then build:

```bat
src\build.bat
```

or

```bash
dotnet build src/EdgeProfileMonitor.csproj -c Release
```

**Release:** in GitHub, **Actions → Release → Run workflow**, and enter a version such as `1.1.0`. The workflow builds, signs and publishes `EdgeProfileMonitor.exe` and `SHA256SUMS`.
