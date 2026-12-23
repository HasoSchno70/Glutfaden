# Glutfaden

*[Deutsch](README.md) | English*

**Design patterns for cross stitch and diamond painting**: draw them by hand or
convert a picture, preview how the result looks when stitched, and export a
chart with a thread list.

[![Tests](https://github.com/HasoSchno70/Glutfaden/actions/workflows/pruefen.yml/badge.svg)](https://github.com/HasoSchno70/Glutfaden/actions/workflows/pruefen.yml)
![Drachenhauch 2026.62+](https://img.shields.io/badge/Drachenhauch-2026.62%2B-e8682a)
![GTK 3](https://img.shields.io/badge/GTK-3-4a86cf)
![License MIT or Apache 2.0](https://img.shields.io/badge/license-MIT%20or%20Apache%202.0-blue)

![Glutfaden showing the pattern "Balloon ride"](docs/bilder/en/editor.png)

Glutfaden (German for "ember thread") is a port of
[PySticky](https://github.com/HasoSchno70/Pysticky) (Python + PySide6) to
[Drachenhauch](https://github.com/HasoSchno70/Drachenhauch), a modern BASIC.
Both read the same `.pxs` files.

## Screenshots

| Importing a picture | What it looks like stitched |
| :---: | :---: |
| ![Import image dialog](docs/bilder/en/import.png) | ![Pattern preview on Aida fabric](docs/bilder/en/vorschau.png) |
| **Symbols, backstitches and progress** | **Light theme** |
| ![Close-up with symbols and finished stitches](docs/bilder/en/nah.png) | ![Glutfaden in the light theme](docs/bilder/en/hell.png) |
| **Statistics and thread usage** | **Thread stock and shopping list** |
| ![Pattern statistics](docs/bilder/en/statistik.png) | ![Thread stock list](docs/bilder/en/vorrat.png) |
| **Diamond painting** | **Chart as PDF** |
| ![Drill preview](docs/bilder/en/diamond.png) | ![Cover, thread list and a chart page](docs/bilder/en/pdf.png) |

The motif was drawn for this page and is part of the repository
([ballonfahrt.svg](docs/bilder/ballonfahrt.svg)). To recreate the pattern,
import it at 120 × 90 stitches with at most 32 colors, no dithering and
Confetti set to 3.

## Features

### Drawing
- 15 tools: pencil, eraser, fill, eyedropper, line, rectangle, ellipse, polygon,
  text, gradient, backstitch, selection, lasso, progress and hand
- Full, half, quarter and three-quarter stitches, backstitches, French knots,
  beads and drills
- Layers with opacity, lock and notes; up to eightfold mirroring while drawing;
  magnetic grid; undo also covers changes to layers
- Brush width follows pen pressure; two-finger zoom (optional)

### Threads and colors
- 19 palettes: DMC (including Light Effects and Diamant), Anchor, Madeira,
  Cosmo, Olympus, Weeks Dye Works, Valdani, Venus, Finca, Sullivans, Riolis
  Gamma, Classic Colorworks, Gentle Art, Mill Hill Beads and three for diamond
  painting
- Blends of two threads in one needle
- Convert a whole pattern to another palette; replace, swap and merge colors;
  color harmonies; color blindness simulation

### Import and export
- Pictures as PNG, JPG, BMP, GIF, TGA, QOI, WebP, TIFF and SVG, with cropping,
  dithering, removal of isolated stitches ("confetti") and outlines as
  backstitches
- Patterns from Pattern Maker (`.xsd`), PCStitch (`.pat`) and Open Cross Stitch
  (`.oxs`)
- Charts as PDF (A4 to A0, Letter) or web page, picture, `.oxs`, or everything
  in one ZIP; direct printing

### Planning and stitching
- Statistics with thread usage and time estimate; thread stock with a shopping
  list, also across several projects
- Stitching path: five strategies for the order of the stitches, compared side
  by side
- Tick off finished stitches, measure stitching time
- Library with categories, search and tags; versions with comparison; autosave
  with recovery

The interface speaks **English and German** and has a dark and a light theme.
Keyboard shortcuts can be changed, panels can be moved, and your own
[plugins](#plugins) can add commands and panels.

## Getting started

1. Install **Drachenhauch 2026.62 or newer** from the
   [release page](https://github.com/HasoSchno70/Drachenhauch/releases/latest).
   The package contains `dhrt`, which runs Glutfaden.
2. Provide **GTK 3**:

   | System | Where to get it |
   | --- | --- |
   | Windows | from MSYS2 in the `PATH`, or install [Inkscape](https://inkscape.org) in its usual place |
   | Linux | almost always there already (`libgtk-3-0`) |
   | macOS | `brew install gtk+3` |

3. Get Glutfaden and start it:

   ```
   git clone https://github.com/HasoSchno70/Glutfaden.git
   cd Glutfaden
   dhrt run main.dh
   ```

The first start opens a sample pattern. To open a particular file, use
`dhrt run main.dh -- pattern.pxs`, or drop it onto the window. The language
follows your system; Settings → General → Language changes it.

Glutfaden is developed and tested with its windows on Windows. On Linux, the CI
tests the core without a display.

## Using it

**F1** lists all keyboard shortcuts, **Ctrl+Comma** opens the settings. The most
important ones:

| Key | Action | Key | Action |
| --- | --- | --- | --- |
| P / E | pencil / eraser | Ctrl+I | import picture |
| F / I | fill / eyedropper | Ctrl+E | export |
| L / R / O | line / rectangle / ellipse | Ctrl+P | print |
| Shift+R / +O | the same, filled | F5 | preview on fabric |
| S / Shift+S | selection / lasso | Ctrl+D | cross stitch ↔ diamond painting |
| B | backstitch | Ctrl+Shift+G | statistics |
| K | tick off progress | Ctrl+Shift+O | stitching path |
| mouse wheel, + / − | zoom | Ctrl+L | library |
| 0 | fit to window | Ctrl+Z / Ctrl+Y | undo / redo |

## Plugins

A plugin is a Drachenhauch program of its own in the `plugins` folder of the
settings; the logo menu opens that folder. It can read the pattern, set
stitches and add its own commands and panels; if it crashes, Glutfaden keeps
running. The library it needs, `dh_plugin.dh`, belongs to the Drachenhauch IDE.
Glutfaden finds it in an installation, next to a `dhrt` you built yourself in
the Drachenhauch repository, or in a folder `Drachenhauch` next to this
repository.

## Development

```
main.dh     windows, menus, main loop
kern/       core without user interface: patterns, layers, threads, palettes,
            stitch types, file formats, picture import, export
ansicht/    canvas, side panel, dialogs, printing, plugins
gtk/        declarations for GTK 3, GDK, Cairo, Pango and GLib
daten/      palettes, symbols, sample pattern, translation
docs/       the pictures on this page
tests/      test collections
```

`dhrt test tests/pruef` runs all tests. Some of them open real GTK windows and
need a display. Comments and names in the source are German.

Glutfaden takes the pictures on this page itself (only the PDF pages were placed
side by side afterwards):
`dhrt run main.dh -- --probe-bilder --foto folder/name`. The head of
[`ansicht/bilder.dh`](ansicht/bilder.dh) says what to set beforehand.

## Origin

Until November 2026, Glutfaden lived in Drachenhauch under
`examples/glutfaden/`, and its history came along. References such as
`HasoSchno70/Drachenhauch#432` in the commits point to the pull requests of
that time. How the individual stages came about is told (in German) in
[`geschichte/glutfaden.md`](https://github.com/HasoSchno70/Drachenhauch/blob/main/geschichte/glutfaden.md).

## License

Either [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), like Drachenhauch
itself. The parts taken from PySticky are under its MIT license
([`daten/LIZENZ-PySticky.txt`](daten/LIZENZ-PySticky.txt)); for the origin of
the thread palettes see
[`daten/HERKUNFT-Paletten.txt`](daten/HERKUNFT-Paletten.txt).
