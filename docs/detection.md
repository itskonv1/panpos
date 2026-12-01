<div align="center">

<img src="../assets/artwork/scan.webp" alt="Panpos Cheat Detection" width="175" />

# How Panpos Catches Free Fire Cheats

_Smart read only detection built to spot real Free Fire cheats and disguised DLLs while ignoring everyday Windows apps_

[![Checks](https://img.shields.io/badge/Checks-13%20Parallel%20Layers-C47315?style=for-the-badge&labelColor=20120B)](#all-13-inspection-layers)
[![DLL Guard](https://img.shields.io/badge/DLL%20Engine-5%20Layer%20PE%20Audit-E59346?style=for-the-badge&labelColor=20120B)](#smart-windows-dll-vs-cheat-dll-checks)
[![Mode](https://img.shields.io/badge/Mode-Read%20Only%20Ring%203-DFC094?style=for-the-badge&labelColor=20120B)](security.md)

<p>
  <a href="../README.md">Home</a> ·
  <strong>Detection</strong> ·
  <a href="shield.md">Live Shield</a> ·
  <a href="emulators.md">Emulators</a> ·
  <a href="discord.md">Discord</a> ·
  <a href="security.md">Security</a> ·
  <a href="releases.md">Updates</a> ·
  <a href="../CHANGELOG.md">Changelog</a>
</p>

</div>

## Why Filenames Alone Are Never Enough

Anyone can rename a cheat panel to `svchost.exe` hide a wallhack inside a fake `opengl32.dll` or run an injector off a USB flash drive Basic scanners only check filenames and miss all of it

Panpos takes one clean host snapshot of your PC runs 13 independent read only checks in parallel and verifies real file signatures PE headers memory regions USB drives Android packages and Windows history together

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#FDFAF5', 'primaryTextColor': '#20120B', 'primaryBorderColor': '#C47315', 'lineColor': '#846F5F', 'secondaryColor': '#F3E2CA', 'tertiaryColor': '#20120B' }}}%%
flowchart LR
    SNAP["Single Host Snapshot\nApps Paths USB Drives"] --> PAR["13 Parallel Checks\nLow Priority Workers"]
    PAR --> LIVE["Live Checks\nDLLs Memory Handles USB ADB"]
    PAR --> LOGS["History Checks\nBAM Prefetch USN PowerShell"]
    LIVE --> TRUST["Windows Authenticode Check\nSkip Signed Normal Apps"]
    TRUST --> HIT{"Real Free Fire\nCheat Found"}
    LOGS --> CORR{"2 Or More\nMatching Logs"}
    HIT -- "Yes" --> FLAG["Live Alert Popup\nExact Cheat Name And Proof"]
    HIT -- "No" --> CORR
    CORR -- "Yes" --> FLAG
    CORR -- "No" --> CLEAN["Clean PC Verdict\nZero False Flags"]
```

## Smart Windows DLL Vs Cheat DLL Checks

Windows itself ships legitimate system files named `opengl32.dll` `d3d11.dll` `dxgi.dll` and `version.dll` inside `System32` `SysWOW64` and `WinSxS` Free Fire cheaters abuse those exact names by dropping custom unofficial ReShade chams or OpenGL wallhack DLLs into emulator folders or injecting them into `HD-Player.exe`

Panpos never guesses by filename alone Every graphics or proxy DLL goes through smart multi step checks

| What Panpos Checks          | Real Windows `opengl32.dll`                  | Cheat `opengl32.dll`                                                                                 |
| :-------------------------- | :------------------------------------------- | :--------------------------------------------------------------------------------------------------- |
| **Windows OS Signature**    | Valid Microsoft OS Catalog signature         | Unsigned binary                                                                                      |
| **Internal PE Export Name** | Exports `OPENGL32.dll` matching its filename | Masquerades as `ReShade64.dll` or a custom hook name                                                 |
| **Full PE Section Scan**    | Clean graphics exports only                  | Matches unofficial ReShade chams `MinHook` `ImGui` or OpenGL hook combos across `.rdata` and `.rsrc` |
| **Where It Lives**          | Inside `System32` `SysWOW64` or `WinSxS`     | Dropped in emulator folder Downloads Desktop Temp USB or manual mapped in RAM                        |
| **Panpos Action**           | Ignored cleanly with zero false flags        | Flagged immediately with both the fake file name and the real disguised cheat name                   |

## Tricks Panpos Catches

| Cheat Method                                   | How Panpos Spots It                                                                                                                                                                                      |
| :--------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Disguised `opengl32.dll` or ReShade chams**  | Audits all emulator folders even when the emulator is closed checks `System32` integrity inspects PE Export Names and scans full `.rdata` and `.rsrc` sections                                           |
| **Manual mapped or hidden PEB unlinked DLLs**  | Combines module snapshot retries `EnumProcessModulesEx` `MEM_IMAGE` mapped filename lookup and full private executable memory scanning inside active emulators                                           |
| **External memory panels and aimbots**         | Verifies real kernel handle targets plus Windows Authenticode trust so unsigned external tools accessing emulator memory get caught while Microsoft Teams SteelSeries Discord and Riot Client stay quiet |
| **Registry `AppInit_DLLs` and IFEO injection** | Inspects Windows registry auto injection keys targeting `HD-Player.exe` `dnplayer.exe` `MuMuPlayer.exe` `SmartGaGa.exe` `MEmu.exe` and `aow_exe.exe`                                                     |
| **USB sticks and external cheat drives**       | Catches removable flash drives USB bus SSDs hidden unmounted `USBSTOR` disks programs launched from USB full PE cheat binaries on USB and hardware macro or DMA adapters                                 |
| **Android cheats inside the emulator**         | Connects over local TCP ADB with no external `adb.exe` to catch GameGuardian Magisk SuperSU LSPosed Xposed Frida Lucky Patcher and Mod Menu APKs                                                         |
| **Closing or wiping cheats before a scan**     | Checks BAM and DAM recent runs Win10 and Win11 Prefetch decompression NTFS `$UsnJrnl` deleted files PowerShell wiper history and suspicious Defender exclusions                                          |

## All 13 Inspection Layers

| Layer | Name                   | Quick Scan | Full Scan | What It Inspects                                                                                                                                                                  |
| :---: | :--------------------- | :--------: | :-------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1   | **Running apps**       |    Yes     |    Yes    | Cheat names verified unsigned emulator handles Code Integrity self tamper masqueraded system names USB apps full PE signatures unsigned ESP overlays and manual mapped PE headers |
|   2   | **Loaded libraries**   |    Yes     |    Yes    | Emulator folder proxy and shader drops `System32` proxy integrity multi method live DLL enumeration PEB unlinked modules full PE section checks and registry DLL injection        |
|   3   | **Emulator integrity** |    Yes     |    Yes    | Multi drive discovery across 7 emulator engines plus renamed custom Android VMs root flags and `BSTweaker`                                                                        |
|   4   | **Game memory**        |     No     |    Yes    | Priority private executable and `.rdata` manual mapped DLL scanning plus emulator memory cheat patterns                                                                           |
|   5   | **Macro tools**        |    Yes     |    Yes    | Active clickers AutoHotkey reWASD Keyran BotMek Logitech Lua recoil scripts `.ahk` and Free Fire `.reg` tweaks plus `interception.sys`                                            |
|   6   | **System drivers**     |     No     |    Yes    | Loaded Windows kernel drivers checked against 46 known vulnerable bypass drivers                                                                                                  |
|   7   | **Network hosts**      |     No     |    Yes    | Hosts file edits targeting Garena Free Fire Discord or Panpos plus active traffic capture proxies                                                                                 |
|   8   | **Trace cleaners**     |    Yes     |    Yes    | Running wiper apps cleaner scripts cheat files and unsigned cheat DLLs in Desktop Downloads Temp PowerShell wiper commands Defender exclusions and disabled logging services      |
|   9   | **App run log**        |     No     |    Yes    | Windows BAM and DAM run history with recent launch escalation                                                                                                                     |
|  10   | **Execution cache**    |     No     |    Yes    | Windows Prefetch decompression run counts and wiped cache detection                                                                                                               |
|  11   | **Deleted files**      |     No     |    Yes    | NTFS deletion journal scanning for recently deleted or renamed cheat tools                                                                                                        |
|  12   | **Android bridge**     |    Yes     |    Yes    | Local ADB bridge ports plus read only Android package and root or Frida inspection                                                                                                |
|  13   | **USB and input**      |    Yes     |    Yes    | Mounted and unmounted USB storage USB cheat files Android phones and hardware macro adapters                                                                                      |

## Sensitivity Profiles

Tune scoring anytime inside **Settings -> Detection**

| Profile      | Cheat Weight | Warning Weight | Trace Weight | Best For                                            |
| :----------- | :----------: | :------------: | :----------: | :-------------------------------------------------- |
| **Relaxed**  |    `+45`     |     `+18`      |     `+4`     | Casual custom rooms focused on active cheats        |
| **Standard** |    `+50`     |     `+25`      |     `+6`     | Everyday APOS ACADEMY matches and scrims            |
| **Strict**   |    `+60`     |     `+32`      |    `+10`     | Competitive tournaments needing maximum sensitivity |

<div align="center">
  <sub>Panpos · Made for APOS ACADEMY · <a href="../README.md">Home</a> · <a href="../LICENSE">License</a></sub>
</div>
