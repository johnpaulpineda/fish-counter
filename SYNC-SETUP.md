# Sync between phones (Firebase)

Firebase project: `fish-counter-app-2026` (separate from any other project).

One-time setup in the Firebase console (https://console.firebase.google.com/project/fish-counter-app-2026):
1. Build > Firestore Database > Create database. Location: asia-southeast1 (Singapore). Start in production mode.
2. Build > Authentication > Get started > Email/Password > Enable.
3. Authentication > Users > Add user: one account per company, for example
   victory-sync@yourdomain and the second company's account. Each company uses its own account on all of its phones.

Deploy (from this folder, on the laptop that is signed in to the Firebase CLI):

    firebase deploy --only firestore:rules,hosting

The app is then at https://fish-counter-app-2026.web.app. On each phone: open it, Add to Home Screen,
then Menu > Sync between phones > sign in.

How it syncs: every tub, receipt line, labor, attendance record, arrival and the settings are separate
documents under co/<account>/docs. Phones keep working offline and send changes when back online.
Two phones editing the same record at the same moment: the last save wins for that one record.
SharePoint settings stay per phone.
