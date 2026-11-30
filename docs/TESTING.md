# Prüfplan

Diese Liste beschreibt noch auszuführende Regressionstests. Sie ist kein Prüfprotokoll und bestätigt keine bestandenen Tests.

## Mathematik

- [ ] Sinus und Cosinus zeigen die erwarteten Frequenzanteile.
- [ ] Komplexer Einheitskreis: konstanter Betrag, positiver Frequenzindex.
- [ ] Alle Koeffizienten rekonstruieren die abgetastete Funktion innerhalb numerischer Toleranz.
- [ ] Bei reduzierter Zeigerzahl stimmt die Projektion mit der rekonstruierten, nicht zwangsläufig der ursprünglichen Kurve überein.
- [ ] Zeta(2) liegt nahe pi²/6; Zeta(0,5 + 14,134725 i) liegt nahe null.
- [ ] Primzahlliste enthält 25 Werte bis 100.
- [ ] Waterfall und Spektrogramm folgen dem aktuellen Zeitzeiger.

## Oberfläche

- [ ] 320, 360, 390 und 412 CSS-Pixel Breite, Hoch- und Querformat.
- [ ] Kein horizontaler Überlauf, keine überdeckten Schaltflächen.
- [ ] Play All ohne vertikales Scrollen im Player; Pause, Weiter, Zurück und Beenden.
- [ ] Drawer, Tastaturfokus, Swipe, Rotation, Zoom und Vollbild.
- [ ] Eigene Formeln speichern, Browser neu laden und wiederherstellen.

## Audio

- [ ] Wechsel zwischen Sinus, Sägezahn und Zeta invalidiert alte Audiodaten.
- [ ] Gewählte Quelle entspricht der aktuell ausgewählten Formel.
- [ ] Einzeldurchlauf und periodische Wiedergabe erzeugen unterscheidbare Signale.
- [ ] WAV-Header, Kanalzahl, Abtastrate und Datenlänge stimmen.
- [ ] Hörtest auf Android und Desktop; Stille, Clipping und Nahtsprünge prüfen.

## Fehlerbericht

Version/Commit, Gerät, Browser, Bildschirmgröße, Formel, Einstellungen, Schritte, erwartetes und tatsächliches Ergebnis festhalten. Keine sensiblen Daten veröffentlichen. Sicherheitsprobleme vertraulich melden (siehe [SECURITY.md](../SECURITY.md)).
