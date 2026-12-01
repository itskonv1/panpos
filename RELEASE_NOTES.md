<div align="center">

<img src="assets/artwork/progress.webp" alt="Panpos Release Notes" width="160" />

# Panpos v0.0.4 Release Notes

*Cleaner Settings zero false flags on custom Windows gaming builds and smooth Windows 11 setup guidance*

[![Version](https://img.shields.io/badge/Version-v0.0.4-C47315?style=for-the-badge&labelColor=20120B)](https://github.com/itskonv1/panpos/releases/tag/v0.0.4)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20and%2011%20x64-E59346?style=for-the-badge&labelColor=20120B)](https://github.com/itskonv1/panpos/releases)

</div>

## What Changed In v0.0.4

- **Fixed Stripped Gaming Windows False Flag** Fixed a scoring bug where disabling Windows Prefetch (`EnablePrefetcher=0`) and `bam` on custom stripped gaming Windows builds like Windows X Lite or AtlasOS caused Panpos to report corroborated cheat execution traces with zero cheats present Corroborated trace alerts now trigger strictly when real historical cheat launches match across independent BAM and Prefetch records
- **Cleaner Discord Settings** Removed the internal Discord webhook input and Bot server address input from player facing Settings while keeping linked player verification and background sync intact
- **Windows 11 SmartScreen Tip** Added clear setup guidance explaining how to click **More info** then **Run anyway** while independent release builds build SmartScreen reputation

## Download And Checksum

| Item | Value |
| :--- | :--- |
| **Installer** | `Panpos_0.0.4_x64-setup.exe` |
| **Checksums** | `SHA256SUMS.txt` |
| **Download** | [Get v0.0.4 Installer](https://github.com/itskonv1/panpos/releases/tag/v0.0.4) |
| **Full History** | [Changelog](CHANGELOG.md) |

Verify your downloaded installer in PowerShell before running setup

```powershell
Get-FileHash .\Panpos_0.0.4_x64-setup.exe -Algorithm SHA256
```

> [!NOTE]
> If Windows Defender SmartScreen displays **Windows protected your PC** click **More info** and then click **Run anyway** You can match the SHA256 hash above against `SHA256SUMS.txt` to verify the installer is genuine

<div align="center">
  <sub>Panpos · Made for APOS ACADEMY · <a href="README.md">Home</a> · <a href="SECURITY.md">Security</a></sub>
</div>
