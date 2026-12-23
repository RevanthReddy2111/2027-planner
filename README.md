# 2027 Daily Tracker (Android)

Offline Android app. All data stays on the phone.

## Get the APK
**Option A – Android Studio:** File > Open this folder, wait for sync, then Build > Build APK(s).
Output: `app/build/outputs/apk/debug/app-debug.apk`

**Option B – command line (needs JDK 17 + Android SDK):** `./gradlew assembleDebug`

**Option C – GitHub (no installs):** push this folder to a new GitHub repo. The "Build APK" action runs
automatically; download `DailyTracker2027-apk` from the run's Artifacts.

## Install
Copy `app-debug.apk` to the phone, open it, allow "install unknown apps" for your file manager/browser when asked.

## App files
The whole app lives in `app/src/main/assets/www/` (index.html, style.css, core.js, app.js).
Tests for the logic: `node tests/core.test.js`
