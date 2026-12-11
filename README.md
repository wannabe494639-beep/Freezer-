# Freezer 2.44.0

Native Windows-App mit C# und WinForms.

[Windows herunterladen](https://github.com/wannabe494639-beep/Freezer-/releases/latest/download/Freezer-latest.exe) · [Releases und Quellcode](https://github.com/wannabe494639-beep/Freezer-/releases/latest) · [Website](https://freezer-boost-hub.base44.app/#download)

Windows ist verfügbar. Linux und macOS sind für spätere Versionen geplant.

## Neu in 2.44.0
- Zentrale Wiederherstellung mit gesicherten Ausgangswerten.
- Gaming-Sitzung mit Vorschau, Fadenkreuz-Zuweisung und Rückweg nach Spielende.
- Framezeit-Verlauf, Vergleichskontext und messwertbasierte Empfehlungen.
- Fadenkreuz-Galerie mit Favoriten, Import/Export und Monitor-Identifikation.
- Dunkle runde Auswahlfelder und feste Aktionsleiste.
- Optionaler Download mit SHA-256-Prüfung sowie nativer EXE-Austausch mit Sicherung und Startbestätigung.

[Details, Prüfungen und Einschränkungen](RELEASE-2.44.0.md)

## Quellcode und Build
Das vollständige Quellarchiv liegt unter `source/Freezer-2.44.0-Source.zip`. Entpacken, `build.ps1` ausführen; `test244.ps1` enthält die isolierten Prüfungen. Die App nutzt Windows mit .NET Framework.

## Künftige Releases
Das passende Quellarchiv zuerst committen. Ein Branch `release/vX.Y.Z` mit dem Archiv startet GitHub Actions. Der Workflow kompiliert und prüft das Paket, bevor er versionierte EXE, `Freezer-latest.exe`, SHA-256-Datei und Source-ZIP veröffentlicht. Die Website ermittelt das neueste Release automatisch.
