<div align="center">

<img src="../assets/artwork/logo.webp" alt="Panpos Discord Verification" width="88" />

# Discord Verification And Alerts

_Link your Free Fire UID and Discord ID live seal tamper proof scan receipts and stream instant channel alerts_

[![Linking](https://img.shields.io/badge/Linking-Free%20Fire%20UID%20And%20Discord%20ID-C47315?style=for-the-badge&labelColor=20120B)](#linking-your-account)
[![Proofs](https://img.shields.io/badge/Receipts-Merkle%20And%20HMAC%20Signed-E59346?style=for-the-badge&labelColor=20120B)](#signed-scan-proofs)
[![Alerts](https://img.shields.io/badge/Alerts-Interactive%20Discord%20Cards-DFC094?style=for-the-badge&labelColor=20120B)](#channel-webhook-alerts)

<p>
  <a href="../README.md">Home</a> ·
  <a href="detection.md">Detection</a> ·
  <a href="shield.md">Live Shield</a> ·
  <a href="emulators.md">Emulators</a> ·
  <strong>Discord</strong> ·
  <a href="security.md">Security</a> ·
  <a href="releases.md">Updates</a> ·
  <a href="../CHANGELOG.md">Changelog</a>
</p>

</div>

## Linking Your Account

Panpos only asks for two public IDs Never your Free Fire password and never your Discord token

1 **Free Fire UID** Checked live for your nickname region level likes clan rank and Garena ban status
2 **Discord User ID** Checked live for your username display name account age and avatar in under a second

Your linked profile stays stored locally on your PC next to your salted device signature

## Signed Scan Proofs

Every finished scan seals a cryptographic receipt you can verify or copy to Discord in one click

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#FDFAF5', 'primaryTextColor': '#20120B', 'primaryBorderColor': '#C47315', 'lineColor': '#846F5F', 'secondaryColor': '#F3E2CA', 'tertiaryColor': '#20120B' }}}%%
flowchart LR
    EVTS["Local Scan Events\nHashed On Your PC"] --> TREE["SHA256 Merkle Tree\nTamper Proof Root"]
    TREE --> JSON["Signed Receipt\nScore Emulator UID"]
    JSON --> HMAC["HMAC SHA256\nPer Device Secret"]
    HMAC --> COPY["Copy Proof Button"]
    HMAC --> OUTBOX["Offline Retry Queue"]
    HMAC --> HOOK["Discord Channel Card"]
```

- **Local Paths Stay Private** Full Windows folder paths never leave your PC Outbound receipts carry hashed event leaves rule categories and scores while webhook details redact your Windows username automatically
- **Works Even Offline** If your bot server is down receipts wait safely in the local queue and sync automatically once the connection returns

## Channel Webhook Alerts

Admins and room hosts can paste a Discord webhook URL in **Settings -> Discord Bot** and click **Test webhook**

- **Scan Alerts** Posts a clean verification card after each scan If cheats are found the card pings `@everyone` and lists the exact flagged Free Fire cheats or DLLs alongside the verification proof Clean scans stay quiet with no `@everyone` ping
- **Live Shield Alerts** Pings `@everyone` immediately whenever Live Shield catches a tampered proxy DLL manual mapped module external cheat macro or USB payload with deduplication so channels never get spammed
- **Release Announcements** Posts rich update cards with `@everyone` mentions changelog highlights SHA256 hashes and direct download buttons whenever a fresh Panpos build drops

## Custom Bot Server Endpoints

If your APOS ACADEMY room hosts a custom Panpos relay bot set its HTTPS URL in **Settings -> Discord Bot**

| Endpoint       | Method | Purpose                                                                                       |
| :------------- | :----: | :-------------------------------------------------------------------------------------------- |
| `/api/v1/pair` | `POST` | Pairs your salted device ID Free Fire UID and Discord ID and returns a signing secret         |
| `/api/v1/sync` | `POST` | Receives signed scan proofs from the client queue and verifies HMAC signatures before posting |

<div align="center">
  <sub>Panpos · Made for APOS ACADEMY · <a href="../README.md">Home</a> · <a href="../LICENSE">License</a></sub>
</div>
