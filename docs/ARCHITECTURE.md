# Technische Architektur

Die Anwendung besteht aus `index.html`. HTML beschreibt die Bedienelemente, CSS organisiert die responsive Oberfläche, Plain JavaScript übernimmt Berechnung und Interaktion.

## Datenfluss

    Formeleingabe / gespeicherte Ebenen
              |
              v
    komplexe Abtastwerte Re(t), Im(t)
              |
              +----> Zeitkurve / komplexe Ebene / Isometrie
              |
              +----> FFT ----> Koeffizienten / Zeigerrekonstruktion
              |
              +----> STFT ---> Spektrogramm / Waterfall

Der Audiozweig wählt die gewünschte Signalquelle und ein eigenes Wiedergabeverfahren. Eine hörbare Trägermodulation verändert die Signalrepräsentation absichtlich.

## Klassen

| Klasse | Verantwortung |
| --- | --- |
| Formula | Mathematische Ausdrücke |
| NumberTheory | Numerische Zeta- und Primzahlfunktionen |
| Fourier | Diskrete Frequenzanalyse |
| View | Diagramme und Interaktion |
| Store | IndexedDB-Speicherung |
| AudioExport | Audioberechnung und Export |
| Course | Geführter Lernmodus |

## Numerische Konventionen

- Normierte Zeit t im Intervall 0 bis 1.
- Abtastgrößen 128, 256, 512 und 1024.
- Frequenzauflösung hängt von der Abtastung und dem Analysefenster ab.
- Zeigerlängen sind Koeffizientenbeträge; die vertikale Projektion der gesamten Zeigerkette ergibt den rekonstruierten Realteil.
- Die Zeta-Auswertung ist numerisch; das endliche Euler-Produkt ist eine Approximation im geeigneten Konvergenzbereich.

## Speicherung und Laufzeit

Die Datenbank heißt `FourierStudio` (Schema-Version 1). Die Anwendung ist nicht auf einen Paketmanager oder externen JavaScript-CDN angewiesen. Browser-APIs stellen Canvas, Audio, Speicherung und optionale Sprachausgabe bereit. MP3 benötigt einen separaten Encoder.

Diese Beschreibung dokumentiert den vorhandenen Stand, keine Zusicherung zukünftiger Schnittstellen. Änderungen setzen eine Autorisierung gemäß [Lizenz](../LICENSE.md) voraus.
