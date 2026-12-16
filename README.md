# PDFdraw

A browser app for presenting lesson PDFs on a SmartBoard: open a PDF from the (streamed) Google Drive notes folder, write on it while teaching, and save the ink back into the same PDF.

## How it works
- Runs in Chrome or Edge, with nothing to install. It can also be installed as an app from the browser menu, which adds a desktop icon and an "Open with" option for PDFs.
- The PDF is read once into memory. Ink is drawn locally, so there's no lag. The file is written only on **Save**, on autosave (every minute by default; Off / 1 / 3 / 5 min under More), or when switching lessons.
- Ink is saved inside the original PDF as standard ink annotations. It shows up in Drive's preview and other PDF viewers, and it stays erasable when the PDF is reopened in this app.
- If the PDF was replaced outside the app (for example, saved again from Google Docs), Save asks first. You can load the new PDF and keep your ink on top of it.
- Crash recovery: unsaved ink is copied to the browser's storage after every stroke. If the browser closes or the computer crashes before saving, reopening the lesson offers to restore it.
- A backup of the saved ink is also kept in the browser, so it can be put back if a lesson PDF is re-made.

## Tools
A slim toolbar runs down the right side, between the page and the scrollbar (full screen at the top, Save and More at the bottom). Drawing tools: pen, highlighter, line, arrow (tap the tool button again for the others). Color button: 15 colors (rainbow order, then brown, black, dark grey, light grey, white), plus thickness. Shapes button: circle, ellipse, square, rectangle, triangle, right triangle and x–y axes (drag to draw; they use the pen color and thickness). Eraser removes only the ink it touches (tap the eraser again for 5 sizes; a circle shows its size). Also scroll/laser pointer, undo/redo, add a blank or graph-paper page, page up/down (jump to the top of a page; the scrollbar scrolls freely), full screen, save. The app goes full screen when a lesson opens (can be turned off). Under **Settings** (gear): open a lesson, zoom, autosave, finger draws vs. finger scrolls, clear ink, delete an added page, save a flattened copy.

Several lessons can be open at once in tabs: "Open multiple files" on the start screen, or "Select several" in the Lessons panel, ticks two or three lessons and opens them together. Tapping one lesson opens it in a new tab; the tab strip appears when two or more are open (orange dot = unsaved, × closes, + opens another). Each lesson keeps its own ink, undo, page and zoom; autosave and crash recovery cover every open lesson.

Ink smoothing (Settings → Off / Light / More, Light by default) takes the jitter out of pen and highlighter strokes while keeping deliberate corners sharp.

Settings → Toolbar: Across the top (default, centered) or Right side; the choice is remembered. With the toolbar across the top, a box at its right end shows the current lesson; tap it for a list of open lessons (switch, close, or open another). With the toolbar on the right, open lessons show as tabs. The eraser starts at the Small size.

Shortcuts: P pen · H highlighter · E eraser · L line · A arrow · K laser · V scroll · Ctrl+Z / Ctrl+Y · Ctrl+S · Page Up/Down.

## Files
- `index.html` – the app
- `lib/` – PDF.js 3.11.174 and pdf-lib 1.17.1, bundled so the app works without CDN access
- `manifest.webmanifest`, `sw.js`, `icons/` – install and offline support
