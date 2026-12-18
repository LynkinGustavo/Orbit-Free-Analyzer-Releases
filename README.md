# ORBIT GAMING Free Analyzer

**Real-time gaming performance monitoring. Completely free.**

ORBIT Free Analyzer is a lightweight, real-time gaming performance monitor for Windows, featuring automatic game detection, FPS tracking, GPU and CPU utilization, RAM and VRAM monitoring, and a customizable in-game overlay.

Designed for minimal system overhead and distraction-free gaming.

[![Download](https://img.shields.io/badge/Download_for_Windows_x64-173E76?style=for-the-badge&logo=github&logoColor=white)](https://github.com/LynkinGustavo/Orbit-Free-Analyzer-Releases/releases/latest/download/OrbitFreeAnalyzer-0.1.13-win-x64-Setup.exe)

[Latest Release](https://github.com/LynkinGustavo/Orbit-Free-Analyzer-Releases/releases/latest) · [Release Notes](https://github.com/LynkinGustavo/Orbit-Free-Analyzer-Releases/releases) · [SHA256](https://github.com/LynkinGustavo/Orbit-Free-Analyzer-Releases/releases/latest/download/SHA256SUMS.txt)

![Free Analyzer overlay at the top center of the game screen](assets/gameplay.png)

## Features

![Compact overlay showing FPS and GPU, CPU, RAM and VRAM usage](assets/overlay.png)

- Real-time FPS monitoring
- GPU and CPU utilization
- RAM and VRAM usage in GB and percent
- Automatic game detection
- Customizable overlay size and position
- Full-monitor screenshots with a save confirmation
- Light and Dark themes
- Integrated software updates
- Low resource consumption
- Offline monitoring

## System Requirements

| Component | Requirement |
|---|---|
| Operating System | Windows x64 |
| Graphics | Compatible NVIDIA, AMD or Intel GPU |
| Internet Connection | Required for downloads and updates |
| Additional Runtime | Included |

## Installation

1. Download the latest installer.
2. Run the setup and follow the installation instructions.
3. Leave **Open Orbit Free Analyzer** checked to launch it when setup finishes, or clear it to open the app later from the Start menu.
4. Start your game.

The overlay will automatically appear when a supported game is detected.

## Keyboard Shortcuts

| Function | Shortcut |
|---|---|
| Screenshot | `F8` |
| Show / Hide Overlay | `F9` |
| Increase Size | `+` |
| Decrease Size | `−` |
| Top Position | `Page Up` |
| Bottom Position | `Page Down` |

F8 saves the entire game monitor, including the visible overlay, as a PNG in `Pictures/ORBIT/<game process>`. The **Screenshot Saved** message appears after the file is saved. Other visible windows and notifications may also appear in the screenshot. Numeric keypad shortcuts are supported for resizing.

## Updates

Open **Settings → Check for Updates** to download the latest available version.

Updates are verified using cryptographically signed manifests and SHA-256 integrity checks. Free Analyzer reopens automatically after a successful in-app update.

## Compatibility

Some games, graphics drivers, anti-cheat systems and exclusive fullscreen modes may restrict monitoring or overlay functionality.

If shortcuts do not respond in a game running with elevated privileges, select **Settings → Administrator Mode → Restart as Administrator** and approve the Windows prompt. This applies only to the current session. Normal startup does not request elevation. FPS monitoring requires access to Windows performance tracing. Unsupported metrics are displayed as **N/A**.

## Security

The installer is not currently Authenticode-signed. Windows may display an unknown publisher warning during installation.

Always download from this official repository and verify the installer checksum.

## License

ORBIT GAMING Free Analyzer is completely free to use and remains proprietary software.

Third-party licenses and legal notices are available within the application.

---

**© 2026 ORBIT GAMING. All rights reserved.**
