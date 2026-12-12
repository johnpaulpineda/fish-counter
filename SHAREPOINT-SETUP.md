# Fish Counter: SharePoint setup (for the Microsoft 365 admin)

The app saves each catch into a company's SharePoint site as three CSV files
(totals, every tub, attendance), in a folder such as
`Documents/Fish Counter/2026-12-06 QUEEN REMY Catch 1/`.
It signs in with the recorder's own Microsoft 365 account, so it can only write
to sites that person can already edit.

Both companies are on the same Microsoft 365 tenant, so **one app registration
serves both**. Each phone then points at its own company's site.

## 1. Register the app (once, about 5 minutes)
1. Go to https://entra.microsoft.com and sign in as an admin.
2. Open **App registrations** (under Applications), then **New registration**.
3. Name: `Fish Counter`.
4. Supported account types: **Accounts in this organizational directory only**.
5. Redirect URI: choose platform **Single-page application (SPA)** and enter the
   app's address followed by `/auth.html`, for example
   `https://YOUR-PROJECT.web.app/auth.html`.
   The exact address is shown in the app under **Menu > SharePoint**.
6. Click **Register**.

## 2. Give it permission to save files
1. In the new registration open **API permissions > Add a permission > Microsoft Graph > Delegated permissions**.
2. Tick **Sites.ReadWrite.All** and click **Add permissions**.
3. Click **Grant admin consent for <your organization>** so recorders are not asked.

## 3. Send these two values to the recorders
From the registration's **Overview** page:
- **Application (client) ID**
- **Directory (tenant) ID**

## 4. On each phone
Open the app, go to **Menu > SharePoint** and fill in:
- **Site address**: the company's site, e.g. `https://yourtenant.sharepoint.com/sites/VictoryFishing`
- **Folder**: `Fish Counter` (or any folder name)
- **App (client) ID** and **Directory (tenant) ID** from step 3

Tap **Save settings**, then **Sign in to Microsoft 365**. After that, catches
are sent automatically whenever the phone has signal, and again whenever a
catch is changed. **Send now** sends straight away.

Recorders need edit access to their company's site.
