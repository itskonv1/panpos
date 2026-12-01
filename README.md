<div align="center">

<img src="assets/artwork/logo.webp" alt="Panpos" width="92" />

# Panpos

### Free Fire anti cheat made for APOS ACADEMY

_Fast quiet read only Windows protection built to keep every Free Fire match clean without touching your FPS_

[![Release](https://img.shields.io/badge/Release-v0.0.4-C47315?style=for-the-badge&labelColor=20120B)](https://github.com/itskonv1/panpos/releases)
[![Windows](https://img.shields.io/badge/Windows-10%20and%2011%20x64-E59346?style=for-the-badge&labelColor=20120B)](RELEASE_NOTES.md)
[![Community](https://img.shields.io/badge/Made%20For-APOS%20ACADEMY-F0A854?style=for-the-badge&labelColor=20120B)](docs/discord.md)
[![License](https://img.shields.io/badge/License-Proprietary-DFC094?style=for-the-badge&labelColor=20120B)](LICENSE)

<p>
  <a href="https://github.com/itskonv1/panpos/releases"><strong>Download</strong></a> ·
  <a href="docs/detection.md"><strong>Detection</strong></a> ·
  <a href="docs/shield.md"><strong>Live Shield</strong></a> ·
  <a href="docs/emulators.md"><strong>Emulators</strong></a> ·
  <a href="docs/discord.md"><strong>Discord</strong></a> ·
  <a href="docs/security.md"><strong>Security</strong></a> ·
  <a href="docs/releases.md"><strong>Updates</strong></a> ·
  <a href="CHANGELOG.md"><strong>Changelog</strong></a>
</p>

<img src="assets/artwork/home.webp" alt="Panpos Free Fire Anti Cheat" width="520" />

</div>

> [!IMPORTANT]
> **Read Only Ring 3 Protection** Panpos never installs kernel drivers never edits game memory and never uploads your private files Every scan runs locally on your PC and seals a signed proof you can share in Discord

## What Panpos Does

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#FDFAF5', 'primaryTextColor': '#20120B', 'primaryBorderColor': '#C47315', 'lineColor': '#846F5F', 'secondaryColor': '#F3E2CA', 'tertiaryColor': '#20120B' }}}%%
flowchart LR
    PC["Your Windows PC\nEmulators and USB Drives"] --> SNAP["Single Snapshot\nZero FPS Drop"]
    SNAP --> SCAN["Full PC Scan\n13 Read Only Checks"]
    SNAP --> SHIELD["Live Shield\nQuiet Background Guard"]
    SCAN --> SCORE["Smart Scoring\nReal Cheats Only"]
    SHIELD --> ALERT["Instant UI Alert\nExact Cheat Name"]
    SCORE --> PROOF["Signed Scan Proof\nReady For Discord"]
    SHIELD --> TRAY["Native Windows Tray\nAround 6 MB RAM"]
```

## Why Players Use Panpos

| Feature                           | What You Get                                                                                                                                                                                                                                                  | Guide                          |
| :-------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :----------------------------- |
| **Smart DLL And Cheat Detection** | Catches disguised `opengl32.dll` unofficial ReShade chams graphics proxy hijacks manual mapped DLLs MinHook and ImGui hooks unsigned emulator modules external panels macros USB cheats and Android cheats while skipping real signed Windows and vendor apps | [Detection](docs/detection.md) |
| **Instant Live Alert Popup**      | Whenever Live Shield spots a cheat or tampered library a clear alert pops right up on screen showing the exact file name and real disguised cheat name                                                                                                        | [Live Shield](docs/shield.md)  |
| **Quiet Background Guard**        | Watches your match every 5 seconds while an emulator runs and drops to 15 seconds when idle with instant USB plug in wake up and under 1 percent CPU usage                                                                                                    | [Live Shield](docs/shield.md)  |
| **Works With Any Emulator**       | Automatically finds BlueStacks 4 and 5 MSI App Player LDPlayer 4 and 9 MuMu 6 and 12 SmartGaGa GameLoop MEmu and custom renamed Android VMs on any drive                                                                                                      | [Emulators](docs/emulators.md) |
| **Fast Discord Verification**     | Links your Free Fire UID and Discord ID live in under a second builds a signed clean PC proof and pushes detailed channel alerts when cheats are caught                                                                                                       | [Discord](docs/discord.md)     |
| **Signed One Click Updates**      | Checks for fresh releases automatically and verifies every update cryptographically before installing                                                                                                                                                         | [Updates](docs/releases.md)    |

## Quick Install

1 Download `Panpos_0.0.4_x64-setup.exe` from the [Releases Page](https://github.com/itskonv1/panpos/releases)
2 Run the installer If Windows SmartScreen pops up click **More info** then **Run anyway**
3 Link your Free Fire UID and Discord ID then run a scan or turn on Live Shield before joining a room

Verify your downloaded installer in PowerShell anytime

```powershell
Get-FileHash .\Panpos_0.0.4_x64-setup.exe -Algorithm SHA256
```

## Explore The Docs

| Page                                     | Inside                                                                                                          |
| :--------------------------------------- | :-------------------------------------------------------------------------------------------------------------- |
| [Cheat Detection](docs/detection.md)     | How Panpos catches DLL injects proxy hijacks chams memory panels USB tools and trace wipers without false flags |
| [Live Shield And Tray](docs/shield.md)   | Background watch speed instant USB wake up live cheat alerts and low memory tray mode                           |
| [Supported Emulators](docs/emulators.md) | Multi drive emulator discovery config checks and inside Android ADB checks                                      |
| [Discord Verification](docs/discord.md)  | Live Free Fire UID linking signed proofs and Discord webhook alerts                                             |
| [Security And Privacy](docs/security.md) | Read only architecture Authenticode trust checking salted device ID and local privacy                           |
| [Releases And Updates](docs/releases.md) | Signed auto updates installer checks and release channels                                                       |
| [Release Notes](RELEASE_NOTES.md)        | Everything fresh in `v0.0.4`                                                                                    |
| [Changelog](CHANGELOG.md)                | Full version history                                                                                            |

<div align="center">
  <strong>Panpos Free Fire Anti Cheat</strong><br />
  <sub>Made For APOS ACADEMY · <a href="LICENSE">License</a> · <a href="SECURITY.md">Security</a></sub>
</div>
