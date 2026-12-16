# pdf-reader

A single-file PDF reader and note-taking tool for reading research papers. Open `index.html` in a browser (or host it with GitHub Pages) and start reading.

## What it does

- Read PDFs beside a notes panel, with a table of contents, zoom and a page counter.
- Highlight text in five colors you can rename, including highlights that run across pages and columns.
- Turn a highlight into a **quote**, a **comment**, both, or leave it as a plain **highlight**. Drag the ends of a highlight to adjust it.
- Keep general notes per article, with rich text (headings, lists, bold, italic).
- Organize articles into projects, with optional subtabs inside each project.
- Light and dark themes. Export your notes as Markdown.

## Your data stays in your browser

Your PDFs, highlights and notes are stored in your browser (IndexedDB) on your own device. Nothing is uploaded, there is no account, and there is no AI feature or API key in this version. Clearing your browser's site data for the page deletes everything, so use the download button to keep a copy of your notes.

## Run it

- Locally: open `index.html`, or serve the folder with any static server (`python3 -m http.server`).
- On GitHub Pages: in the repository settings, set Pages to deploy from the `main` branch.

PDF rendering uses [pdf.js](https://mozilla.github.io/pdf.js/), loaded from a CDN, so you need an internet connection the first time.
