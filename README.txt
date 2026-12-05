SANDDY Inventory & Production — Version 1 (offline-capable PWA)

Includes quantity-only raw material stock, low-stock alerts, product BOM, production orders, material requirement/shortage check, material issue to WIP, production completion, finished stock dispatch, and JSON backup/restore.

INSTALLATION REQUIREMENT
This must be hosted on an HTTPS website for Chrome installation and offline service-worker caching. The ZIP itself is not an APK and opening index.html as a local file does not install a full offline PWA.

1. Upload all files to an HTTPS static website (e.g. GitHub Pages).
2. Open the HTTPS address in Android Chrome while online.
3. Chrome menu > Install app / Add to Home screen.
4. Launch once while online; the app files will then be cached for offline use.

DATA & LIMITATIONS
Records are stored locally in this phone's browser. Export backups regularly. Clearing Chrome site data can erase records. No cloud sync. Version 1 completes the full order quantity; it does not yet handle partial completion or rejected quantities separately.
