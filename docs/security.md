<div align="center">

<img src="../assets/artwork/settings.webp" alt="Panpos Security And Privacy" width="175" />

# Security Hardening And Privacy

_Built to catch real Free Fire cheats reliably while keeping your personal data strictly on your own PC_

[![Build](https://img.shields.io/badge/Build-Hardened%20Rust%20Release-C47315?style=for-the-badge&labelColor=20120B)](#binary-hardening)
[![Trust](https://img.shields.io/badge/Trust-Offline%20Authenticode-E59346?style=for-the-badge&labelColor=20120B)](#anti-tamper-and-trust-checks)
[![Privacy](https://img.shields.io/badge/Privacy-Local%20First%20Storage-DFC094?style=for-the-badge&labelColor=20120B)](#your-privacy-comes-first)

<p>
  <a href="../README.md">Home</a> ·
  <a href="detection.md">Detection</a> ·
  <a href="shield.md">Live Shield</a> ·
  <a href="emulators.md">Emulators</a> ·
  <a href="discord.md">Discord</a> ·
  <strong>Security</strong> ·
  <a href="releases.md">Updates</a> ·
  <a href="../CHANGELOG.md">Changelog</a>
</p>

</div>

## Binary Hardening

Panpos release builds compile with strict Rust hardening so cheat makers cannot easily reverse or tamper with the client

| Layer                             | Protection                                                                                                    | Why It Matters                                                                    |
| :-------------------------------- | :------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------- |
| **Full LTO And Stripped Symbols** | Whole program optimization with symbols removed and abort panics                                              | Faster runtime with smaller attack surface and harder static analysis             |
| **Checked Arithmetic**            | Overflow checks kept active in release builds                                                                 | Safe parsing of untrusted PE headers Prefetch files USN records and handle tables |
| **Obfuscated Signature Vault**    | Compile time masked detection patterns decoded once into fast memory matchers                                 | Prevents simple text dumping of cheat signatures                                  |
| **Locked Desktop Policy**         | Strict Content Security Policy disabled DevTools blocked inspector shortcuts and zero shell execution plugins | Stops runtime injection and keeps app permissions minimal                         |
| **TLS 1.2 Plus Network Safety**   | Pooled encrypted connections HTTPS relay validation Discord CDN avatar allowlist and path redaction           | Prevents downgrade attacks and hides your local Windows username                  |

## Anti Tamper And Trust Checks

Every scan and Live Shield cycle verifies Windows integrity and Panpos itself

- **Windows Code Integrity** Spots Test Signing Mode Kernel Debugging and disabled Driver Signature Enforcement
- **Self Integrity** Detects active debuggers attached to Panpos and foreign hook DLLs injected into the app
- **Offline Authenticode And OS Catalog** Verifies Microsoft system DLLs and signed vendor apps locally with zero outbound signature lookups so legitimate Windows files never get flagged
- **Ed25519 Signed Updates** Verifies every automatic update cryptographically before running the installer

## Your Privacy Comes First

- **Read Only Ring 3** Uses documented Windows APIs only Never installs a kernel driver never edits game memory and never uploads files from your PC
- **Salted Hardware ID** Machine IDs are mixed with a random 256 bit local salt and hashed with SHA256 Raw hardware serials are never stored or sent
- **Local Database Only** Settings scan history forensic event logs and findings stay inside your own `%APPDATA%\Panpos\data\panpos.db` SQLite database with zero scattered log files on disk Community alert relay endpoints are masked at compile time and never stored in plaintext

Check [Security Policy](../SECURITY.md) if you need to report a bug or bypass privately

<div align="center">
  <sub>Panpos · Made for APOS ACADEMY · <a href="../README.md">Home</a> · <a href="../LICENSE">License</a></sub>
</div>
