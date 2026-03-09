# Rick OS v3.0 — PWA Deployment

Three files. All go in the same GitHub repository root.

## Files
- `index.html` — the full app
- `sw.js` — service worker (offline + notifications)
- `manifest.json` — PWA install config

## Deploy to GitHub Pages

1. Create a new GitHub repository (public)
   - Go to github.com → New repository
   - Name it `rick-os` (or anything you want)
   - Set to Public
   - Do NOT initialise with README (you already have files)

2. Push the three files
   ```bash
   cd ~/projects
   mkdir rick-os && cd rick-os
   # Copy the three files here, then:
   git init
   git add .
   git commit -m "Rick OS v3.0 — initial deploy"
   git branch -M main
   git remote add origin git@github.com:YOUR_USERNAME/rick-os.git
   git push -u origin main
   ```

3. Enable GitHub Pages
   - Go to your repository → Settings → Pages
   - Source: Deploy from branch → main → / (root)
   - Save
   - Wait 2–3 minutes

4. Your app is live at:
   `https://YOUR_USERNAME.github.io/rick-os/`

## Install on Phone

**Android (Chrome):**
- Open the URL in Chrome
- Tap the three-dot menu → "Add to Home screen"
- OR wait for the install banner in the app

**iOS (Safari):**
- Open the URL in Safari (not Chrome)
- Tap the Share button → "Add to Home Screen"
- This is required for notifications on iOS

## Notifications

- Open the app → Rituals tab → Notifications section
- Tap "Enable Notifications" and grant permission
- Tap "Reschedule Today" each morning when you open the app
- Notifications fire at scheduled times as long as the app was opened that day


🔔 = includes alarm sound on tap
