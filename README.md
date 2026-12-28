# Flower Game · Field Edition

## Publish on GitHub Pages

1. Create or open a GitHub repository.
2. Upload **`index.html`** and **`sw.js`** to the repository's publishing folder
   (usually the repository root, or `/docs` if Pages is configured to use `/docs`).
3. In **Settings → Pages**, select **Deploy from a branch**, choose the branch
   and folder containing both files, then save.
4. Open the published HTTPS Pages URL while online. The service worker installs
   and caches the game. Visit/reload the page once more if needed; after that,
   the game shell can load without an internet connection.

## Offline notes

- The game itself is self-contained; it does not load external JavaScript or CSS.
- Offline caching begins only after the first successful online visit because
  browsers cannot install a service worker from a `file://` URL.
- Game progress is stored in that browser's local storage. It does not sync
  between browsers or devices. Use the in-game encrypted backup feature before
  clearing browser data or moving devices.
- The source links in the in-game guide still require internet access.
