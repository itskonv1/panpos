<div align="center">

<img src="../assets/artwork/progress.webp" alt="Panpos Releases And Auto Updates" width="175" />

# Releases And Auto Updates

_Clean Windows x64 installer cryptographic signature verification and effortless one click updates_

[![Installer](https://img.shields.io/badge/Installer-Windows%20x64%20Setup-C47315?style=for-the-badge&labelColor=20120B)](#windows-installer)
[![Updates](https://img.shields.io/badge/Updater-Ed25519%20Signed-E59346?style=for-the-badge&labelColor=20120B)](#how-auto-updates-work)
[![Checksums](https://img.shields.io/badge/Verify-SHA256SUMS-DFC094?style=for-the-badge&labelColor=20120B)](#verify-your-download)

<p>
  <a href="../README.md">Home</a> ·
  <a href="detection.md">Detection</a> ·
  <a href="shield.md">Live Shield</a> ·
  <a href="emulators.md">Emulators</a> ·
  <a href="discord.md">Discord</a> ·
  <a href="security.md">Security</a> ·
  <strong>Updates</strong> ·
  <a href="../CHANGELOG.md">Changelog</a>
</p>

</div>

## How Auto Updates Work

Panpos checks the public releases feed automatically on startup and whenever you click **Check for updates** in **Settings**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#FDFAF5', 'primaryTextColor': '#20120B', 'primaryBorderColor': '#C47315', 'lineColor': '#846F5F', 'secondaryColor': '#F3E2CA', 'tertiaryColor': '#20120B' }}}%%
flowchart LR
    APP["Panpos On Your PC"] --> FEED["Public Release Feed\nlatest.json"]
    FEED --> SIG["Verify Ed25519 Signature\nPinned Public Key"]
    SIG --> DL["Stream Signed Installer\nLive Progress Bar"]
    DL --> INSTALL["Passive Setup And Restart"]
```

1 **Signed Update Check** Reads the signed `updater/latest.json` manifest first and checks the Ed25519 signature before downloading
2 **Clean Releases Fallback** If a preview installer ever publishes without a manifest Panpos checks the GitHub Releases feed cleanly and hands you the direct download link instead of showing an offline error

## Release Channels

| Tag Format      | Channel         | What It Means                                                           |
| :-------------- | :-------------- | :---------------------------------------------------------------------- |
| `v0.x.y`        | **Pre Release** | Early preview builds with fresh detection upgrades for the APOS ACADEMY |
| `v1.0.0` and up | **Stable**      | Full production releases with long term stability                       |

## Windows Installer

The Panpos setup wizard matches the app look from start to finish

- Cream and Cocoa themed Welcome License Install and Finish screens
- Fast compressed Windows x64 installer with zero extra bloatware
- Opens the 3 step First Run Welcome guide automatically after fresh install so you can set up Live Shield and Discord in seconds

## Verify Your Download

Every release includes `SHA256SUMS.txt` You can confirm your installer has not been modified in PowerShell

```powershell
Get-FileHash .\Panpos_0.0.4_x64-setup.exe -Algorithm SHA256
```

## Windows Defender SmartScreen Notice

On fresh Windows 10 or Windows 11 machines Microsoft Defender SmartScreen may show a blue **Windows protected your PC** window for newly published independent installers

1 Click **More info** on the SmartScreen screen
2 Click **Run anyway** to start Panpos Setup
3 Optionally confirm the installer SHA256 hash matches `SHA256SUMS.txt` on the [Panpos Releases Page](https://github.com/itskonv1/panpos/releases)

<div align="center">
  <sub>Panpos · Made for APOS ACADEMY · <a href="../README.md">Home</a> · <a href="../LICENSE">License</a></sub>
</div>
