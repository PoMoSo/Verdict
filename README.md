# Verdict

A decision app for making hard calls.

- **Pros & cons:** score every factor by **impact × chance** and get a letter grade, a GO / NO-GO verdict, a best/worst-case range and a "what would flip it" check.
- **Compare options:** a weighted decision matrix that ranks several choices (which job, which home).
- **Gut check:** questions under every decision that you can edit in Settings and turn into factors.
- **Journal insights:** log outcomes and see which grades, and whether your head or gut, you can trust.

It is a single web page with no server and no build step. Everything you enter is saved in your own browser.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | Lets phones and computers install it like an app |
| `assets/` | Logo, header emblem and app icons (including an Android-safe icon) |

## Put it on GitHub

1. Sign in at github.com and click **+ → New repository**. Name it `verdict`, set it to **Public**, and click **Create repository**.
2. On the new repository page, click **uploading an existing file**.
3. Unzip `verdict.zip` on your computer first. Drag **the contents** of the `verdict` folder (`index.html`, `manifest.webmanifest`, `README.md` and the `assets` folder) into the upload box. GitHub does not unpack zip files, so do not upload the zip itself.
4. Click **Commit changes**.

## Turn on the live website (GitHub Pages)

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the **main** branch and the **/ (root)** folder, and click **Save**.
3. After a minute or two the page shows your address, usually `https://YOUR-USERNAME.github.io/verdict/`.

## Install it on your devices

- **iPhone / iPad:** open the address in Safari → **Share** → **Add to Home Screen**.
- **Android:** open it in Chrome → **⋮** menu → **Add to Home screen** or **Install app**.
- **Windows / Mac:** open it in Chrome or Edge → click the **install** icon at the right end of the address bar.

## Run it from a download instead

On the repository page click **Code → Download ZIP**, unzip it, and double-click `index.html`. It opens in your browser and works offline.

## Moving your decisions between devices

Each browser keeps its own copy. To move decisions: open **Settings (gear icon) → Sync devices**, press **Copy code**, send the code to yourself, then on the other device open **Settings → Load a code** and paste it. You can also use **Back up to file** and **Restore from file**.

## How the scoring works

- **Points** for a factor = impact (1–10) × chance it happens (Certain 100%, Likely 75%, 50/50, Unlikely 25%, Long shot 10%).
- **Score** = the pros' share of all points, out of 100. 50 is dead even.
- **Grade:** A+ 80+, A 70–79, B 62–69, C 55–61 (GO), D 46–54 (too close), F 45 or less (NO-GO). The too-close zone can be changed in Settings.
