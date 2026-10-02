# FastMath

A browser-based number generator and 30-second timer for mental arithmetic practice.

## Use

Open `index.html` in a modern browser, or visit the GitHub Pages site once published.

- Choose **4 vs 2** (four digits and a two-digit target) or **5 vs 3**.
- Edit the problem number before starting, then press **Start**.
- Use **Pause / Resume** to control the countdown, or **Reset** to prepare the next round.
- History is saved in this browser. Delete individual entries, undo the last deletion, or clear all entries with confirmation.
- Toggle **↓ / ↑** in History for newest-first / oldest-first order.
- **Export** downloads aligned text as `fastmath-history-YYYYMMDD-HHMM.txt` using local time.

Generated digits contain at most one zero and no digit repeated more than twice. Targets are 10–99 or 100–999. Targets are independently generated; solvability is not checked.

## Hosting and development

The app is a single HTML file with inline JavaScript and CSS. No build step is required. Tailwind CSS and the Kanit font load from external services, so an internet connection is needed for their styling.

Publish with GitHub Pages from the root of the `main` branch. A private source repository requires a GitHub plan that supports Pages for private repositories. The published site is public and accessible without a GitHub login.

History is stored locally, not on GitHub, and is separate for each browser and site origin. Opening the hosted site will not automatically import history from a local HTML file.
