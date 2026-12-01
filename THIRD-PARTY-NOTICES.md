# Third-party notices / Drittanbieter-Lizenzen

Known dependencies in the available development project / Bekannte Abhängigkeiten im vorliegenden Entwicklungsprojekt:

| Component / Komponente | Version | Licence / Lizenz |
|---|---|---|
| Konscious.Security.Cryptography.Argon2 | 1.3.1 | [MIT – package and licence](https://www.nuget.org/packages/Konscious.Security.Cryptography.Argon2/1.3.1) |
| Konscious.Security.Cryptography.Blake2 | At least 1.1.1 (resolved version to be verified) | [MIT – upstream licence](https://github.com/kmaragon/Konscious.Security.Cryptography/blob/master/LICENSE) |
| QRCoder | 1.8.1 | [MIT – package and licence](https://www.nuget.org/packages/QRCoder/1.8.1) |
| System.Memory | >= 4.5.4 declared transitively by Argon2; actual inclusion/version to be verified | [NuGet package](https://www.nuget.org/packages/System.Memory/4.5.4) |
| .NET runtime, WPF and Windows Forms | .NET 10 (exact runtime patch version to be verified) | [Microsoft redistribution and licensing information](https://github.com/dotnet/core/blob/main/license-information.md) |
| Inno Setup | 7 (exact compiler version to be verified) | [Inno Setup License](https://jrsoftware.org/files/is/license.txt) |

This is a preliminary dependency inventory, not the complete attribution bundle. Before distributing binaries, verify the exact resolved runtime and transitive dependencies, installer components and their original copyright and licence notices; include the required original notices with the distributed software.

Dies ist eine vorläufige Übersicht, kein vollständiges Lizenzpaket. Vor Binärveröffentlichung die tatsächlich eingebundenen Laufzeit- und transitiven Abhängigkeiten sowie Installer-Komponenten und deren Original-Lizenz- und Copyright-Hinweise prüfen; erforderliche Originalhinweise mit der Software ausliefern.

Original licence sources / Original-Lizenzquellen: [Konscious cryptography](https://github.com/kmaragon/Konscious.Security.Cryptography/blob/master/LICENSE), [QRCoder](https://github.com/Shane32/QRCoder/blob/master/LICENSE.txt). The MIT copyright and permission notices must accompany distributed copies where required; links alone do not replace them. / Die erforderlichen MIT-Copyright- und Lizenzhinweise müssen den ausgelieferten Kopien beigefügt werden; Links allein ersetzen sie nicht.

## Distribution checklist / Auslieferungscheckliste

The known licences are compatible with proprietary binary distribution when their conditions are satisfied. Inno Setup's existing copyright notices and website addresses must be retained. Verify the resolved NuGet dependency graph (including transitive packages), the actual self-contained runtime packs and their original licence and third-party notice files. Include all required original notices with the installer and installed application, as well as portable distributions. The published installer has not been independently inspected; this document alone does not establish compliance.

Die bekannten Lizenzen erlauben bei Einhaltung ihrer Bedingungen die proprietäre Binärverteilung. Vorhandene Copyright-Hinweise und Website-Adressen von Inno Setup sind zu erhalten. Prüfe den tatsächlich aufgelösten NuGet-Abhängigkeitsbaum (einschließlich transitiver Pakete), die eingebundenen Runtime-Pakete und deren originale Lizenz- und Drittanbieterhinweise. Alle erforderlichen Originalhinweise sind mit Installer, installierter Anwendung und portablen Ausgaben auszuliefern. Der veröffentlichte Installer wurde nicht unabhängig geprüft; dieses Dokument allein weist keine Lizenzkonformität nach.
