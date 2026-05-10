# CFT Week Tracker · 11–17 May 2026

A single-file interactive weekly tracker for the CarbonFuelTech team.

## What it does

- 7-day visual schedule with all tasks for the week
- Checkboxes that persist on each device (localStorage)
- Filter by owner (Hari, Rahul, Vineet, Deep Lata, Revathy, CS Sneha)
- Critical deadlines and overdue items highlighted
- Live progress ring at the top
- Risk register and end-of-week definition of done
- Mobile responsive
- Print-friendly

Progress is saved per-device. If you want shared real-time state across the team, see the "Optional: shared state" section below.

---

## Deploy in 60 seconds

### Option 1 · Netlify Drop (fastest, no account needed)

1. Open https://app.netlify.com/drop
2. Drag `index.html` (or the whole folder) onto the page
3. You get a public URL instantly. Share with the team.

### Option 2 · GitHub Pages (recommended for a permanent home)

```bash
# In a new repo
git init cft-week-tracker
cd cft-week-tracker
# copy index.html into this folder
git add index.html
git commit -m "CFT week tracker · v1"
git branch -M main
git remote add origin https://github.com/<your-username>/cft-week-tracker.git
git push -u origin main
```

Then on github.com:
- Repo → **Settings** → **Pages**
- Source: **Deploy from branch** → **main** → **/ (root)** → **Save**
- Wait ~1 minute, your tracker is at `https://<username>.github.io/cft-week-tracker/`

### Option 3 · Vercel (free, custom domain easy)

```bash
npm i -g vercel
vercel
# follow prompts, accept defaults
```

### Option 4 · Just open the file

Double-click `index.html`. It works fully offline.

---

## Sharing with the team

Once deployed, share the URL in your CFT Slack / WhatsApp. Each team member opens it on their phone or laptop, and their checkmarks stay on their own device.

To share the same state across people, see below.

---

## Optional · Shared state across the team

The current build uses `localStorage`, which is per-device. If you want everyone to see the same checkmarks update live, swap the storage layer for one of:

- **Firebase Realtime Database** (free tier, ~5 mins to wire up)
- **Supabase** (free tier, Postgres-backed)
- **A Google Sheet via a published JSON endpoint**
- **JSONBin.io** (simplest — single public bin per week)

The easiest drop-in: replace `saveState()` and the initial `localStorage.getItem` with calls to JSONBin's REST API. Ask me if you want that variant — I can produce it in a follow-up.

---

## Updating the schedule

All week data lives at the top of the `<script>` block in `index.html`:

```js
const days = [
  { key:"mon", name:"Monday", date:"11 May", weekend:false, tasks:[
    { id:"m1", text:"...", owner:"vineet", crit:true },
    ...
  ]},
  ...
];
```

To add a task:
- Pick a unique `id` (used as the storage key, so don't reuse old IDs if you want them re-checked)
- Set `owner` to one of: `hari`, `rahul`, `vineet`, `deeplata`, `revathy`, `cs`, `all`
- Add `crit:true` to mark it as critical
- Add `tag:"hard"` for hard deadlines or `tag:"overdue"` for overdue items

For a fresh week, change the dates and replace the tasks array.

---

## File structure

```
cft-week-tracker/
└── index.html      ← the entire app, single file
```

That's it. No build step, no dependencies, no node_modules.

---

## License & ownership

Internal CarbonFuelTech document. Not for distribution outside the team.
