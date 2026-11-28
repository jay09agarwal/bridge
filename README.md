# Bridge Score Tracker

A phone-first duplicate bridge score tracker for a single 2v2 table (North-South vs East-West). It installs to your Home Screen, works offline and saves every tap on the phone.

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | The whole app: screens, scoring engine and storage |
| `manifest.json` | Makes it installable (name, colours, icons) |
| `sw.js` | Service worker that makes it work offline |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | App icons (Android / browsers) |
| `apple-touch-icon.png` | Home Screen icon for iPhone |
| `README.md` | This guide (optional to upload) |

Upload all of them to the root of the repository.

---

## Part 1 — Put it on GitHub Pages (one time, about 10 minutes)

It's easiest from a computer, but a phone browser works too.

1. **Create a free GitHub account** at <https://github.com/signup> and verify your email.
2. **Create a repository:** click **+** (top right) → **New repository**.
   - **Repository name:** `bridge` (any name works; it becomes part of your web address).
   - Choose **Public**. GitHub Pages on a free account only works with public repositories. Your scores are not uploaded anywhere; only the app files are public.
   - Leave "Add a README" **unticked**, then click **Create repository**.
3. **Upload the files:** on the new, empty repository page, click the link **"uploading an existing file"**.
   - Unzip `bridge-score-tracker.zip` first.
   - Drag in the **files themselves**, not the folder around them, so that `index.html` sits at the top level of the repository.
   - Scroll down and click **Commit changes**.
4. **Turn on Pages:** go to **Settings** (tab along the top) → **Pages** (left sidebar).
   - Under **Build and deployment → Source**, choose **Deploy from a branch**.
   - Under **Branch**, choose **main** and folder **/ (root)**, then click **Save**.
5. **Wait 1–2 minutes and refresh the Settings → Pages page.** It will show:
   **"Your site is live at `https://YOUR-USERNAME.github.io/bridge/`"**
   You can follow progress in the **Actions** tab (a green tick means it's deployed).
6. Open that address on your phone **while online**, once. This downloads the app for offline use.

## Part 2 — Install it on your phone

> ⚠️ **iPhone:** a Home Screen app keeps its **own** saved games, separate from the Safari tab. Install first, then always open the app from its icon.

### iPhone / iPad (Safari)

1. Open `https://YOUR-USERNAME.github.io/bridge/` in **Safari**.
2. Tap the **Share** button (square with an up arrow).
3. Scroll down and tap **Add to Home Screen**. The name "Bridge Score" is filled in. Tap **Add**.
4. Open it from the new green ♠ icon. It runs full-screen, like an app.

### Android (Chrome)

1. Open the address in **Chrome**.
2. Tap **⋮** (top right) → **Add to Home screen** / **Install app** → **Install**. Chrome may also show an "Install" banner by itself.
3. Open it from the ♠ icon in your app drawer or Home Screen.

### Check it works offline

Turn on **Airplane mode** and open the app from its icon. It should load with your games intact.

---

## How your games are saved

- Every tap is saved automatically on the phone (IndexedDB browser storage). There's no account, no server and no internet needed while playing.
- Games stay on **that phone, in that installed app**. If you delete the Home Screen app or clear the browser's site data, they're deleted too.
- **Back up:** Home → **Export backup** saves a `.json` file (use **Share / Save to Files…** to keep it in Files, Drive, WhatsApp to yourself, etc.).
  **Import backup** restores it, on the same phone or a new one. Importing merges with what's there and keeps the newer copy of each game.

## Updating the app later

1. In the repository, click the file (e.g. `index.html`) → ✏️ **Edit** (or upload a replacement file) → **Commit changes**.
2. Also edit `sw.js` and change `const VERSION = 'bst-v1';` to `'bst-v2'` (then `v3`, …). This tells phones to download the new files.
3. On the phone, open the app while online. When it shows **"App updated · Reload"**, tap **Reload**, or close and reopen the app.

Your saved games are unaffected by updates.

## Using it at the table

- **Start a New Game Tracker** → enter pair / player names (all optional) → **Start**.
- For each board, tap **Declarer → Level → Strain → Doubled → Tricks**. The bar at the bottom shows the contract, Made / +1 / −2 and the score live. Tap **Save Board N →**.
- **Dealer** and **vulnerability** are automatic (4-board dealer rotation, 16-board vulnerability cycle). To override vulnerability, tap the **VUL** badge in the header. An overridden board shows `*`.
- **Pass** in the level row records a passed-out board (scores 0; dealer and vulnerability still move on).
- **History** tab: tap any board to edit it. **Undo** reverses the last save or edit.
- **⋯ menu:** share to WhatsApp, copy the summary, edit names, finish or reopen the game, delete it.
- The screen is kept awake during play (Home → Settings switch). Some older iPhone iOS versions don't support this from Home Screen apps. If your screen still dims, raise **Settings → Display & Brightness → Auto-Lock**.

## Scoring

Standard duplicate scoring (no honours), matching the duplicate scoring chart: trick values, part-score 50, game 300/500, small slam 500/750, grand slam 1000/1500, insult 50/100, doubled/redoubled overtricks, and undertricks 50/100 undoubled; doubled 100-300-500-800… non-vulnerable and 200-500-800-1100… vulnerable; ×2 when redoubled.
