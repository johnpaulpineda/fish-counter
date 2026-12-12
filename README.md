# Fish Counter

Offline phone app (PWA) that counts fish tubs per species for each boat arrival.
A full tub is 40 kg (you can change this in Menu). Partial tubs are entered by weight.

- Fish count: +1 Tub, + Weigh (partial kg), per-species and grand totals, timestamped tub log with delete/undo
- Arrivals: one record per boat arrival (date, boat name, notes)
- Attendance: crew list, mark who worked each arrival
- Catch details per arrival (vessel dropdown, catch no., recorders, payao), company name/address
- Export to CSV, backup/restore (JSON)
- Optional upload of each catch to the company's SharePoint site (see SHAREPOINT-SETUP.md)

All data is kept on the phone (localStorage) and works with no signal.
SharePoint upload uses MSAL.js (vendored: msal-browser.min.js, msal-redirect-bridge.min.js, v5.30.0) and Microsoft Graph.

## Install on a phone
Open the hosted link once in Chrome (Android) or Safari (iPhone), then "Add to Home screen".
After that it works with no signal.

## Deploy to Firebase Hosting
```
firebase deploy --only hosting --project <your-project-id>
```
When you change `index.html`, bump `CACHE` in `sw.js` so phones pick up the update.
