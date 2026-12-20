# JobTrail — Job Application Tracker

A simple, private tracker for people looking for work. Log every application, move it through the stages, schedule follow-ups and watch your weekly progress.

**No account, no server.** Everything is saved in your own browser and works offline.

## Features
- **Dashboard**: applications sent, in progress, interviews, response rate, weekly goal, 8-week activity chart, pipeline, upcoming follow-ups
- **Applications list**: search, filter by status, and sort by date, priority, company or next follow-up
- **Board**: drag cards between stages (Wishlist → Applied → Screening → Interview → Offer, plus Rejected / No response / Withdrawn)
- **Details panel**: change status, log calls and interview notes, see the full activity history, mark a next step done
- **Backup & restore**: download a `.json` backup and restore it on any device (merge or replace)
- **CSV export** for Excel or Google Sheets
- Light and dark mode, mobile layout, keyboard shortcuts (`N` new, `/` search, `Esc` close)

## Use it
| Option | How |
|---|---|
| **Online (recommended)** | Open the GitHub Pages link. |
| **Install on Android** | Open the link in Chrome → menu ⋮ → **Install app** / **Add to Home screen**. It opens full-screen like a normal app and works offline. |
| **Install on desktop** | In Chrome or Edge, click the install icon in the address bar. |
| **Offline file** | Download `index.html` and open it in any browser. (Data saved this way stays separate from the online version, so use Backup → Restore to move it.) |

## Host it on GitHub Pages
1. Create a new public repository, e.g. `jobtrail`.
2. Upload these files, keeping the same structure:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `README.md` (all in the root, no folders)
3. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute your app is live at `https://<your-username>.github.io/jobtrail/`.

**When you update `index.html`**, change `VERSION` in `sw.js` (e.g. `jobtrail-v2`) so installed copies pick up the new version.

## Want a real APK?
The installed web app already behaves like an app. If you also want an `.apk` file to publish in Releases or on the Play Store, paste your GitHub Pages URL into **pwabuilder.com** → *Package for stores* → **Android**. It generates a signed APK/AAB that wraps this app.

## Your data
- It's stored in your browser's local storage on that device only. Nothing is uploaded.
- Clearing your browser data or uninstalling the browser will erase it, so **back up regularly**. The dashboard reminds you when your last backup is over a week old.
