<div align="center">

<img src="../assets/artwork/home.webp" alt="Panpos Supported Emulators" width="210" />

# Supported Free Fire Emulators

_Automatic discovery on any drive custom install folder registry key or renamed custom VM_

[![Coverage](https://img.shields.io/badge/Supported-7%20Engines%20And%20Custom%20VMs-C47315?style=for-the-badge&labelColor=20120B)](#emulator-coverage)
[![Discovery](https://img.shields.io/badge/Discovery-Any%20Drive%20Or%20Folder-E59346?style=for-the-badge&labelColor=20120B)](#how-panpos-finds-your-emulator)

<p>
  <a href="../README.md">Home</a> ·
  <a href="detection.md">Detection</a> ·
  <a href="shield.md">Live Shield</a> ·
  <strong>Emulators</strong> ·
  <a href="discord.md">Discord</a> ·
  <a href="security.md">Security</a> ·
  <a href="releases.md">Updates</a> ·
  <a href="../CHANGELOG.md">Changelog</a>
</p>

</div>

## How Panpos Finds Your Emulator

Lots of Free Fire players install BlueStacks MSI or LDPlayer on a second SSD like `D:\` or `E:\` or run portable copies Panpos never assumes `C:\` and never guesses version numbers

1 **Running Process Path First** Whenever an emulator is open Panpos checks its real executable location directly and scans that exact folder for dropped proxy DLLs and ReShade shaders
2 **Windows Registry Keys** Reads official install and data paths across all major emulator families
3 **Every Fixed Drive** Scans all mounted fixed drives automatically so portable installs are never missed

## Emulator Coverage

| Emulator                      | Processes Watched                                                          | Integrity And Config Checks                                                                                                                               |
| :---------------------------- | :------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **BlueStacks 4 And 5 And CN** | `HD-Player.exe` `BstkSvc.exe` `HD-Adb.exe`                                 | Reads real `bluestacks.conf` version and root flags scans install and data folders for proxy DLLs and ReShade files and checks all drives for `BSTweaker` |
| **MSI App Player 2 And 5**    | `HD-Player.exe` `MSIAppPlayer`                                             | Separates MSI cleanly from BlueStacks via live path and MSI config files while auditing folder DLLs and memory                                            |
| **LDPlayer 3 And 4 And 9**    | `dnplayer.exe` `ldconsole.exe` `LdVBoxHeadless.exe`                        | Reads real `leidians.config` version and root status plus live module and folder DLL inspection                                                           |
| **MuMu Player 6 And 12**      | `MuMuPlayer.exe` `MuMuPlayer12.exe` `NemuPlayer.exe` `MuMuVMMHeadless.exe` | Audits `player.cfg` root permissions across global and standard builds plus DLL and memory protection                                                     |
| **SmartGaGa Titan**           | `SmartGaGa.exe` `TitanPlayer.exe` `ProjectTitan.exe`                       | Checks engine root for `su` binaries tampered Free Fire APKs and injected graphics DLLs                                                                   |
| **Tencent GameLoop**          | `AppMarket.exe` `TxGameAssistant.exe` `AndroidProcess.exe` `aow_exe.exe`   | Multi drive discovery plus live memory module and folder DLL protection                                                                                   |
| **MEmu Play**                 | `MEmu.exe` `MEmuConsole.exe` `MEmuHeadless.exe`                            | Checks `MEmu.memu` root overrides plus folder and runtime DLL auditing                                                                                    |
| **Custom Or Renamed VMs**     | Any renamed emulator exe                                                   | Detects Android VM libraries like `libdvm.dll` `libart.dll` `libhoudini.dll` `vboxvmm.dll` `nemuvm.dll` and `aow_engine.dll` inside unknown executables   |

## Inside Android Checks Over ADB

Whenever an emulator exposes local ADB on `127.0.0.1:5037` Panpos queries Android directly over TCP in under 350ms without spawning any external `adb.exe` tool

- **GameGuardian** including renamed packages
- **Magisk** **SuperSU** and root `su` binaries
- **LSPosed** **Xposed** **VirtualXposed** **Parallel Space** and **Dual Space**
- **Frida** server or gadget binaries in `/data/local/tmp`
- **Lucky Patcher** **FFH4X** **Mod Menu** and Free Fire injector APKs

<div align="center">
  <sub>Panpos · Made for APOS ACADEMY · <a href="../README.md">Home</a> · <a href="../LICENSE">License</a></sub>
</div>
