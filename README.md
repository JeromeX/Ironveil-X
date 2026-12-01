# IRONVEIL X

**Drive encryption manager for Windows**

[English](README.md) | [Deutsch](README.de.md)

IRONVEIL X combines an encrypted IVXFS data volume with a separate BitLocker-protected startup partition and a dedicated graphical file manager for removable storage.

## Technical architecture

```mermaid
flowchart TD
    A[Windows graphical application] --> B[Removable USB / SD / MMC drive]
    B --> C[GPT partition layout]
    C --> D[BitLocker startup partition]
    C --> E[IVXFS data volume]
    D --> F[XTS-AES-256]
    E --> G[AES-256-GCM]
    H[Password / Argon2id] --> I[IVXFS access control]
    J[TOTP authenticator] --> I
    I --> E
    E --> K[Encrypted file manager]
```

The diagram is a logical overview, not a specification of internal call order or key hierarchy.

## Cryptographic design

| Component | Technology | Purpose |
|---|---|---|
| IVXFS | AES-256-GCM | Authenticated encryption of file contents and file names |
| Password derivation | Argon2id | Memory-hard password-based key derivation |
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

## Implementation scope

This overview describes the architecture visible in the application and its integrated documentation. The programming language, UI framework, dependencies, Argon2id parameters, nonce management, on-disk IVXFS format and internal key hierarchy have not been verified from source code. No independent security audit is claimed.

## Screenshots


### Drive setup
Select a compatible removable drive and configure its protection.
![Drive setup](screenshots/2026-12-01%2002_00_20-IRONVEIL%20X.png)

### Two-factor authentication
Unlock IVXFS using the current authenticator code.
![Two-factor authentication](screenshots/2026-12-01%2002_01_43-IRONVEIL%20X.png)

### Encrypted file manager
Manage files and folders within the unlocked IVXFS volume.
![Encrypted file manager](screenshots/2026-12-01%2002_02_56-IRONVEIL%20X.png)

### Integrated user guide
Access guidance on setup, authentication, file management and recovery.
![User guide](screenshots/2026-12-01%2002_03_17-IRONVEIL%20X.png)

### Device and encryption information
Review partition information, device details and encryption methods.
![Encryption details](screenshots/2026-12-01%2002_04_05-IRONVEIL%20X.png)


## Video demonstration

[English-language demonstration](docs/DEMO.md).

## Downloads

[Releases](../../releases)

> [!WARNING]
> Initial setup deletes all existing partitions and data on the selected drive.

## Security and feedback

[Security policy](SECURITY.md) · [Issues](../../issues)

## License

Licensing terms have not yet been specified. No open-source license is implied.
