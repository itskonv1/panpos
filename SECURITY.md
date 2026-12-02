<div align="center">

<img src="assets/artwork/settings.webp" alt="Panpos Security Policy" width="150" />

# Security Policy

_How Panpos protects your PC privacy and how to report issues safely_

<p>
  <a href="README.md">Home</a> ·
  <a href="docs/security.md">Security Guide</a> ·
  <a href="docs/detection.md">Detection</a> ·
  <a href="RELEASE_NOTES.md">Release Notes</a>
</p>

</div>

## Supported Versions

| Version | Supported |
| :------ | :-------- |
| `0.0.x` | Yes       |

## How We Keep You Safe

- **Read Only User Mode** Panpos runs strictly in standard Windows user space using official APIs It never installs kernel drivers never edits game memory and never modifies your emulator files
- **Private Local Storage** Scan logs and file paths stay inside your own Windows user profile SQLite database Outbound Discord proofs only share signed hashes and categories while Live Shield alerts automatically hide your Windows username
- **Offline Signature Trust** Panpos checks Windows Authenticode and OS Catalog signatures completely offline with zero third party tracking
- **Protected Build Secrets** Signing private keys and bot tokens are never built into the app binary and community alert relay endpoints are masked at compile time
- **Signed Auto Updates** Every automatic update checks a pinned Ed25519 signature before running setup

## Reporting A Security Issue Or Bypass

If you spot a security bug cheat bypass or false positive please report it responsibly

1 Do not post working cheat bypasses or exploit steps in public issues
2 Use private GitHub Security Advisories on this repo to share details safely
3 Include your Panpos version Windows version emulator name and clear steps so we can reproduce and patch it fast

<div align="center">
  <sub>Panpos · Made for APOS ACADEMY · <a href="LICENSE">License</a></sub>
</div>
