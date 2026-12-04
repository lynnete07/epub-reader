# LightReader — Lightweight EPUB Reader

[简体中文](README.md) | **English**

LightReader is a lightweight, browser-based EPUB reader with a clean reading experience and support for extensions through browser add-ons. No account or upload is required: your files stay on your device and open directly in the browser.

**Try it online: <https://epub-reader-rust.vercel.app/>**

## Features

- 📖 Open EPUB files by drag and drop, with EPUB 2 and EPUB 3 navigation support
- 🔖 Save reading progress automatically and continue after a refresh
- 🔤 Change typeface and font size, including locally installed fonts with language-aware fallbacks
- 🌓 Light and dark themes
- ⚡ Use offline as a PWA and add it to your home screen
- 🔍 Render chapter images, styles, and embedded fonts
- 🧩 Extend the reader with browser add-ons

## Privacy

LightReader runs entirely in your browser:

- Your EPUB files are **never** uploaded to a server. Books and reading progress remain in local browser storage.
- Anonymous usage analytics use no cookies or fingerprinting and never collect book titles, text, reading position, or other content data.

## EPUB Content Safety

Chapter content is displayed in a sandboxed iframe where scripts cannot run. Before rendering a chapter, LightReader removes scripts, event attributes, embedded content, unsafe URLs, and external CSS resources. A Content Security Policy blocks network access. Book content cannot read the application's localStorage or IndexedDB, or overwrite the application interface.

This boundary protects against untrusted content, but it cannot guarantee that every file will be compatible or free of performance problems. Use caution with EPUB files from unknown sources or files of unusual size. See [`docs/TESTING.md`](docs/TESTING.md) for the security regression requirements.

## Technology

LightReader uses plain JavaScript and JSZip, with no framework or build dependency. It is deployed as a static site, and reading data stays in the browser.

## License

MIT
