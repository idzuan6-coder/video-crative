# Zuanimagery portfolio

Static portfolio site for convocation, pre-convo and wedding photography. No build step: open `index.html` or host the folder on any static host (GitHub Pages, Netlify, Vercel).

- `data.js`: site settings (name, WhatsApp number, Instagram handle), sessions and the photo list with captions.
- `img/t/`: 720px thumbnails used in the page. `img/l/`: 1800px versions for the full-screen viewer.

To add a photo, put a thumbnail in `img/t/` and a large version in `img/l/` with the same file name, then add a line to `window.PHOTOS` in `data.js`.
