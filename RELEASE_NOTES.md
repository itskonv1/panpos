<div align="center">

<img src="assets/artwork/progress.webp" alt="Panpos Release Notes" width="160" />

# Panpos v0.0.5 Release Notes

*Zero false flags on authentic Windows `dxgi.dll` instant emulator auto close Cream themed Discord alerts and smoother seamless updates*

[![Version](https://img.shields.io/badge/Version-v0.0.5-C47315?style=for-the-badge&labelColor=20120B)](https://github.com/itskonv1/panpos/releases/tag/v0.0.5)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20and%2011%20x64-E59346?style=for-the-badge&labelColor=20120B)](https://github.com/itskonv1/panpos/releases)

</div>

## What Changed In v0.0.5

- **Fixed Windows 11 `dxgi.dll` False Flag** Authentic Microsoft OS Catalog signed system graphics libraries (`dxgi.dll` `opengl32.dll` `d3d11.dll`) now pass strictly through PE export masquerade verification instead of unsigned hook heuristics so real Windows system files are never flagged while disguised cheats like `opengl32.dll` (`ReShade64.dll`) are still caught every time
- **Automatic Emulator Close On Cheat Detection** Whenever Live Shield or a full PC scan confirms a critical Free Fire cheat Panpos immediately terminates the running emulator first then brings Panpos to the front showing the exact caught cheat name and confirmation that the emulator was closed
- **Panpos Cream Discord Alert Cards Everywhere** Redesigned live scan alerts Live Shield cheat alerts and release announcements into the 4 card stacked Panpos Cream layout with artwork banners aligned telemetry details italic bullet highlights and automatic detection delivery from installed PCs
- **Seamless Updates Without Repeating Welcome** Fixed the Windows installer so updating to a new release keeps your setup and never reopens the First Run Welcome screen
- **Cleaner Release Pages And Assets** Fixed release Markdown rendering and kept public version releases clean with only the Windows x64 installer and `SHA256SUMS.txt`

## Download And Checksum

| Item | Value |
| :--- | :--- |
| **Installer** | `Panpos_0.0.5_x64-setup.exe` |
| **Checksums** | `SHA256SUMS.txt` |
| **Download** | [Get v0.0.5 Installer](https://github.com/itskonv1/panpos/releases/tag/v0.0.5) |
| **Full History** | [Changelog](CHANGELOG.md) |

Verify your downloaded installer in PowerShell before running setup

```powershell
Get-FileHash .\Panpos_0.0.5_x64-setup.exe -Algorithm SHA256
```

> [!NOTE]
> If Windows Defender SmartScreen displays **Windows protected your PC** click **More info** and then click **Run anyway** You can match the SHA256 hash above against `SHA256SUMS.txt` to verify the installer is genuine

<div align="center">
  <sub>Panpos · Made for APOS ACADEMY · <a href="README.md">Home</a> · <a href="SECURITY.md">Security</a></sub>
</div>
