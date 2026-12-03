# SF2 Daily Attendance (Installable Offline App)

Developed by: HOMER B. CAMBANGAY — homer.cambangay@deped.gov.ph

## Publish on GitHub Pages
1. On github.com click **New repository**. Name it (e.g. `sf2-attendance`), set it to **Public**, click **Create**.
2. Click **uploading an existing file**, drag in **everything inside this folder** (index.html, sw.js, manifest.webmanifest, .nojekyll, README.md and the `icons` folder), then **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. Wait 1–2 minutes. Your link will be `https://YOUR-USERNAME.github.io/sf2-attendance/`

## Install on a phone
- **Android (Chrome):** open the link → tap **Install app** (or ⋮ menu → *Install app*).
- **iPhone/iPad (Safari only):** open the link → **Share** → **Add to Home Screen**.
- **Laptop (Chrome/Edge):** click the install icon in the address bar.
Open it once with internet; after that it works offline.

## Publishing an update later
Replace `index.html` in the repository, and change `VERSION` in `sw.js` (e.g. `sf2-v1` → `sf2-v2`). Phones update the next time they open the app with internet.

## Moving old data
Data saved in the old downloaded file does not carry over. In the old version tap **Save Backup File**, then in the installed app restore that backup.
