# Aurora Studio — as a real app on your Home Screen

This turns Aurora into an app with **its own icon**, **its own window**, and **no browser bars at all**. It works completely offline once installed.

You need internet **once**, to put the files online. After that you can delete the website, go into airplane mode, and the app keeps working.

---

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `sw.js` | Makes it work offline |
| `manifest.webmanifest` | Tells the phone it's an app |
| `icon-*.png` | The home screen icon |

**All files must stay together in the same folder.** Don't rename `index.html`.

---

## Setup — about 5 minutes, do it at home with Wi-Fi

### Step 1 — Put the files online (GitHub, free)

1. Go to **github.com** and make a free account
2. Tap **+** (top right) → **New repository**
3. Name it `aurora` → tick **Public** → **Create repository**
4. Tap **uploading an existing file**
5. Select **all the files** from this folder → **Commit changes**
6. Go to the **Settings** tab → **Pages** (left menu)
7. Under *Source* pick **Deploy from a branch** → branch **main** → folder **/ (root)** → **Save**
8. Wait 1–2 minutes, then reload. GitHub shows your address:
   `https://YOURNAME.github.io/aurora/`

### Step 2 — Install it

1. Open that address in **Safari** (it must be Safari, not Chrome)
2. Wait for the app to load fully — it's saving itself for offline use
3. Tap **Share** (the box with the arrow) → **Add to Home Screen**
4. Name it **Aurora** → **Add**

Done. You now have an Aurora icon on your home screen.

### Step 3 — Test it properly

1. Turn on **airplane mode**
2. Open Aurora from the home screen icon
3. Draw something, close the app completely, reopen it

If your drawing comes back, you're ready to fly.

---

## What changes once it's installed

- No back button, no ⋯ menu, no PDF or search buttons — **nothing but Aurora**
- Aurora notices it's installed and switches **Safe edges off** by itself, so you get the whole screen
- Your drawings are stored inside the app, and it asks iOS to keep them permanently

---

## Things worth knowing

**Drawings don't transfer.** The app has its own separate storage from Documents. Before you switch, open Aurora in Documents → **Export → Save .aurora file**, then open that file in the installed app.

**Keep the icon.** If you delete it from the home screen, iOS may delete the drawings stored in it too. Export anything important as `.aurora` or PNG.

**Updating.** If I send you a new version, upload the new `index.html` to GitHub, change `const V = "aurora-v2"` in `sw.js` to `aurora-v3`, upload that too, then open the app twice.

---

## If GitHub feels like too much

**WorldWideWeb** (free, App Store) runs a tiny web server on your iPhone. Point it at this folder, press Start, open the address it shows in Safari, then Add to Home Screen. No account needed — but the WorldWideWeb app has to stay running in the background.
