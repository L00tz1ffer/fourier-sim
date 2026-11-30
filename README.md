# Fourier Studio

Interaktiver Fourier-Simulator für reelle und komplexe Funktionen, Frequenzanalyse, animierte Zeigerketten und mathematische Sonifikation. Die Anwendung besteht aus einer eigenständigen HTML-Datei mit CSS und kommentiertem Plain JavaScript.

**Version:** 9.0 · **Sprache:** Deutsch · **Lizenz:** PSPC 1.0 (proprietär)

## Funktionen

- Reelle und komplexe Kurven, isometrische 3D-Ansicht und animierte Fourier-Kreise mit Abwicklung des Realteils.
- Frequenzspektrum, Spektrogramm (STFT) und animiertes Waterfall-Diagramm mit Zeitzeiger.
- 23 vorbereitete Beispiele, darunter Sinus, Cosinus, Rechteck, Sägezahn, Kleeblatt, Lissajous-Figuren, Chirps, Riemann-Zeta und Primzahlen bis 100.
- Eigene reelle und imaginäre Gleichungen, Formel-Taschenrechner, Überlagerung mehrerer Signale und lokale Speicherung mittels IndexedDB.
- Geführter Lernmodus „Play All“: Formeln nach berechneter Komplexität sortieren und die sieben Ansichten mit Animationen und Erklärungen durchlaufen.
- Responsive Navigation, Zoom, Vollbild und Rotation räumlicher Ansichten.
- Audio-Wiedergabe, WAV-Export und CSV-Export der Fourier-Koeffizienten.

## Bedienung

Bei entsprechender Autorisierung durch den Rechteinhaber kann die Datei `index.html` in einem aktuellen Browser geöffnet werden. Es sind keine externen JavaScript-Bibliotheken oder Build-Schritte erforderlich. GitHub Pages ist nicht Bestandteil dieser Anleitung.

1. Im Menü „Gleichungen“ ein Beispiel auswählen oder eigene Formeln eingeben.
2. Die gewünschte Ansicht wählen; auf mobilen Geräten stehen Ansichtswechsel und Swipe-Navigation zur Verfügung.
3. Die Animation starten oder den Zeitregler manuell bewegen.
4. Über „Play All“ den geführten Lernmodus aufrufen.
5. Über „Ton, WAV und MP3“ die Audioquelle und das Wiedergabeverfahren einstellen.

## Mathematik und Darstellung

Die Zeitvariable `t` läuft im normierten Intervall von 0 bis 1. Eine komplexe Funktion besteht aus einem Realteil und einem Imaginärteil:

```text
z(t) = Re(t) + i · Im(t)
```

Die diskrete Fourier-Transformation zerlegt die abgetastete Funktion in komplexe Koeffizienten. Jeder Koeffizient beschreibt eine Kreisbewegung mit Amplitude, Phase und Frequenz. Die Summe der Zeiger rekonstruiert das Signal. In der Abrollansicht entspricht die vertikale Projektion der Zeigerspitze dem Realteil der rekonstruierten Kurve.

Die Kurzzeit-Fourier-Transformation analysiert kleinere Zeitfenster. Das Spektrogramm kodiert die Frequenzstärke farblich; das Waterfall-Diagramm zeigt die aufeinanderfolgenden Spektren räumlich.

### Eigene Gleichungen

| Beispiel | Realteil | Imaginärteil |
| --- | --- | --- |
| Sinus | `sin(2*pi*3*t)` | `0` |
| Kreis | `cos(2*pi*t)` | `sin(2*pi*t)` |
| Rechteck | `sign(sin(2*pi*3*t))` | `0` |
| Riemann-Zeta | `zetare(0.5,40*t)` | `zetaim(0.5,40*t)` |
| Primzahl-Zeiger | `primewave(t)` | `primeimag(t)` |

Die Zeta-Funktion wird numerisch approximiert. Das endliche Euler-Produkt über Primzahlen bis 100 ist nicht mit dem unendlichen Euler-Produkt gleichzusetzen. Die Fourier-Zerlegung einer endlichen Stichprobe ist ebenfalls kein Beweis der Riemannschen Vermutung.

## Audio und Export

