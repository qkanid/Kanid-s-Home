# My Internet Home

A personal, local-first homepage designed for GitHub Pages.

## Features
- Homepage clock, date, detected IANA time zone and GMT/UTC offset
- Optional browser geolocation (latitude/longitude; no automatic location lookup)
- Google search launcher and manually saved website history (latest 100 entries)
- Personal profile and contact/birthday book
- Calendar events, recurring events and browser notifications while the app is open
- Local memory assistant for saved contacts, birthdays, events and history
- Experiment Room: sandboxed JavaScript, HTML preview and Python via Pyodide CDN
- 2048 game (no account and no saved game data)
- Music Library for user-selected audio files, playlist ordering, playback controls and optional autoplay attempt
- Dark, light and system themes; custom wallpaper; JSON export/import
- Basic service worker for app shell caching and future Web Push support

## Publish on GitHub Pages
1. Create a new GitHub repository (for example `my-internet-home`).
2. Upload all files in this folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish and open the provided HTTPS URL.

## Important limitations
- Data is stored in the browser's localStorage. It does not automatically sync to other devices. Export a backup regularly.
- This site cannot read Chrome/Edge browser-wide history. It records searches and websites entered or saved through its own interface. External search result clicks are not automatically observable by this static site.
- Browser notifications are checked while the page is open. Reliable delivery after the browser is fully closed requires Web Push subscriptions plus a backend/push sender. GitHub Pages is static hosting and cannot run that backend by itself.
- Location is requested only after a user action. The site displays coordinates; converting coordinates into a human-readable address requires a reverse-geocoding service.
- The basic memory assistant searches saved local data; it is not an AI model.
- Python execution downloads Pyodide from jsDelivr on first use and therefore needs an internet connection.
- Experiment code should be treated as untrusted. JavaScript is run in a sandboxed iframe; do not paste code you do not understand.
- Wallpaper images are stored as data URLs in browser storage. Keep them under 3 MB.
- Music files are stored locally in IndexedDB and are not uploaded to GitHub. They are not included in the JSON backup; use each track's **Save file** action to keep a separate copy. Browser storage limits vary by device and browser.
- Autoplay on website open is attempted only when enabled, but most browsers block audible autoplay until you interact with the page. Start playback once manually if the browser blocks it.
- This is a personal prototype, not a hardened multi-user contact-management system. Protect your device and backup files.

## Privacy
All profile, contacts, events, history and experiments are stored locally in the browser. Do not commit private information or backup JSON files to GitHub.
