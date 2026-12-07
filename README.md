# Fish Counter

Offline phone app (PWA) that counts fish tubs per species for each boat arrival.
A full tub is 40 kg (you can change this in Menu). Partial tubs are entered by weight.

- Fish count: +1 Tub, + Weigh (partial kg), per-species and grand totals, timestamped tub log with delete/undo
- Arrivals: one record per boat arrival (date, boat name, notes)
- Attendance: crew list, mark who worked each arrival
- Export to CSV, backup/restore (JSON)

All data stays on the phone (localStorage). No server or account needed.

## Install on a phone
Open the hosted link once in Chrome (Android) or Safari (iPhone), then "Add to Home screen".
After that it works with no signal.

## Deploy to Firebase Hosting
```
firebase deploy --only hosting --project <your-project-id>
```
When you change `index.html`, bump `CACHE` in `sw.js` so phones pick up the update.
