<div align="center">

# ORBIT GAMING Free Analyzer

**Five performance metrics. One compact, two-line overlay.**

See your frame rate and system usage while you play. Free Analyzer runs from the Windows system tray and displays the overlay when a supported game is in focus.

<a href="https://github.com/LynkinGustavo/Orbit-Free-Analyzer-Releases/releases/latest/download/OrbitFreeAnalyzer-0.1.11-win-x64-Setup.exe"><img alt="Download the latest Windows x64 installer" src="https://img.shields.io/badge/Download%20for%20Windows%20x64-173E76?style=for-the-badge&amp;logo=github&amp;logoColor=white"></a>

[Latest release](https://github.com/LynkinGustavo/Orbit-Free-Analyzer-Releases/releases/latest) · [SHA-256 checksum](https://github.com/LynkinGustavo/Orbit-Free-Analyzer-Releases/releases/latest/download/SHA256SUMS.txt) · [All releases](https://github.com/LynkinGustavo/Orbit-Free-Analyzer-Releases/releases)

</div>

## What you can monitor

- **FPS** shows the frame rate reported through PresentMon.
- **GPU and CPU** show processor utilization.
- **RAM and VRAM** show system and graphics memory usage.

The overlay supports light and dark themes and uses continuous bars for the four utilization metrics. Choose the top or bottom of your screen, adjust the scale from 50% to 150%, or hide the overlay without closing the app. Your preferences are saved locally.

## System requirements

| Component | Requirement |
| --- | --- |
| Operating system | Windows x64 with support for .NET 10. The runtime is included. |
| Graphics | Compatible Windows GPU counters and DXGI or NVIDIA NVML for GPU and dedicated VRAM readings. |
| Frame rate | Access to Windows performance tracing for PresentMon 2.6.0. Some standard accounts lack this permission. |
| Internet | Required for downloads and update checks. Monitoring works offline. |

## Install or update

1. Download the [latest installer](https://github.com/LynkinGustavo/Orbit-Free-Analyzer-Releases/releases/latest/download/OrbitFreeAnalyzer-0.1.11-win-x64-Setup.exe) and [SHA256SUMS.txt](https://github.com/LynkinGustavo/Orbit-Free-Analyzer-Releases/releases/latest/download/SHA256SUMS.txt).
2. Open PowerShell in your download folder and run the command below. Compare the full hash with the entry in `SHA256SUMS.txt`. Stop if they differ.

   ```powershell
   Get-FileHash .\OrbitFreeAnalyzer-0.1.11-win-x64-Setup.exe -Algorithm SHA256
   ```

3. Exit Free Analyzer from the tray if it is running. Run Setup, review the agreement and follow the prompts. Setup needs administrator approval to install under Program Files. Existing machine-wide installations can be updated in place. For older per-user installations, uninstall the old copy first and keep your preferences.
4. Launch **Orbit Gaming Free Analyzer** from the Start menu. Minimize the window to the tray, then focus your game. Left-click the tray icon to reopen Shortcuts. Settings includes Start With Windows and Theme Switch.

> [!IMPORTANT]
> The installer does not yet have an Authenticode signature. Windows may display an unknown publisher warning. Download only from this repository and verify the checksum before proceeding.

## Keyboard shortcuts

Shortcuts are active while a recognized game is in focus.

| Key | Action |
| --- | --- |
| **F9** | Hide or show the overlay |
| **+** or **Numpad +** | Increase scale by 5 percentage points |
| **−** or **Numpad −** | Decrease scale by 5 percentage points |
| **Page Up** | Move to the top center |
| **Page Down** | Move to the bottom center |

Use the main plus and minus keys without Shift. On a keyboard with a shared `=/+` key, press `=` to increase the scale.

## Compatibility and updates

Free Analyzer starts without requesting administrator rights. Games running with elevated privileges may prevent shortcuts from working. Some games, exclusive fullscreen modes and anti-cheat policies can limit detection, monitoring or overlay visibility. Follow the game's rules and keep security protections enabled. Unavailable readings appear as **N/A**.

If the app fails to open or the previous updater reports a verification error, install 0.1.11 manually. Starting with 0.1.9, close games, left-click the tray icon and select **Settings > Check for Updates**. The app checks the latest GitHub release, verifies its signed manifest and checks the installer SHA-256. Download and installation each require confirmation. Windows requests administrator approval for installation.

## License

ORBIT GAMING Free Analyzer is free to use and proprietary. This repository distributes compiled releases and user documentation. The license agreement, third-party notices and component licenses are available on the **About** page.