Der Audio-Renderer kann die ausgewählte Formel, die Summe aktiver Ebenen oder eine noch ungespeicherte Formeleingabe verwenden. Neben periodischer Wiedergabe stehen geglättete Wiederholung, direkter Einzeldurchlauf und hörbare Trägermodulation zur Verfügung.

Für nichtperiodische Kurven wie Riemann-Zeta empfiehlt sich der automatische Modus oder ein Einzeldurchlauf. Harte Wiederholungen können zusätzliche Oberwellen erzeugen. Trägermodulation ist eine Sonifikation und nicht die unveränderte Wellenform.

Der WAV-Export erfolgt lokal im Browser. MP3 kann bei entsprechender Autorisierung beispielsweise mit einem separat installierten FFmpeg erzeugt werden:

```sh
ffmpeg -i fourier.wav -codec:a libmp3lame -b:a 128k fourier.mp3
```

Ein MP3-Encoder ist nicht in der HTML-Datei eingebettet.

## Quellcode und Erweiterung

Die zentralen JavaScript-Klassen in `index.html` sind:

| Klasse | Zuständigkeit |
| --- | --- |
| `Formula` | Formelauswertung |
| `NumberTheory` | Zeta- und Primzahlfunktionen |
| `Fourier` | Frequenzanalyse |
| `View` | Diagramme und Interaktion |
| `Store` | Lokale Speicherung |
| `AudioExport` | Audioerzeugung und Export |
| `Course` | Geführte Animationen |

Änderungen und Erweiterungen sind ausschließlich im Rahmen einer entsprechenden Autorisierung zulässig. Die Anwendung speichert Formelsätze browserlokal; sie werden nicht automatisch zwischen Geräten synchronisiert.

## Bekannte Einschränkungen

- Numerische Genauigkeit und Frequenzauflösung hängen von der Abtastung und Fenstergröße ab.
- Die Darstellung hoher Frequenzen und komplexer Kurven hängt von der verfügbaren Auflösung ab.
- IndexedDB, Sprachausgabe und Audio-Wiedergabe hängen vom Browser ab.
- Die mobile Oberfläche und Audioausgabe sind nicht abschließend auf allen Geräten getestet.

## Weitere Projektdokumentation

| Dokument | Inhalt |
| --- | --- |
| [CHANGELOG.md](CHANGELOG.md) | Entwicklungs- und Versionshistorie |
| [VERSION](VERSION) | Aktueller Anwendungsstand |
| [Technische Architektur](docs/ARCHITECTURE.md) | Datenfluss, Klassen und numerische Konventionen |
| [Quellcode-Konventionen](docs/CODING_STYLE.md) | Einrückung, Variablennamen und Kommentare |
| [Prüfplan](docs/TESTING.md) | Geplante Mathematik-, UI- und Audio-Regressionstests |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Voraussetzungen und Ablauf autorisierter Beiträge |
| [SECURITY.md](SECURITY.md) | Vertrauliche Sicherheitsmeldungen |
| [PRIVACY.md](PRIVACY.md) | Technische Hinweise zur Datenverarbeitung |
| [LICENSE.md](LICENSE.md) | Maßgebliche proprietäre Lizenz |
| [license.lock.json](license.lock.json) | Herkunft der Lizenzvorlage |

## Lizenz und Kontakt

Copyright © 2026 L00tz1ffer. Alle Rechte vorbehalten.

Dieses Projekt ist proprietäre Software unter der [PSPC License 1.0](LICENSE.md) (`LicenseRef-PSPC-1.0`), keine Open-Source-Software. Die öffentliche oder technische Zugänglichkeit stellt keine allgemeine Nutzungs-, Änderungs- oder Weiterverbreitungserlaubnis dar. Maßgeblich sind die Lizenzbedingungen und etwaige separate Autorisierungen. Die Herkunft der Lizenzvorlage ist in [license.lock.json](license.lock.json) dokumentiert.

- [Offizielles Repository](https://github.com/L00tz1ffer/fourier-sim)
- [Rechteinhaber und Lizenzkontakt](https://github.com/L00tz1ffer)
- [Zentrale Lizenzvorlage](https://github.com/L00tz1ffer/lmedia-permissive-license)
