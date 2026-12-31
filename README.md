# Calculus for Options Trading — standalone web app

Braintrust Capital® training course, packaged as an installable, offline-capable web app (PWA) for GitHub Pages.

## Files

| File | Purpose |
|---|---|
| `index.html` | The full course: 10 modules, labs, quizzes, formula sheet |
| `manifest.json` | App name, icons, colors — makes it installable |
| `sw.js` | Service worker — caches the course, KaTeX and fonts for offline use |
| `icons/` | Home Screen and browser icons |

## Deploy to GitHub Pages

1. On GitHub, create a new repository, e.g. `options-calculus` (public, or private on a paid plan).
2. Upload every file in this folder, keeping the `icons/` folder: **Add file → Upload files**, drag the contents in, **Commit changes**.
3. **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`, **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/options-calculus/`.

Command-line alternative:

```bash
cd options-app
git init && git add . && git commit -m "Options calculus course"
git branch -M main
git remote add origin https://github.com/<your-username>/options-calculus.git
git push -u origin main
```

Then turn on Pages as in step 3.

## Install on iPhone or iPad

1. Open the site URL in **Safari**.
2. Tap **Share → Add to Home Screen → Add**.
3. It launches full-screen with its own icon. After the first visit it works offline.

On Android/Chrome or desktop Chrome/Edge, use the install icon in the address bar or **Install app** from the menu.

## Updating the course

1. Edit `index.html` and commit.
2. In `sw.js`, bump `VERSION` (e.g. `options-calculus-v2`) and commit, so installed copies drop the old cache.
3. Users get the new version the next time they open the app online.

## Notes

- **Progress** is stored in the device's browser (localStorage, key `btc-calc-options-v1`). It is per device and per site, so progress made in the Claude artifact does not carry over.
- **Custom domain** (e.g. `learn.braintrustcapital.com`): Settings → Pages → Custom domain, then add a CNAME record pointing to `<your-username>.github.io`.
- **Compliance:** the footer carries an education-only disclaimer; review before distributing to clients or the public.
