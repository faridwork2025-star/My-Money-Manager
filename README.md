# My Money Manager V2 — Firebase + Android

A personal finance app with private account data based on My Money Manager V1. The upgraded source retains the existing dashboard, budget planner, income/expense CRUD, search, savings goals, EMI/udhaar, reporting, CSV, PDF, backup/restore and light/dark theme.

## What's ready
- Firebase Email/Password sign-up, sign-in and password reset.
- Firestore documents under `users/{uid}/records/{recordId}`, with one record per transaction, category, goal, loan or monthly plan; settings use one separate document.
- Security Rules restrict all reads and writes to the authenticated account owner.
- Real-time snapshots and Firestore offline write queue. On your own device select **Trust this personal device for offline access**, then Apply preference. This enables persistent IndexedDB cache and persistent login. Shared devices use memory-only cache and a session login. Offline operation requires an initial online login and cached data. Persistent cache can remain after logout; clear site/app data only **after** sync and backup.
- Static Firebase Hosting build, cached app shell, Capacitor Android project (the same web assets work inside the Android app).
- For Android exports, the native share sheet lets you save/share CSV, JSON or generated PDF files. Web exports are normal browser downloads.

## Borrowed & Lent Money
The dedicated ledger displays all borrowed/lent records across months, balances, full linked repayment history, search, status and direction filters, and CSV export. It uses the existing Firestore schema and rules: a new loan can optionally record its initial cash movement as a transaction with an opening_ ID, not a repayment. Choose the previous-balance option if the cash movement was entered earlier to avoid double counting. Old debts without an opening cash transaction have no original date stored; existing linked payments retain their dates. For the actual device update, let all cloud changes sync and export a backup before replacing the app.

## Connected project
This build uses Firebase project `my-money-manager-farid-26`, Mumbai (asia-south1) Standard Firestore, and Email/Password Authentication. The Web SDK config is already included; do not replace it unless you intend to connect another project. The `.firebaserc` file selects the correct project.

## Step 1 — for a different Firebase project only
1. Visit https://console.firebase.google.com/ and create a project for My Money Manager. Do not overwrite another application's rules or hosting.
2. Project settings → General → Your apps → add a Web app. Copy the public Firebase Web config fields into `src/firebase-config.js`. Do not share passwords, admin keys, service account JSON, or refresh tokens. The web config is public by design; the database rules are what enforce private access.
3. Build → Authentication → Sign-in method → enable Email/Password.
4. Build → Firestore Database → Create database. Use production mode and choose your preferred region.
5. Use the included `firestore.rules`. Never use public read/write rules.

## Step 2 — build and test on Windows
Open Command Prompt or PowerShell in this extracted project folder.
```cmd
npm ci
npm test
npm run build
npm run dev
```
Open the localhost URL shown. Create a test account, record a small sample transaction, reload, and verify the same account/record on a second browser. Sign into a different account and confirm that records are not shared. Test offline by allowing all writes to sync, going offline, recording a test expense, reconnecting and confirming the expense appears on the other device. The first login requires internet.

## Step 3 — publish to Firebase Hosting
The Firebase CLI should be installed on your Windows computer (if missing: `npm install -g firebase-tools`).
```cmd
firebase login
firebase use --add
npm run build
firebase deploy --only firestore:rules,hosting
```
Choose the new dedicated project when prompted. The CLI prints the real live URL, normally project-id.web.app. Confirm the selected Firebase project before deploying.

## Step 4 — GitHub
This public source repository contains no personal financial records or personal budget amounts. New accounts begin with zero-value editable budgets; set your salary, savings target and category amounts in Budget Planner. Existing cloud accounts retain their saved settings. Never commit backups, passwords, service-account credentials or signing keys.

## Step 5 — Android APK

**GitHub Actions option:** Open Actions → Build Android debug APK → Run workflow. After a successful run, download the debug APK artifact. GitHub Actions usage limits may apply. This workflow has not yet been executed.

### Build on your PC
Install Android Studio with Android SDK and the JDK required by the generated Gradle project (Capacitor 7 uses Java 21). The native Android project is included.
```cmd
npm ci
npm run android:sync
npm run android:open
```
In Android Studio let Gradle sync and install requested SDK packages. Run on a device to test login, offline database sync and exports. Then choose Build → Generate App Bundles or APKs → Generate APKs (menu wording varies). Or from Command Prompt:
```cmd
cd android
gradlew.bat assembleDebug
```
Debug APK path: `android/app/build/outputs/apk/debug/app-debug.apk`. Install on your own Android device, allowing installation from the chosen source only when you trust the file. For distribution create and safely store your own release signing key; debug APK is for personal testing. Never commit your signing key.

## Data and conflict handling
Cloud is the authoritative store; local persistence is the Firestore cache, not a separate unprotected LocalStorage copy of all finances. Separate record writes preserve changes to different records. Simultaneous edits to the *same* record are last-write-wins, so avoid editing the same transaction on two devices while offline. Same-record financial invariant checks (e.g. simultaneous savings withdrawals) are UI checks, not server transactions. Review the resulting balance after reconnecting. The app displays syncing/queued status and errors. When shared-device memory persistence is used, do not close the tab before sync completes. Back up regularly.

Existing V1 data: download JSON backup from the old app first, sign into V2, wait for initial sync, then use Settings → Restore backup. It replaces the signed-in account's existing records after confirmation; use an empty account or first export a backup. Different website origins and APKs do not automatically import browser LocalStorage.

## Verification
Build and automated finance/record-sync logic tests have been run. Firebase Authentication and owner-only Firestore rules have been deployed to the connected project. Hosting is live at https://my-money-manager-farid-26.web.app. Live QA passed: email/password registration, owner create/read/update/delete, rejecting negative amounts, cross-account read/write/list rejection, anonymous access rejection; both temporary QA accounts were removed. The project includes a GitHub Actions workflow (manual trigger) for building a debug APK in GitHub. Live browser/device/offline sync testing and APK compilation must be confirmed separately. The included Firebase Web config is public client configuration; no service-account credentials, real records or signing keys are included.
