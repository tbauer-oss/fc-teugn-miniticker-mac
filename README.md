# FC Teugn Miniticker · Mac-Testversion 0.1.1

Native AppKit-/WebKit-App, macOS 13+, Universal-Binary für Intel und Apple Silicon.

Version 0.1.1 verwendet die dauerhafte Vereinsadresse `https://fc-teugn.de`.
Sie ersetzt Version 0.1.0, die noch an die inzwischen stillgelegte Serveradresse
gebunden war. Zum Aktualisieren die neue App herunterladen und die bisherige ersetzen.

Download: https://fc-teugn.de/#/ticker-pc

## Funktionen

Ergebnis und Wappen oder vollständiger BFV-Ticker, verschiebbares Fenster,
optional im Vordergrund und Weiterlaufen über ein Symbol in der Mac-Menüleiste.
Die Anzeige wird regelmäßig neu verbunden. Die App muss laufen.
Keine Passwörter im Paket, kein Autostart und keine nativen Torbenachrichtigungen.

## Build und Prüfung

Dieses eigenständige Repository enthält ausschließlich den Mac-Miniticker.
`bash build.sh` benötigt macOS mit Xcode-Kommandozeilenwerkzeugen. Es kompiliert
für Intel und Apple Silicon und prüft URL-Freigaben, die begrenzte WebKit-Brücke,
Fenster, Menü, Vordergrund-Option, Ansichten und den öffentlichen Webseitenaufruf.
Die Ausgabe erhält eine lokale Ad-hoc-Signatur und eine SHA-256-Prüfsumme.

Der Workflow `.github/workflows/mac-test.yml` startet ausschließlich manuell
auf einem Standard-Mac-Runner, mit zehn Minuten Zeitlimit und einem Tag
Aufbewahrung des Build-Artefakts. Die ausführbaren Prüfungen laufen auf Intel;
Apple Silicon wird kompiliert. Ein manueller Bedienungstest auf einem echten Mac
wird dadurch nicht ersetzt.

## Sicherheit und Verteilung

Nur die eigene HTTPS-Anzeige darf die native Nachrichtenbrücke verwenden.
Externe Links sind auf die Vereinsseite und BFV begrenzt. Medienberechtigungen,
Uploads und fremde Top-Level-Navigation sind gesperrt. TLS-Prüfung bleibt aktiv.

Die lokale Ad-hoc-Signatur bestätigt keinen Herausgeber. Eine Apple-Developer-ID
und Notarisierung sind noch nicht vorhanden; macOS kann das Öffnen blockieren.
Das Build-Skript deaktiviert keine Sicherheitsfunktionen und entfernt keine Quarantäne.
