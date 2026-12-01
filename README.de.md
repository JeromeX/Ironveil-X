# IRONVEIL X

**Laufwerksverschlüsselungsmanager für Windows**

[English](README.md) | [Deutsch](README.de.md)

IRONVEIL X kombiniert ein verschlüsseltes IVXFS-Datenvolume mit einer separaten BitLocker-geschützten Startpartition und einer grafischen Dateiverwaltung für Wechseldatenträger.

## Technologie und Entwicklung

![Plattform: Windows](https://img.shields.io/badge/Plattform-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white) ![Laufzeit: .NET 10](https://img.shields.io/badge/Laufzeit-.NET%2010-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) ![Oberfläche: Desktop · EN/DE](https://img.shields.io/badge/Oberfl%C3%A4che-Desktop%20%C2%B7%20EN%2FDE-334155?style=for-the-badge)

![Speicher: IVXFS · GPT · BitLocker](https://img.shields.io/badge/Speicher-IVXFS%20%C2%B7%20GPT%20%C2%B7%20BitLocker-0369A1?style=for-the-badge) ![Verschlüsselung: AES-256-GCM · XTS-AES-256](https://img.shields.io/badge/Verschl%C3%BCsselung-AES--256--GCM%20%C2%B7%20XTS--AES--256-0F766E?style=for-the-badge)

![Schlüsselableitung: Argon2id](https://img.shields.io/badge/Schl%C3%BCsselableitung-Argon2id-0F766E?style=for-the-badge) ![Authentifizierung: TOTP · 2FA](https://img.shields.io/badge/Authentifizierung-TOTP%20%C2%B7%202FA-0F766E?style=for-the-badge) ![Lizenz: Closed Source](https://img.shields.io/badge/Lizenz-Closed%20Source-475569?style=for-the-badge)

## Kryptografisches Design

| Komponente | Technologie | Zweck |
|---|---|---|
| IVXFS | AES-256-GCM | Authentifizierte Verschlüsselung von Dateiinhalten und Dateinamen |
| Passwortableitung | Argon2id | Speicherintensive passwortbasierte Schlüsselableitung |
| Authentifizierung | TOTP, sechsstelliger Code | Zusätzlicher Authentifizierungsfaktor |
| Startpartition | BitLocker, XTS-AES-256 | Separate Speicherverschlüsselung |
| Partitionslayout | GPT (in der Demo sichtbar) | Trennung von Startpartition und IVXFS |

AES-GCM bietet bei korrekter Implementierung mit eindeutigen Nonces und geprüften Authentifizierungstags Vertraulichkeit und Integrität. XTS-AES dient der Speicherverschlüsselung und bietet selbst keine authentifizierte Verschlüsselung. Argon2id erhöht abhängig von seinen Parametern den Aufwand für Passwortangriffe. TOTP ist ein zeitbasierter Authentifizierungsfaktor und kein Verschlüsselungsalgorithmus.

## Anwendungsarchitektur und Funktionen

- Grafische Windows-Oberfläche mit deutscher und englischer Lokalisierung.
- Vierstufiger Ablauf: Laufwerk, Passwort und 2FA, Verschlüsselung, BitLocker und Zugriff.
- USB-, SD- und MMC-Wechseldatenträger mit konfigurierbarer IVXFS-Kapazität.
- Separate IVXFS- und BitLocker-Passwörter; laut integriertem Handbuch mindestens zwölf Zeichen für das IVXFS-Passwort.
- Dateiverwaltung mit Datei- und Ordnerimport, Export, Entfernen, Kapazitätsanzeige, Sperren und Auswerfen.
- Anzeige von Gerätestatus, Schutzstatus, Partitionen und Verschlüsselungsverfahren.
- Gerätekennungen und Seriennummern dienen der Information, können kopiert oder imitiert werden und sind kein Echtheitsnachweis.

## Implementierungsstand der Dokumentation

Diese Übersicht basiert auf der sichtbaren Anwendung und ihrem integrierten Handbuch. Programmiersprache, UI-Framework, Abhängigkeiten, Argon2id-Parameter, Nonce-Verwaltung, internes IVXFS-Datenträgerformat und Schlüsselhierarchie wurden nicht anhand des Quellcodes verifiziert. Ein unabhängiges Sicherheitsaudit wird nicht behauptet.

## Screenshots


### Laufwerkseinrichtung
Auswahl eines kompatiblen Wechseldatenträgers.
![Drive setup](screenshots/2026-12-01%2002_00_20-IRONVEIL%20X.png)

### Zwei-Faktor-Authentifizierung
IVXFS-Zugriff mit aktuellem Authenticator-Code.
![Two-factor authentication](screenshots/2026-12-01%2002_01_43-IRONVEIL%20X.png)

### Verschlüsselte Dateiverwaltung
Verwaltung von Dateien und Ordnern im entsperrten IVXFS-Volume.
![Encrypted file manager](screenshots/2026-12-01%2002_02_56-IRONVEIL%20X.png)

### Integriertes Benutzerhandbuch
Integrierte Dokumentation zur Bedienung.
![User guide](screenshots/2026-12-01%2002_03_17-IRONVEIL%20X.png)

### Geräte- und Verschlüsselungsinformationen
Anzeige von Partitionen, Gerätedetails und Verschlüsselungsverfahren.
![Encryption details](screenshots/2026-12-01%2002_04_05-IRONVEIL%20X.png)


## Videodemonstration

[Englischsprachige Demonstration](docs/DEMO.md).

## Downloads

[Releases](../../releases)

> [!WARNING]
> Die Ersteinrichtung löscht alle vorhandenen Partitionen und Daten auf dem ausgewählten Laufwerk.

## Sicherheit und Feedback

[Sicherheitsrichtlinie](SECURITY.md) · [Issues](../../issues)

## Lizenz

**Proprietäre Software – Closed Source.**

© 2026 IRONVEIL X. Alle Rechte vorbehalten. Der Quellcode wird nicht veröffentlicht oder zur Verfügung gestellt. Dieses Repository dient der öffentlichen Dokumentation und Bereitstellung von Releases. Es wird keine Open-Source-Lizenz gewährt. Maßgeblich sind gegebenenfalls die separat bereitgestellten Nutzungsbedingungen.
