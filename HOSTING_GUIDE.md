# Hosting MeVron Process on GitHub Pages (free, ~5 minutes)

You need a **live https:// URL** for two reasons: (1) so your phone can properly
"Install" the app as a PWA with offline support, and (2) so PWABuilder can crawl
it and generate a signed `.apk`.

---

## Step 1 — Create a GitHub account (skip if you have one)
Go to https://github.com/join and sign up (free).

## Step 2 — Create a new repository
1. Click the **+** icon (top right) → **New repository**
2. Repository name: `mevron-process-app` (or anything you like)
3. Set it to **Public**
4. Leave "Add a README" checked
5. Click **Create repository**

## Step 3 — Upload the app files
1. Unzip `MeVron_Process_App.zip` on your computer — you should see:
   ```
   index.html
   manifest.json
   sw.js
   icons/
     icon-192.png
     icon-512.png
     maskable-512.png
     apple-touch-icon.png
   ```
2. In your new GitHub repo, click **Add file → Upload files**
3. Drag in `index.html`, `manifest.json`, `sw.js`, and the whole `icons` folder
   (GitHub preserves the folder structure automatically)
4. Scroll down, click **Commit changes**

## Step 4 — Turn on GitHub Pages
1. In the repo, go to **Settings → Pages** (left sidebar)
2. Under **Build and deployment → Source**, select **Deploy from a branch**
3. Branch: `main`, Folder: `/ (root)` → click **Save**
4. Wait ~1 minute, then refresh the page — GitHub will show your live URL:
   ```
   https://<your-username>.github.io/mevron-process-app/
   ```

## Step 5 — Test it on your phone
1. Open that URL in Chrome on your Android phone
2. Tap the **⋮** menu → **Add to Home screen** / **Install app**
3. Your MeVron Process icon appears on the home screen and opens full-screen,
   working offline after the first load

---

# Converting to a real .apk with PWABuilder

1. Go to **https://www.pwabuilder.com**
2. Paste in your GitHub Pages URL from Step 4 and click **Start**
3. PWABuilder scans the site, confirms it finds `manifest.json` and the service
   worker, and shows a score/checklist — all green is ideal but not mandatory
4. Click **Package for stores → Android**
5. Keep the defaults (package ID, app name "MeVron Process", the icons will be
   pulled from your manifest automatically) → click **Generate**
6. Download the resulting `.zip` — inside is a signed, installable
   **`app-release-signed.apk`**
7. Transfer that `.apk` to your Android phone (email, Drive, USB) and tap it to
   install (you may need to allow "Install unknown apps" for that source once,
   in Android Settings)

That `.apk` is now a genuine standalone Android package — no browser needed —
built entirely from the files I generated for you.

---

### Notes
- Any change you make later: edit the file on GitHub (or re-upload), Pages
  updates automatically within a minute, and PWABuilder can re-generate the
  `.apk` any time from the same URL.
- If you'd rather not use GitHub, any static host works the same way —
  Netlify Drop (https://app.netlify.com/drop) is drag-and-drop with no
  account needed and also gives you an instant https:// URL.
