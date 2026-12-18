# Daywell

Personal habit and life organiser for one iPhone. Plain HTML, CSS and JavaScript. No accounts, no server, no paid services.

## Files
- `index.html` : the page that loads everything
- `styles.css` : all styling (the vivid sky-blue design)
- `app.js` : all logic (home, habits, wizard, basic sections, schedule engine, storage)
- `manifest.webmanifest` : lets the app be added to the Home Screen
- `sw.js` : service worker that caches the files for offline use
- `icons/` : app icons

## Publish with GitHub Pages (free)
1. Create a GitHub account and a new **public** repository named `daywell`.
2. Choose "Add file", then "Upload files", and drag in everything inside this folder (keep the `icons` folder). Commit.
3. Open Settings, then Pages. Under "Build and deployment" choose "Deploy from a branch", branch `main`, folder `/ (root)`, and Save.
4. After a minute your address is `https://YOUR-NAME.github.io/daywell/`.
5. Open it in **Safari** on the iPhone, tap Share, then Add to Home Screen.
6. After every upload of new files, change `CACHE='daywell-v1'` in `sw.js` to a new name (v2, v3...), or phones keep the old version.

## Where your data lives
In the browser storage of the device, under the key `daywell_v1`. The Safari tab and the Home Screen icon keep separate data. Install first, then enter data in the icon.

## Status (honest)
- Built: Home, Habits (all five schedule types, wizard, week row, skip, pause, archive, delete), basic To-do, Events, Medicine, Groceries and Notes lists.
- Not built yet: backup and restore (JSON export and import), Settings screen, the full versions of the non-habit sections, reports.
- Not tested: on a real iPhone, offline mode, and the service worker.
- **Do not store anything you cannot lose until backup and restore exist.** Clearing Safari website data deletes everything.
- Reminders are only saved as a preference. A web app cannot ring on an iPhone, so use the Reminders app for alerts.
- Never upload personal data or backup files to the public repository.
