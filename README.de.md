# IRONVEIL X · V2.0.0

**Laufwerksverschlüsselungsmanager für Windows**

[English](README.md) | [Deutsch](README.de.md)

IRONVEIL X kombiniert ein verschlüsseltes IVXFS-Datenvolume mit einer separaten BitLocker-geschützten Startpartition und einer grafischen Dateiverwaltung für Wechseldatenträger.

## Technologie und Entwicklung

![Plattform: Windows](https://img.shields.io/badge/Plattform-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white) ![Laufzeit: .NET 10](https://img.shields.io/badge/Laufzeit-.NET%2010-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) ![Oberfläche: Desktop · EN/DE](https://img.shields.io/badge/Oberfl%C3%A4che-Desktop%20%C2%B7%20EN%2FDE-334155?style=for-the-badge)

![Speicher: IVXFS · GPT · BitLocker](https://img.shields.io/badge/Speicher-IVXFS%20%C2%B7%20GPT%20%C2%B7%20BitLocker-0369A1?style=for-the-badge) ![Verschlüsselung: AES-256-GCM · XTS-AES-256](https://img.shields.io/badge/Verschl%C3%BCsselung-AES--256--GCM%20%C2%B7%20XTS--AES--256-0F766E?style=for-the-badge)

![Schlüsselableitung: Argon2id](https://img.shields.io/badge/Schl%C3%BCsselableitung-Argon2id-0F766E?style=for-the-badge) ![Authentifizierung: TOTP · 2FA](https://img.shields.io/badge/Authentifizierung-TOTP%20%C2%B7%202FA-0F766E?style=for-the-badge) ![Lizenz: Closed Source](https://img.shields.io/badge/Lizenz-Closed%20Source-475569?style=for-the-badge)

## Aktueller Entwicklungsstand

**V2.0.0 – Veröffentlicht am 1. Dezember 2026.** [Kostenlos herunterladen](https://github.com/JeromeX/Ironveil-X/releases/tag/v2.0.0). Ein unabhängiges Sicherheitsaudit liegt nicht vor; umfassende Kompatibilitäts- und Regressionstests wurden nicht unabhängig verifiziert.

## Kryptografisches Design

| Komponente | Technologie | Zweck |
|---|---|---|
| IVXFS | AES-256-GCM | Authentifizierte Verschlüsselung von Dateiinhalten und Dateinamen |
| Passwortableitung | Argon2id (128 MiB, 3 Iterationen, 4 parallele Bahnen) | Speicherintensive passwortbasierte Schlüsselableitung |
| Schlüsselableitung | HKDF-SHA512 | Ableitung zweckgebundener Schlüssel |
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

## Schutzprofile und Sicherheitsarchitektur

| Profil | Authentifizierung |
|---|---|
| Standard | Passwort und lokales QR-basiertes TOTP |
| Enhanced | Passwort, TOTP und kompatible TPM-gestützte lokale Bindung |
| Hardware | Passwort, TOTP und kompatible RSA-PIV-Smartcard oder YubiKey |

Standard und Hardware können optional einen unabhängigen HTTPS-Authenticator-Dienst mit IVXFS6 und externem Rollback-Prüfstand verwenden. Der Offlinebetrieb mit lokalem TOTP bleibt möglich. Hardwareprofile erfordern erfolgreiche kryptografische Kompatibilitätsprüfungen.

- Lokaler DPAPI-geschützter Rollback-Prüfstand mit zusätzlichen Prüfungen vor Export und Änderungen.
- Aktive IVXFS-Schlüsselpuffer werden nicht verschoben und bei Freigabe gezielt überschrieben. Dies schützt nicht vor Speicherabbildern, Auslagerung oder einem kompromittierten Betriebssystem.
- Der Manager läuft mit Administratorrechten; vollständige Rechteisolierung besteht nicht.
- Sitzungsdauer zunächst 60 Minuten, verlängerbar; die fünfminütige Inaktivitätssperre bleibt aktiv. Tray-Integration und zweisprachiges Handbuch.
- Optionale lokale Authenticode-Signierung. Selbstsignierte Zertifikate sind nicht öffentlich vertrauenswürdig.

## Implementierungsstand der Dokumentation

Die Anwendung wird mit C#, .NET 10 und WPF entwickelt. Die beschriebenen Mechanismen basieren auf dem privaten Entwicklungsquellcode und dem integrierten Handbuch, nicht auf einem unabhängigen Sicherheitsaudit. Lokales TOTP ist kein unabhängiger kryptografischer Schlüsselfaktor. Wird auch der lokale Prüfstand zurückgesetzt, kann die lokale Prüfung einen Rollback nicht sicher erkennen. Der optionale HTTPS-Dienst benötigt eine Verbindung und einen geschützten Server.

## Screenshots – V2.0.0

### Gesperrtes Volume

![Gesperrtes Volume](screenshots/2026-12-01%2019_14_36-IRONVEIL%20X.png)

### Schutzprüfung und Entsperrung

![Schutzprüfung und Entsperrung](screenshots/2026-12-01%2019_17_36-IRONVEIL%20X.png)

### Verschlüsselte Dateiverwaltung

![Verschlüsselte Dateiverwaltung](screenshots/2026-12-01%2019_17_49-IRONVEIL%20X.png)

### Integriertes Handbuch

![Integriertes Handbuch](screenshots/2026-12-01%2019_18_09-IRONVEIL%20X.png)

### Deutsche Oberfläche

![Deutsche Oberfläche](screenshots/2026-12-01%2019_18_40-IRONVEIL%20X.png)

### Sitzungs- und Schließdialog

![Sitzungs- und Schließdialog](screenshots/2026-12-01%2019_19_03-IRONVEIL%20X.png)

### Infobereich und verbleibende Sitzungszeit

![Infobereich und verbleibende Sitzungszeit](screenshots/2026-12-01%2019_19_24-.png)

[Archiv der bisherigen Version](https://github.com/JeromeX/Ironveil-X/tree/archive/2026-12-01)

## Videodemonstration

[Videodemonstrationen](docs/DEMO.md) · [Änderungsprotokoll V2.0.0](CHANGELOG.md)

## Downloads

[Releases](../../releases)

> [!WARNING]
> Die Ersteinrichtung löscht alle vorhandenen Partitionen und Daten auf dem ausgewählten Laufwerk.

## Sicherheit und Feedback

[Sicherheitsrichtlinie](SECURITY.md) · [Issues](../../issues)

## Lizenz

**Proprietäre Software – Closed Source.**

© 2026 IRONVEIL X. Alle Rechte vorbehalten. Der Quellcode wird nicht veröffentlicht oder zur Verfügung gestellt. Dieses Repository dient der öffentlichen Dokumentation und Bereitstellung von Releases. Es wird keine Open-Source-Lizenz gewährt. Maßgeblich sind gegebenenfalls die separat bereitgestellten Nutzungsbedingungen.

**Kostenloses, nichtkommerzielles Entwicklungsprojekt. Benutzung auf eigene Gefahr; zwingende gesetzliche Haftung bleibt unberührt.**

[Proprietäre Lizenz](LICENSE.md) · [Haftungshinweise](DISCLAIMER.md) · [Drittanbieter-Lizenzen](THIRD-PARTY-NOTICES.md) · [Datenschutzhinweise](PRIVACY.md)
