# BookForge 0.2.0 — Offline-first GitHub Pages edition

BookForge is a static browser application for importing, editing and exporting FB2 books. It does not require GitHub Actions, a build step, Node.js, Python, Rust, a backend, or runtime React/Tiptap/CDN dependencies.

## Deploy to GitHub Pages

1. Extract this ZIP on your computer.
2. In your repository choose **Add file → Upload files**.
3. Upload the contents of this folder to the repository root (not the ZIP itself). Keep the `assets` folder intact.
4. Commit to `main`.
5. Open **Settings → Pages** and select **Deploy from a branch → main → /(root)**.
6. Open `https://USERNAME.github.io/REPOSITORY/` and refresh with Ctrl+F5.

Required root layout:

```text
index.html
.nojekyll
assets/
  main.js
  api.js
  fb2.js
  storage.js
  styles.css
README.md
LICENSE
THIRD_PARTY_NOTICES.md
```

## Features

- Import FB2 files from disk.
- Edit chapter titles and body text with browser-native rich-text editing.
- Create and delete chapters; edit main text and notes body.
- Edit title, authors, genres, language, series, publisher, year, ISBN and annotation.
- Inspect embedded images, set the cover, add new images and insert them into the current chapter.
- Search and replace text across chapters and notes.
- Save books to browser IndexedDB and export a new FB2 file.
- TTS is optional and lazy-loaded only after the user requests voice loading/generation.

## Storage and privacy

Books are stored in the browser's IndexedDB on the current device and browser profile. Clearing site data or using a different browser/profile will make that local library unavailable. Export important work to FB2 regularly. FB2 content is not uploaded to GitHub by the app.

## TTS limitation

The FB2 editor has no third-party runtime JavaScript dependencies. The optional Microsoft Edge TTS adapter is loaded from jsDelivr only when the TTS controls are used. The current direct adapter is designed for Microsoft Edge. The original Python package `rany2/edge-tts` cannot execute on GitHub Pages because Pages serves static files only; updating the Python package does not update the browser adapter. A server relay is required for Chrome/Firefox and for using the original Python package directly.
