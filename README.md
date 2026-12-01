# IRONVEIL X · V2.0.0

**Drive encryption manager for Windows**

[English](README.md) | [Deutsch](README.de.md)

IRONVEIL X combines an encrypted IVXFS data volume with a separate BitLocker-protected startup partition and a dedicated graphical file manager for removable storage.

## Technology stack

![Platform: Windows](https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white) ![Runtime: .NET 10](https://img.shields.io/badge/Runtime-.NET%2010-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) ![UI: Desktop · EN/DE](https://img.shields.io/badge/UI-Desktop%20%C2%B7%20EN%2FDE-334155?style=for-the-badge)

![Storage: IVXFS · GPT · BitLocker](https://img.shields.io/badge/Storage-IVXFS%20%C2%B7%20GPT%20%C2%B7%20BitLocker-0369A1?style=for-the-badge) ![Encryption: AES-256-GCM · XTS-AES-256](https://img.shields.io/badge/Encryption-AES--256--GCM%20%C2%B7%20XTS--AES--256-0F766E?style=for-the-badge)

![Key derivation: Argon2id](https://img.shields.io/badge/Key%20derivation-Argon2id-0F766E?style=for-the-badge) ![Authentication: TOTP · 2FA](https://img.shields.io/badge/Authentication-TOTP%20%C2%B7%202FA-0F766E?style=for-the-badge) ![License: Closed Source](https://img.shields.io/badge/License-Closed%20Source-475569?style=for-the-badge)

## Current development status

**V2.0.0 — Released December 1, 2026.** [Available for free download](https://github.com/JeromeX/Ironveil-X/releases/tag/v2.0.0). No independent security audit has been performed; comprehensive compatibility and regression testing has not been independently verified.

## Cryptographic design

| Component | Technology | Purpose |
|---|---|---|
| IVXFS | AES-256-GCM | Authenticated encryption of file contents and file names |
| Password derivation | Argon2id (128 MiB, 3 iterations, 4 lanes) | Memory-hard password-based key derivation |
| Key derivation | HKDF-SHA512 | Derivation of purpose-specific keys |
| Authentication | TOTP, six-digit code | Additional authentication factor |
| Startup partition | BitLocker, XTS-AES-256 | Separate storage encryption layer |
| Partition layout | GPT (shown in demo) | Separation of startup and IVXFS storage |

AES-GCM provides confidentiality and integrity when correctly implemented with unique nonces and verified authentication tags. XTS-AES is designed for storage encryption and does not itself provide authenticated encryption. Argon2id is designed to increase the cost of password guessing; its effectiveness depends on the configured parameters. TOTP adds a time-based authentication factor and is not itself an encryption algorithm.

## Application architecture and capabilities

- Windows graphical interface with German and English localization.
- Guided four-stage workflow: drive selection, password and 2FA, encryption, BitLocker and access.
- Removable USB, SD and MMC storage; configurable IVXFS capacity.
- Separate IVXFS and BitLocker passwords; IVXFS password minimum of twelve characters according to the integrated guide.
- Dedicated file manager with file/folder import, export, removal, capacity display, locking and ejection.
- Device and protection status, partition information and encryption method display.
- Device identifiers and serial numbers are informational and can be copied or imitated; they are not proof of device authenticity.

## Protection profiles and security architecture

| Profile | Authentication |
|---|---|
| Standard | Password and local QR-based TOTP |
| Enhanced | Password, TOTP and compatible TPM-backed local binding |
| Hardware | Password, TOTP and compatible RSA-PIV smart card or YubiKey |

Standard and Hardware can optionally use an independent HTTPS authenticator service with IVXFS6 and an external rollback checkpoint. Offline operation remains available with local TOTP. Hardware availability depends on successful cryptographic compatibility checks.

- Local rollback checkpoint protected by Windows DPAPI; additional checks before exports and changes.
- Active IVXFS key buffers are pinned and explicitly cleared when released. This does not prevent memory dumps, paging or attacks by a compromised operating system.
- The manager runs with administrator privileges; full privilege separation is not implemented.
- Sessions initially last 60 minutes and can be extended; inactivity locking remains active after five minutes. Tray integration and an integrated bilingual guide are available.
- Optional local Authenticode signing is supported. Self-signed certificates are not publicly trusted.

## Implementation scope

The application is developed in C# using .NET 10 and WPF. The documented mechanisms are based on the private development source and integrated guide, not an independent security audit. Local TOTP is not an independent cryptographic key factor; local rollback checks cannot guarantee detection if the local checkpoint is also restored. The optional HTTPS service requires connectivity and a protected server.

## Screenshots — V2.0.0

### Locked volume

![Locked volume](screenshots/2026-12-01%2019_14_36-IRONVEIL%20X.png)

### Protection checks and unlocking

![Protection checks and unlocking](screenshots/2026-12-01%2019_17_36-IRONVEIL%20X.png)

### Encrypted file manager

![Encrypted file manager](screenshots/2026-12-01%2019_17_49-IRONVEIL%20X.png)

### Integrated user guide

![Integrated user guide](screenshots/2026-12-01%2019_18_09-IRONVEIL%20X.png)

### German interface

![German interface](screenshots/2026-12-01%2019_18_40-IRONVEIL%20X.png)

### Session and exit dialog

![Session and exit dialog](screenshots/2026-12-01%2019_19_03-IRONVEIL%20X.png)

### System tray and remaining session time

![System tray and remaining session time](screenshots/2026-12-01%2019_19_24-.png)

[Previous version archive](https://github.com/JeromeX/Ironveil-X/tree/archive/2026-12-01)

## Video demonstration

[Video demonstrations](docs/DEMO.md) · [V2.0.0 changelog](CHANGELOG.md).

## Downloads

[Releases](../../releases)

> [!WARNING]
> Initial setup deletes all existing partitions and data on the selected drive.

## Security and feedback

[Security policy](SECURITY.md) · [Issues](../../issues)

## License

**Proprietary software — closed source.**

© 2026 IRONVEIL X. All rights reserved. The source code is not published or made available. This repository provides public documentation and releases. No open-source license is granted. Any separately provided terms of use apply.

**Free, non-commercial development project. Use at your own risk; mandatory statutory liability remains unaffected.**

[Proprietary licence](LICENSE.md) · [Disclaimer](DISCLAIMER.md) · [Third-party notices](THIRD-PARTY-NOTICES.md) · [Privacy information](PRIVACY.md)
