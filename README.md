# IRONVEIL X

**Drive encryption manager for Windows**

[English](README.md) | [Deutsch](README.de.md)

IRONVEIL X is designed to protect removable storage devices and manage encrypted files and folders through a dedicated graphical interface. It combines IVXFS encryption, password-based authentication, authenticator codes and a separate BitLocker-protected startup partition.

## Features

- Support for USB, SD and MMC drives
- IVXFS with AES-256-GCM encryption for files and file names
- Argon2id for password-based key derivation
- Password protection and TOTP-based two-factor authentication (2FA)
- Separate BitLocker startup partition using XTS-AES-256
- Import, export and removal of files and folders
- Drive protection checks, locking and safe ejection
- Two-part IVXFS recovery information and separate BitLocker recovery code
- Integrated user guide and English/German interface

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

[Watch the English-language demonstration](docs/DEMO.md).

## Getting started

Visit the [Releases](../../releases) page for available downloads and version-specific installation instructions.

> [!WARNING]
> Initial setup deletes all existing partitions and data on the selected drive. Back up your data before proceeding. Keep both IVXFS recovery parts separately and store your BitLocker recovery code securely. Test on a non-critical drive first.

## Security and feedback

See [SECURITY.md](SECURITY.md) for reporting security issues. Use [Issues](../../issues) for general questions and reproducible bugs. Never publish passwords, recovery keys or authentication QR codes.

The listed cryptographic features reflect the application interface and documentation; they do not constitute an independent security audit.

## License

Licensing terms have not yet been specified. No open-source license is implied.
