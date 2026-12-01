<div align="center">

<img src="assets/artwork/logo.webp" alt="Panpos Changelog" width="76" />

# Changelog

_Every update and upgrade shipped for the APOS ACADEMY_

<p>
  <a href="README.md">Home</a> ·
  <a href="RELEASE_NOTES.md">Release Notes</a> ·
  <a href="docs/detection.md">Detection</a> ·
  <a href="docs/shield.md">Live Shield</a> ·
  <a href="docs/releases.md">Updates</a>
</p>

</div>

## [Unreleased]

- Dynamic signed rule sync and extra Discord room verification commands

## [0.0.4] - 2026-12-01

### Fixed
- **Fixed Custom Stripped Windows False Positive** Stopped disabled Windows Prefetcher (`EnablePrefetcher=0`) and disabled `bam` service from falsely triggering corroborated cheat trace warnings Corroboration now requires actual matching historical cheat executions in BAM and Prefetch logs
- **Smart Prefetch Check** Skipped empty Prefetch alerts automatically whenever Windows Prefetcher is turned off in registry settings

### Changed
- **Simplified Discord Settings Screen** Removed the internal Discord webhook URL box and Bot server address input from the user Settings interface along with unused test button code and styles
- **Windows 11 SmartScreen Setup Guide** Added clear installation steps in the docs for running independent installers past Windows Defender SmartScreen

## [0.0.3] - 2026-12-01

### Added

- **5 Layer Free Fire DLL And Chams Detection** Added full PE section and Export Name inspection catching disguised `opengl32.dll` unofficial ReShade chams graphics proxy hijacks in emulator folders or `System32` PEB unlinked modules manual mapped hidden DLLs in emulator memory and Windows `AppInit_DLLs` or IFEO registry injection
- **Native Windows Authenticode Verification** Added offline `WinVerifyTrust` and OS Catalog trust checking so authentic Microsoft Windows DLLs and signed vendor apps are never confused with unsigned Free Fire cheats
- **Live In App Cheat Alert Popup** Added an instant on screen alert modal showing the exact detected DLL or file name plus its real disguised internal name whenever Live Shield catches a threat
- **Detailed Discord Channel And Release Alerts** Upgraded scan threat alerts Live Shield alerts and release notifications with rich interactive cards `@everyone` alerts redacted local paths changelog highlights and SHA256 verification
- **Signed Public Auto Update Feed** Enabled Ed25519 signed one click updates directly from the public Panpos release page

### Changed

- **Deep Emulator Memory And Folder Inspection** Upgraded memory and disk collectors to inspect full PE `.rdata` and `.rsrc` sections and walk private executable allocations across large emulator RAM spaces
- **Live Shield Real Time Memory Check** Live Shield now scans active emulator memory alongside loaded modules so manual mapped DLLs get caught live during gameplay

### Fixed

- **Fixed External Handle False Alerts** Fixed a Windows non elevated handle pointer bug that previously flagged Microsoft Teams SteelSeries Moments Riot Client and coding tools as touching `HD-Player.exe`
- **Fixed Missed Large Cheat DLLs** Fixed 512 KB head truncation that missed signatures inside multi megabyte C++ OpenGL and ReShade cheat DLLs and added module snapshot retries

## [0.0.2] - 2026-12-01

### Added

- **Live Code Integrity Status** Added real time Windows Test Signing Kernel Debugging and Driver Signature Enforcement visibility across Home Live Shield and Settings
- **Plain Human Alert Guidance** Expanded Live Shield alerts and Scan findings now explain clearly what was found and what to check without cryptic internal codes
- **Live Android ADB Guard** Live Shield now checks inside running Android emulators over local ADB for root tools Frida and cheat packages

### Changed

- **Zero Spam Edge Triggered Live Shield** Live Shield tracks active alerts across sweeps so persistent items never spam repeated alerts every minute
- **Faster Lookups And Lighter UI** Parallelized Discord and Free Fire profile lookups under one second unified scan snapshots and code split the React interface for faster startup

### Fixed

- **Stripped Gaming Windows Compatibility** Treated disabled `bam` service on custom stripped Windows builds as supporting evidence instead of a standalone false alarm
- **Duplicate Alert Rows** Prevented duplicate incident cards when switching tabs or clearing the Live Shield log

## [0.0.1] - 2026-11-30

### Added

- **First Hardened Windows Release** Built the read only Rust desktop engine with 13 parallel collectors Live Shield background guard native Windows tray Cream and Cocoa themes live USB hotplug detection universal multi drive emulator discovery Free Fire UID and Discord linking signed scan proofs and themed Windows x64 installer
