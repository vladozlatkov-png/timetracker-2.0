# Time Tracker PWA — v2

## Changelog

### v2 (current)
- **Multiple simultaneous timers** — tap any number of activities at once; each runs independently
- **Notes per entry** — a modal appears when you stop a timer asking for an optional note; notes appear in the log and CSV export
- **Custom sub-activity names** — every sub-activity list ends with "Custom…"; tapping it prompts you to type any name, used for that entry only (not saved permanently)
- **Buttons fill the full screen** — the 8-button grid now uses all available vertical space
- **Active timer stack** — all running timers shown as a live strip above the grid with elapsed time and individual Stop buttons
- **CSV now includes Notes column**

### v1
- 8 main activities, single timer at a time
- Hold 0.6s for sub-activity picker
- 3 tabs: Track, Log, Export
- Daily / weekly / monthly CSV export
- PWA: installs on phone, works offline, data in localStorage
- Dark theme, mobile-first

---

## How to deploy (same as v1)

**Netlify (fastest):**
1. netlify.com → new site → drag this folder
2. Open the URL in Safari (iPhone) or Chrome (Android)
3. Add to Home Screen

**GitHub Pages:**
1. New public repo → upload all files
2. Settings → Pages → main branch / root
3. URL: `https://yourusername.github.io/reponame`

**VPS with Nginx:**
```bash
sudo cp -r . /var/www/timetracker
# point nginx root to /var/www/timetracker
```

---

## Data notes
- Data key changed from `tt_v1` to `tt_v2` in localStorage
- To migrate old entries: open browser console and run:
  ```js
  const old = JSON.parse(localStorage.getItem('tt_v1') || '[]');
  const cur = JSON.parse(localStorage.getItem('tt_v2') || '[]');
  localStorage.setItem('tt_v2', JSON.stringify([...cur, ...old]));
  ```
