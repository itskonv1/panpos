<div align="center">

<img src="../assets/artwork/shield.webp" alt="Panpos Live Shield" width="175" />

# Live Shield And Taskbar Tray

_Quiet real time protection built to watch your match without dropping a single frame_

[![CPU](https://img.shields.io/badge/Average%20CPU-Under%201%25-C47315?style=for-the-badge&labelColor=20120B)](#built-for-zero-fps-drop)
[![Memory](https://img.shields.io/badge/Minimized%20RAM-Around%206%20MB-E59346?style=for-the-badge&labelColor=20120B)](#native-windows-taskbar-tray)
[![USB](https://img.shields.io/badge/USB%20Hotplug-Instant%20Wake-DFC094?style=for-the-badge&labelColor=20120B)](#instant-usb-plug-in-detection)

<p>
  <a href="../README.md">Home</a> ·
  <a href="detection.md">Detection</a> ·
  <strong>Live Shield</strong> ·
  <a href="emulators.md">Emulators</a> ·
  <a href="discord.md">Discord</a> ·
  <a href="security.md">Security</a> ·
  <a href="releases.md">Updates</a> ·
  <a href="../CHANGELOG.md">Changelog</a>
</p>

</div>

## How Live Shield Watches Your Match

Live Shield runs quietly in the background using one shared host snapshot per check It speeds up automatically whenever a Free Fire emulator opens slows down when your PC is idle and wakes up instantly if someone plugs in a USB stick

| Mode               | Check Speed | What Live Shield Watches                                                                                                                                               |
| :----------------- | :---------: | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **In Match**       |    `5s`     | Running apps external handles Code Integrity kernel bypass drivers loaded and hidden DLLs live emulator memory Android ADB packages macros USB gear and trace cleaners |
| **Idle Standby**   |    `15s`    | Light edge triggered watch keeping protection armed with near zero CPU and zero repeat alert spam                                                                      |
| **USB Plugged In** | Under `1s`  | Instant wake up to inspect the new flash drive Android device or macro dongle and update the screen                                                                    |

Turn on **Auto arm on emulator** in Live Shield or Settings so Panpos starts protecting automatically the moment BlueStacks MSI App Player LDPlayer MuMu SmartGaGa GameLoop or MEmu launches

## Instant Live Cheat Alert And Emulator Close

Whenever Live Shield spots a confirmed cheat or tampered library Panpos reacts before the match continues

- Closes any running Free Fire emulator immediately before popping up the on screen alert
- Brings Panpos straight to the front even if minimized to the Windows taskbar tray
- Shows the exact detected file name such as `opengl32.dll`
- Reveals the real disguised internal cheat name such as `ReShade64.dll` when a cheat hides behind a Windows filename
- Displays the matched rule full path protection action and clear human steps to remove it
- Switches the Windows taskbar tray icon to the alert state with the caught filename right in the hover tooltip

## Instant USB Plug In Detection

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#FDFAF5', 'primaryTextColor': '#20120B', 'primaryBorderColor': '#C47315', 'lineColor': '#846F5F', 'secondaryColor': '#F3E2CA', 'tertiaryColor': '#20120B' }}}%%
sequenceDiagram
    participant WIN as Windows OS
    participant TRAY as Native Tray
    participant SHIELD as Live Shield
    participant UI as Panpos Window
    WIN->>TRAY: USB Connected Or Removed
    TRAY->>SHIELD: Instant Wake Signal
    TRAY->>UI: Refresh Connected Devices
    SHIELD->>SHIELD: Inspect New USB Drive And PE Files
    SHIELD-->>UI: Pop Up Live Alert If Cheat Found
```

## Native Windows Taskbar Tray

Panpos draws its taskbar flyout directly with native Windows graphics instead of keeping hidden browser windows alive in RAM

- Matches your active **Cream** or **Cocoa** theme automatically
- Swaps tray status icons live between standby armed scanning and alert
- Shows all 6 live Windows security checks at a glance
- Lets you toggle Live Shield start a PC scan open Panpos or exit cleanly in one click

## Built For Zero FPS Drop

- **Background Priority** Every scan and Live Shield thread runs in Windows background I/O mode so your emulator always gets first access to CPU and disk
- **Single Pass Snapshots** Processes paths and drives are read once per sweep and shared across every check
- **Ultra Light Minimized Mode** Closing Panpos to the tray unloads the interface completely and trims working memory down to around 6 MB until you reopen it
- **Zero Repeat Spam** Edge triggered alert tracking ensures ongoing alerts never spam you every minute

<div align="center">
  <sub>Panpos · Made for APOS ACADEMY · <a href="../README.md">Home</a> · <a href="../LICENSE">License</a></sub>
</div>
