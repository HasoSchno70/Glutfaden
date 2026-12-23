# Glutfaden

*Deutsch | [English](README.en.md)*

**Muster für Kreuzstich und Diamond Painting entwerfen**: von Hand zeichnen
oder ein Bild umwandeln lassen, in der Vorschau ansehen, wie es gestickt
aussieht, und als Anleitung mit Garnliste ausgeben.

[![Prüfen](https://github.com/HasoSchno70/Glutfaden/actions/workflows/pruefen.yml/badge.svg)](https://github.com/HasoSchno70/Glutfaden/actions/workflows/pruefen.yml)
![Drachenhauch 2026.62+](https://img.shields.io/badge/Drachenhauch-2026.62%2B-e8682a)
![GTK 3](https://img.shields.io/badge/GTK-3-4a86cf)
![Lizenz MIT oder Apache 2.0](https://img.shields.io/badge/Lizenz-MIT%20oder%20Apache%202.0-blue)

![Glutfaden mit dem Muster „Ballonfahrt“](docs/bilder/de/editor.png)

Glutfaden ist die Portierung von [PySticky](https://github.com/HasoSchno70/Pysticky)
(Python + PySide6) nach [Drachenhauch](https://github.com/HasoSchno70/Drachenhauch),
einem modernen BASIC. Beide lesen dieselben `.pxs`-Dateien.

## Bilder

| Bild importieren | So sieht es gestickt aus |
| :---: | :---: |
| ![Bild importieren](docs/bilder/de/import.png) | ![Muster-Vorschau auf Aida-Stoff](docs/bilder/de/vorschau.png) |
| **Symbole, Rückstiche und Fortschritt** | **Helles Thema** |
| ![Nahansicht mit Symbolen und erledigten Stichen](docs/bilder/de/nah.png) | ![Glutfaden im hellen Thema](docs/bilder/de/hell.png) |
| **Statistik und Garnverbrauch** | **Garn-Vorrat und Einkaufsliste** |
| ![Muster-Statistiken](docs/bilder/de/statistik.png) | ![Garn-Vorratsliste](docs/bilder/de/vorrat.png) |
| **Diamond Painting** | **Anleitung als PDF** |
| ![Drill-Vorschau](docs/bilder/de/diamond.png) | ![Deckblatt, Garnliste und eine Musterseite](docs/bilder/de/pdf.png) |

Das Motiv ist eine eigene Zeichnung und liegt im Repo
([ballonfahrt.svg](docs/bilder/ballonfahrt.svg)). Zum Nachmachen: importieren
mit 120 × 90 Stichen, höchstens 32 Farben, ohne Dithering, Confetti 3.

## Was es kann

### Zeichnen
- 15 Werkzeuge: Stift, Radierer, Füllen, Pipette, Linie, Rechteck, Ellipse,
  Vieleck, Text, Farbverlauf, Rückstich, Auswahl, Lasso, Fortschritt und Hand
- Ganze, halbe, Viertel- und Dreiviertelstiche, Rückstiche, französische
  Knoten, Perlen und Drills
- Ebenen mit Deckkraft, Sperre und Notiz; Spiegeln beim Zeichnen bis achtfach;
  magnetisches Raster; Rückgängig auch für Umbauten an Ebenen
- Pinselbreite nach Stiftdruck, Zoom mit zwei Fingern (einschaltbar)

### Garne und Farben
- 19 Paletten: DMC (auch Light Effects und Diamant), Anchor, Madeira, Cosmo,
  Olympus, Weeks Dye Works, Valdani, Venus, Finca, Sullivans, Riolis Gamma,
  Classic Colorworks, Gentle Art, Mill Hill Beads und drei für Diamond Painting
- Blends aus zwei Garnen in einer Nadel
- Palette eines ganzen Musters umwandeln, Farben ersetzen, tauschen und
  zusammenführen, Farb-Harmonien, Simulation von Farbenblindheit

### Importieren und exportieren
- Bilder als PNG, JPG, BMP, GIF, TGA, QOI, WebP, TIFF und SVG, mit Ausschnitt,
  Dithering, Entfernen einzelner Stiche („Confetti“) und Konturen als Rückstiche
- Muster aus Pattern Maker (`.xsd`), PCStitch (`.pat`) und Open Cross Stitch (`.oxs`)
- Anleitung als PDF (A4 bis A0, Letter) oder Webseite, Bild, `.oxs` oder alles
  zusammen als ZIP; dazu direktes Drucken

### Planen und sticken
- Statistik mit Garnverbrauch und Zeitschätzung, Garn-Vorrat mit Einkaufsliste,
  auch über mehrere Projekte
- Stickpfad: fünf Strategien für die Reihenfolge der Stiche, im Vergleich
- Erledigte Stiche abhaken, Stickzeit messen
- Bibliothek mit Kategorien, Suche und Schlagwörtern; Versionen mit Vergleich;
  automatisches Sichern mit Wiederherstellen

Die Oberfläche spricht **Deutsch und Englisch** und hat ein dunkles und ein
helles Thema. Tastenkürzel lassen sich ändern, Leisten verschieben, und eigene
[Plugins](#plugins) bekommen Befehle und Leisten.

## Loslegen

1. **Drachenhauch 2026.62 oder neuer** von der
   [Release-Seite](https://github.com/HasoSchno70/Drachenhauch/releases/latest)
   installieren. Das Paket bringt `dhrt` mit, das Glutfaden ausführt.
2. **GTK 3** bereitstellen:

   | System | Woher |
   | --- | --- |
   | Windows | aus MSYS2 im `PATH`, oder [Inkscape](https://inkscape.org) am üblichen Ort installieren |
   | Linux | fast immer schon da (`libgtk-3-0`) |
   | macOS | `brew install gtk+3` |

3. Glutfaden holen und starten:

   ```
   git clone https://github.com/HasoSchno70/Glutfaden.git
   cd Glutfaden
   dhrt run main.dh
   ```

Beim ersten Start öffnet sich ein Beispielmuster. Eine bestimmte Datei öffnet
`dhrt run main.dh -- muster.pxs`; Dateien lassen sich auch aufs Fenster ziehen.

Entwickelt und mit Fenstern geprüft wird Glutfaden unter Windows. Unter Linux
läuft die Prüfung des Kerns ohne Bildschirm in der CI.

## Bedienung

**F1** zeigt alle Tastenkürzel, **Strg+Komma** die Einstellungen. Die wichtigsten:

| Taste | Wirkung | Taste | Wirkung |
| --- | --- | --- | --- |
| P / E | Stift / Radierer | Strg+I | Bild importieren |
| F / I | Füllen / Pipette | Strg+E | exportieren |
| L / R / O | Linie / Rechteck / Ellipse | Strg+P | drucken |
| Umschalt+R / +O | dasselbe gefüllt | F5 | Vorschau auf Stoff |
| S / Umschalt+S | Auswahl / Lasso | Strg+D | Kreuzstich ↔ Diamond Painting |
| B | Rückstich | Strg+Umschalt+G | Statistik |
| K | Fortschritt abhaken | Strg+Umschalt+O | Stickpfad |
| Mausrad, + / − | Zoom | Strg+L | Bibliothek |
| 0 | einpassen | Strg+Z / Strg+Y | rückgängig / wiederholen |

## Plugins

Ein Plugin ist ein eigenes Drachenhauch-Programm im Ordner `plugins` der
Einstellungen (Logo-Menü → Plugins → Plugin-Ordner öffnen). Es liest das
Muster, setzt Stiche und bekommt eigene Befehle und Leisten; stürzt es ab,
läuft Glutfaden weiter. Die nötige Bibliothek `dh_plugin.dh` gehört zur IDE von
Drachenhauch. Glutfaden findet sie in einer Installation, neben einer selbst
gebauten `dhrt` im Drachenhauch-Repo oder in einem Ordner `Drachenhauch` neben
diesem Repo.

## Mitentwickeln

```
main.dh     Fenster, Menüs, Hauptschleife
kern/       Muster, Ebenen, Garne, Paletten, Sticharten, Dateiformate,
            Bildimport, Export -- ohne Oberfläche
ansicht/    Zeichenfläche, Seitenleiste, Dialoge, Druck, Plugins
gtk/        Deklarationen für GTK 3, GDK, Cairo, Pango und GLib
daten/      Paletten, Symbole, Beispielmuster, Übersetzung
docs/       die Bilder dieser Seite
tests/      Prüfsammlungen
```

`dhrt test tests/pruef` läuft alle Prüfsammlungen. Ein Teil öffnet echte
GTK-Fenster und braucht dafür einen Bildschirm.

Die Bilder dieser Seite macht Glutfaden selbst (nur die PDF-Seiten sind danach
nebeneinandergelegt):
`dhrt run main.dh -- --probe-bilder --foto ordner/name`. Was vorher zu setzen
ist, steht am Anfang von [`ansicht/bilder.dh`](ansicht/bilder.dh).

## Herkunft

Bis November 2026 lag Glutfaden in Drachenhauch unter `examples/glutfaden/`;
die Geschichte ist mitgekommen. Verweise wie `HasoSchno70/Drachenhauch#432` in
den Commits zeigen auf die Pull Requests von damals. Wie die einzelnen Stufen
entstanden, steht in
[`geschichte/glutfaden.md`](https://github.com/HasoSchno70/Drachenhauch/blob/main/geschichte/glutfaden.md).

## Lizenz

Wahlweise [MIT](LICENSE-MIT) oder [Apache 2.0](LICENSE-APACHE), wie Drachenhauch
selbst. Die Teile aus PySticky stehen unter dessen MIT-Lizenz
([`daten/LIZENZ-PySticky.txt`](daten/LIZENZ-PySticky.txt)); zur Herkunft der
Garnpaletten siehe [`daten/HERKUNFT-Paletten.txt`](daten/HERKUNFT-Paletten.txt).
