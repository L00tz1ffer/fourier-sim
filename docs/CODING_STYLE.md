# Quellcode-Konventionen

Fourier Studio bleibt eine eigenständige HTML-Datei, damit die Anwendung ohne Build-Schritt und externe Bibliotheken verwendet werden kann.

## Formatierung

- Vier Leerzeichen pro Einrückungsebene, keine Tabs.
- UTF-8, LF-Zeilenenden und abschließender Zeilenumbruch.
- Leerzeichen um binäre Operatoren sowie nach Kommas.
- Eine Deklaration oder Anweisung pro Zeile, wo dies der Lesbarkeit dient.
- Längere Ausdrücke und Datenlisten in nachvollziehbare Abschnitte gliedern.
- HTML-Text und mathematische Formelstrings nicht durch unbedachte Formatierung verändern.

## Namen und Kommentare

- Sprechende englische Bezeichner in camelCase für Funktionen und Variablen, PascalCase für Klassen.
- Einheiten und Koordinatensysteme im Namen verdeutlichen, beispielsweise sampleRate, canvasWidth und pixelsPerSignalUnit.
- Kurze mathematische Bezeichner nur dort verwenden, wo sie unmittelbar einer Formel entsprechen.
- Kommentare erklären Zweck, mathematische Annahmen, Datenfluss und nicht offensichtliche Entscheidungen; sie wiederholen nicht bloß den Code.
- Bestehende DOM-IDs, gespeicherte Datenfelder und interne Austauschformate nur mit einer gezielten Migration ändern.

## Prüfungen

Bei einem reinen Refactoring sollen Formelwerte, Frequenzkoeffizienten, Canvas-Zeichenoperationen und WAV-Daten unverändert bleiben. Zusätzlich sind echte Browserprüfungen notwendig, insbesondere für mobile Layouts, Animationen und IndexedDB. Siehe [Prüfplan](TESTING.md).

Änderungen und automatisierte Verarbeitung setzen eine entsprechende Autorisierung nach [PSPC 1.0](../LICENSE.md) voraus.
