<p align="center">
  <img src="icon-192.png" width="96" height="96" alt="Marginalia icon">
</p>

<h1 align="center">Marginalia</h1>

<p align="center">
  <b>Write in the margins of your PDF books, not on top of them.</b><br>
  An iPad-first web app that puts ruled note margins beside every page. Write with Apple Pencil, type with a keyboard, and export a PDF that keeps your notes alongside the text.
</p>

<p align="center">
  <a href="https://salahasfan02.github.io/marginalia/"><b>Open the app</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/salahasfan02/marginalia/releases/latest">Download the latest release</a>
</p>

<p align="center">
  <a href="https://github.com/salahasfan02/marginalia/releases/latest"><img src="https://img.shields.io/github/v/release/salahasfan02/marginalia?color=2346c4&label=release" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/iPad-Apple%20Pencil-2346c4" alt="iPad and Apple Pencil">
  <img src="https://img.shields.io/badge/one%20file-no%20install-2346c4" alt="One file, no install">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-non--commercial-2346c4" alt="Non-commercial licence"></a>
</p>

![A page of Pride and Prejudice with a highlight, an underline and handwritten-style notes in the ruled margin](screenshots/reader.jpg)

## Why

Writing straight onto a PDF gets messy fast: notes squeeze between lines, cover the text, and pile up until the page is hard to read. Marginalia gives every page its own notebook margin, so the book stays clean and your thinking has room.

## Features

- **Note margins on every page.** Put them on the left, the right or both sides, in narrow, medium or wide. One tap shows or hides them.
- **Apple Pencil first.** In **Write** mode the Pencil writes and your finger scrolls, and your palm is ignored. In **Read** mode both just scroll, so you can't mark a page by accident.
- **Pen, highlighter, eraser and typed text.** Pressure-sensitive pen, translucent highlighter, an eraser that removes whole strokes, and typed notes that sit on the ruled lines (Handwriting, Serif or Sans fonts). Click a typed note any time to edit it.
- **Colours and sizes.** Twelve preset pen colours (white included), eleven highlighter colours, a custom colour picker, and three thicknesses for each tool.
- **Paper styles.** Lined, grid, dotted, blank, or **Blueprint**: deep blue grid paper made for white ink, diagrams and sketches.
- **Sharp at any zoom.** Ink is drawn as vectors, so lines stay crisp when you zoom in the app or pinch-zoom on the iPad, and in the exported PDF.
- **Export a PDF with your notes.** The original pages are kept as they are, with the margins and notes added beside them. Choose the margins and whether to include every page or only the pages you annotated.
- **Projects.** Every PDF becomes a project on the home screen with its cover, reading progress and note count. Rename or remove projects, and continue where you left off.
- **Saves by itself.** Every stroke and edit is saved as you go, with a status in the toolbar. Undo and redo cover strokes, erasing and typed notes.
- **Backups.** Save a project's notes as a small `.json` file and import them again later, or on another device.

<table>
  <tr>
    <td width="50%"><img src="screenshots/projects.jpg" alt="The projects home screen with a continue card and two books"></td>
    <td width="50%"><img src="screenshots/blueprint.jpg" alt="Blueprint paper margin with a white hand-drawn diagram and typed notes"></td>
  </tr>
  <tr>
    <td align="center"><sub>Your projects, with reading progress</sub></td>
    <td align="center"><sub>Blueprint paper with white ink</sub></td>
  </tr>
</table>

## Put it on your iPad

1. Open **[salahasfan02.github.io/marginalia](https://salahasfan02.github.io/marginalia/)** in Safari.
2. Tap **Share** › **Add to Home Screen**. Marginalia now opens full screen like an app.
3. Tap **New project from a PDF** and pick a book from Files.

Your books and notes are stored in that browser on that iPad. Nothing is uploaded anywhere.

## How to use it

| To… | Do this |
| --- | --- |
| Write or draw | Choose **Write**, pick the pen and write in the margin with Apple Pencil |
| Scroll while writing | Use your finger. Turn on *Draw with finger* in settings if you have no Pencil |
| Highlight text | Pick the highlighter and drag across the line |
| Type a note | Pick **T**, click a line and type. Escape or tap elsewhere to finish |
| Change colour, size or font | Tap the colour dot in the toolbar |
| Erase | Pick the eraser and touch a stroke or typed note |
| Show or hide the margins | Tap the margin button at the top right |
| Change margins, paper or zoom | Tap the settings (sliders) button |
| Export | Tap the download arrow and choose the options |
| Jump to a page | Tap the page number in the toolbar |

Keyboard shortcuts: **P** pen, **H** highlighter, **E** eraser, **T** text, **⌘Z** / **Ctrl+Z** undo, **⇧⌘Z** / **Ctrl+Y** redo.

### What the export looks like

The original page is kept untouched. Your margin, its lines and your notes are added beside it.

<p align="center"><img src="screenshots/export.png" width="640" alt="An exported PDF page with the ruled margin and notes beside the book text"></p>

## Run it yourself

Marginalia is a single HTML file with no build step.

```bash
git clone https://github.com/salahasfan02/marginalia.git
cd marginalia
python3 -m http.server 8000
# then open http://localhost:8000
```

Or download the **Source code (zip)** from the [latest release](https://github.com/salahasfan02/marginalia/releases/latest) and host the folder anywhere that serves static files. The whole app is `index.html`. The page needs an internet connection the first time to load its two libraries and fonts.

## How it works

- **[pdf.js](https://github.com/mozilla/pdf.js) 3.11.174** renders the book pages, only for the pages near the screen, so long books stay fast.
- **[pdf-lib](https://github.com/Hopding/pdf-lib) 1.17.1** builds the exported PDF. Original pages are copied as they are, the page box is widened for the margins, and pen and highlighter strokes are added as vector paths.
- **Ink** is stored as points with Pencil pressure in page-width units, and drawn as SVG.
- **Storage** uses IndexedDB in your browser for the PDFs and notes, and `localStorage` for your tool settings.

## Privacy

Everything stays on your device. Your PDFs and notes are never sent to a server. The page loads pdf.js and pdf-lib from cdnjs and its fonts from Google Fonts, and that's all.

## Known limitations

- Notes live in the browser you used. Clearing Safari's website data deletes them, so use **Settings › Back up notes** for anything you care about.
- Pages that are rotated inside the PDF are exported without the note margins.
- Typed notes are placed in the exported PDF as a high-resolution image. Pen and highlighter strokes stay as vectors.
- Password-protected PDFs need the password removed first.

## Licence

[PolyForm Noncommercial 1.0.0](LICENSE). Free for personal, study, research and other non-commercial use. You may not sell it, or use it to make money, without my written permission. Releases before this change (v1.0.0) were published under MIT.
