# IRON·LOG 🏋️

A fast, offline-first **hybrid-athlete gym tracker** — log strength work and conditioning, track weekly muscle volume and PRs, and export to Excel or JSON. Zero build step, no backend, no account. Your data lives in your browser.

**Live app:** https://jeffersonpikejr.github.io/Iron-Log/

## Features

- **Day-by-day logging** — sets, weight, reps, RIR for lifts; duration / speed / elevation / avg HR for cardio
- **Per-exercise references** — last session + PRs surfaced inline as you log
- **Quick-picks that learn** — every weight and rep count you've logged for a lift becomes a one-tap button for that lift, so odd counts (9, 11, 13…) don't need retyping
- **Custom exercises** and reorderable exercise lists
- **Routine-cycle tracking** — day-agnostic. Tap **Finish workout** in a session to check it off for the current cycle; **Start new cycle** when your rotation's done. No calendar-week reset, so it doesn't matter which weekday you train.
- **Workouts stay open until you finish them** — leave a session half done and it's still checked off when you come back the next day, with each set filed under the day you did it. **Finish** dates the workout to its last logged set, and **Completed on** lets you change that date and move the sets with it. On any past day, **Logged on** moves that day's workout. After three days the app asks whether to finish it, keep going or start fresh.
- **Volume rollups** by muscle group (all worked muscles — push, pull, legs, traps, calves & core) counted **for the current cycle**, plus an **all-time PR** sheet
- **Recovery day toggle** — flag a day as under-recovered to switch each session to a streamlined version (fewer working sets, easier cardio targets); per-exercise streamlined prescriptions are editable in the workout builder
- **Export** — one-click `.xlsx` (Training Log + Weekly Volume + PRs) or `.json` backup; **import** to merge a backup back in
- **Installable PWA** — add to home screen, works fully offline
- **Local-first & private** — all data persists in `localStorage` on your device; nothing is sent anywhere

## Tech

A single static `index.html` (inline HTML/CSS/vanilla JS using a tiny `h()` hyperscript helper), a PWA `manifest.json`, a service worker (`sw.js`), and the app icons. [SheetJS](https://sheetjs.com/) is loaded on demand from CDN only when you export to Excel, so it never blocks first paint.

## Run locally

It's a static site — serve the folder with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

A plain server (rather than opening the file directly) is needed so the service worker and manifest register correctly.

## Deployment

Hosted on **GitHub Pages** via branch publishing: pushing to `main` republishes the site automatically (Settings → Pages → "Deploy from a branch", `main` / root). All asset paths are relative, so the app works correctly when served from the `/Iron-Log/` project subpath. A `.nojekyll` file tells Pages to serve the files verbatim (skip Jekyll).

To ship a change: edit the files, commit, and push to `main`.

```bash
git add -A
git commit -m "your message"
git push
```

When the service worker assets change, bump `CACHE` in `sw.js` (e.g. `ironlog-v8` → `ironlog-v9`) so installed clients pick up the new version. Bump `APP_VERSION` in `index.html` to the **same** number — it's shown in the header (next to the logo) and in the ⚙️ settings panel so you can confirm at a glance which build is running.

## Data & privacy

There is no server. Your training history never leaves your device. Use **Export → JSON** regularly to back up; clearing site data or uninstalling the PWA wipes `localStorage`.
