# IRONVEIL X

**Laufwerksverschlüsselungsmanager für Windows**

[English](README.md) | [Deutsch](README.de.md)

IRONVEIL X kombiniert ein verschlüsseltes IVXFS-Datenvolume mit einer separaten BitLocker-geschützten Startpartition und einer grafischen Dateiverwaltung für Wechseldatenträger.

## Technologie und Entwicklung

- **Plattform:** Windows
- **Laufzeit und Entwicklungsplattform:** .NET 10
- **Oberfläche:** grafische Desktop-Anwendung (DE/EN)
- **Speichertechnik:** IVXFS, GPT und Windows BitLocker
- **Kryptografie:** AES-256-GCM, XTS-AES-256, Argon2id und TOTP
- **Veröffentlichungsmodell:** Closed Source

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
