# Freezer 2.44.0 · Windows

- **Wiederherstellung:** neue Hauptmenüseite mit Registry-Ausgangswerten, CPU-, Maus-, Timeout-, Farb- und Auflösungssicherungen. Einzeln oder gesammelt zurücksetzen. Fehler behalten ihre Sicherung für einen erneuten Versuch.
- **Gaming-Sitzung:** Startvorschau, spielbezogenes Fadenkreuz-Preset und gespeichertes Sitzungsjournal. Nach erkanntem Spielende (10 Sekunden ohne Spielprozess) werden die zusätzlich aktivierten Spiel-Tweaks und der vorherige Fadenkreuzzustand zurückgesetzt. Wird innerhalb von drei Minuten kein Spielprozess erkannt, endet die Sitzung ebenfalls. Eine unvollständige Sitzung wird beim nächsten Start zur Prüfung angeboten.
- **Farben:** tatsächliche Ausgangswerte werden vor Profiländerungen gesichert. Automatische Profile stellen nach Spielende die gesicherten Werte wieder her. Eine gestartete kombinierte Sitzung hält zusätzlich ihre eigenen Ausgangswerte fest.
- **Leistung:** Framezeit-Verlauf mit höchstens 600 Spitzenwerten pro Diagramm, bis zu 40 gespeicherte Diagramme, Vergleichskontext für Szene/Route/Grafikwerte und Hinweise bei unterschiedlichen Bedingungen.
- **Assistent:** Empfehlungen anhand gespeicherter GPU-, CPU- und RAM-Messwerte. Nicht erfasste VRAM-/Temperaturwerte werden nicht geschätzt. Hinweise erklären Nutzen, Nebenwirkung und Rückweg.
- **Fadenkreuz:** Favoriten, Vorschau auf drei Hintergründen, `.fzc`-Import/Export einschließlich eigener Bilder sowie drei Sekunden sichtbare Monitorbezeichnungen. Die Galerie lädt maximal 24 Vorschauen; weitere Presets bleiben über die Auswahl erreichbar.
- **Bedienung:** dunkel gezeichnete, abgerundete Auswahlfelder und eine dauerhaft erreichbare Aktionsleiste. Seiten werden weiterhin erst beim Öffnen erzeugt.
- **Ressourcen:** Sensorabfragen im Hintergrund pausiert, sichtbare Hardwareabfragen alle 1,5 Sekunden, FPS-Anzeige alle 0,5 Sekunden. Hardwareidentität wird einmal pro Programmstart gelesen. Der zusätzliche Sitzungsmonitor läuft nur bei einer gestarteten Sitzung. Lokale Startzeit-/Speicheraufnahme in `startup-metrics.txt`.
- **Updates:** freiwilliger Download mit Fortschritt, Abbruch, SHA-256-Prüfung und fester GitHub-Quelle. Nativer C#-EXE-Austausch mit Sicherung und 30 Sekunden Startbestätigung; automatischer Rückweg bei fehlgeschlagenem Start. Kein PowerShell-Skript mehr für den EXE-Austausch.

## Grenzen und Wiederherstellung

- Windows 10/11 mit .NET Framework. Linux und macOS sind noch nicht verfügbar.
- Ein Prüfsummenabgleich bestätigt die Dateiintegrität; die EXE ist nicht digital signiert.
- Der native Updater benötigt Schreibzugriff auf den Installationsordner. Die alte EXE bleibt als `.previous.bak` erhalten. Bei einem Schreibfehler bleibt die Sicherung erhalten; Diagnoseergebnisse liegen unter `%LOCALAPPDATA%\Freezer\update-*`.
- Fortnite-Potato-Grafik bleibt eine ausdrücklich gewählte, dauerhafte Einstellung und wird über ihren eigenen Reset oder die Wiederherstellungsseite zurückgenommen. Externe NVIDIA-Profile-Inspector-Importe müssen weiterhin dort zurückgesetzt werden.
- Exklusives Vollbild oder Anti-Cheat kann das normale Overlay blockieren. Freezer injiziert keinen Code in Spiele.
- Monitor- und Treiberaktionen können vom Gerät abgelehnt werden. Nach einem getrennten Monitor bitte erneut verbinden und Wiederherstellung wiederholen.
- Für nicht gesicherte Änderungen älterer Versionen können keine ursprünglichen Werte nachträglich rekonstruiert werden. Bestehende Spiel-/Stretch-/Farbzuweisungen werden beibehalten.
- Die neuen Hilfetexte sind zunächst deutsch. Bestehende übersetzte Bereiche bleiben erhalten.

## Prüfung

Release-Build erfolgreich. `test244.ps1` enthält isolierte Prüfungen für Preset-Grenzen, atomare Dateien, Registry-Rücksetzung mit Schutz externer Änderungen, Einstellungsübernahme, sieben Ansichten in zwei Größen, die feste Aktionsleiste, Sitzungs-Rücksetzung und Paketintegrität. Zwei separate Test-EXEs prüfen erfolgreichen Update-Start und automatischen Rollback. Die Tests verändern keine produktiven Gaming-Einstellungen.

Ein echter Fortnite-Lauf, reale NVIDIA-/AMD-Treiberänderungen, exklusive Vollbildspiele und physische Monitorwechsel wurden in dieser Umgebung nicht durchgespielt. Deshalb gibt es keine garantierten FPS-/Latenzzuwächse und keine behaupteten Ergebnisse solcher Tests.

