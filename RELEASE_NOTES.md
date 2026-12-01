<div align="center">

<img src="assets/artwork/progress.webp" alt="Panpos Release Notes" width="160" />

# Panpos v0.0.3 Release Notes

_Cleaner detection smarter DLL checks instant cheat alerts and signed updates for the APOS ACADEMY_

[![Version](https://img.shields.io/badge/Version-v0.0.3-C47315?style=for-the-badge&labelColor=20120B)](https://github.com/itskonv1/panpos/releases/tag/v0.0.3)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20and%2011%20x64-E59346?style=for-the-badge&labelColor=20120B)](https://github.com/itskonv1/panpos/releases)

</div>

## What Changed In v0.0.3

- **Zero False Flags On Normal Apps** Fixed a Windows handle pointer bug that caused everyday apps like Microsoft Teams SteelSeries Moments Riot Client and coding tools to falsely show up as touching `HD-Player.exe` Panpos now checks real Windows Authenticode and OS Catalog signatures so normal signed apps stay quiet and only real Free Fire cheats trigger alerts
- **Smart 5 Layer DLL And Chams Detection** Added full PE section and Export Name inspection so Panpos easily tells real Microsoft Windows `opengl32.dll` files apart from fake cheat DLLs using the exact same filename Catches disguised unofficial `ReShade64.dll` chams dropped in emulator folders tampered `System32` graphics files `MinHook` and `ImGui` OpenGL hooks PEB unlinked modules manual mapped hidden DLLs inside emulator memory registry `AppInit_DLLs` or IFEO injections and renamed multi megabyte cheat DLLs sitting in Downloads Desktop Temp or USB drives
- **Instant In App Cheat Alert Popup** Whenever Live Shield catches a cheat or tampered DLL a live alert pops up right on screen showing the exact detected file name the real disguised cheat name where it was found and clear steps to clean it up
- **Upgraded Discord Channel And Release Alerts** Scan threat alerts Live Shield cheat detections and new release announcements now send detailed structured Discord cards with `@everyone` mentions redacted Windows user paths changelog highlights SHA256 hashes and direct download buttons
- **Signed One Click Auto Updates** Updates now verify cryptographically with Ed25519 signatures and pull straight from the public Panpos release feed

## Download And Checksum

| Item             | Value                                                                          |
| :--------------- | :----------------------------------------------------------------------------- |
| **Installer**    | `Panpos_0.0.3_x64-setup.exe`                                                   |
| **Checksums**    | `SHA256SUMS.txt`                                                               |
| **Download**     | [Get v0.0.3 Installer](https://github.com/itskonv1/panpos/releases/tag/v0.0.3) |
| **Full History** | [Changelog](CHANGELOG.md)                                                      |

Check your downloaded file hash in PowerShell before running setup

```powershell
Get-FileHash .\Panpos_0.0.3_x64-setup.exe -Algorithm SHA256
```

> [!TIP]
> Running Panpos as Administrator unlocks deeper Windows forensic checks like NTFS deletion history and Prefetch cache reading Normal user mode still catches emulator folder DLLs Windows system proxy tampering USB cheats and active apps cleanly

<div align="center">
  <sub>Panpos · Made for APOS ACADEMY · <a href="README.md">Home</a> · <a href="SECURITY.md">Security</a></sub>
</div>
