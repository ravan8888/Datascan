# Radeecal Card Scanner (Android)

Scan visiting cards (or add contacts manually), tag them by Industry, Exhibition and
Reference data set, filter, export to Excel/CSV, and share contacts as vCard or via WhatsApp.
Everything works offline and data stays on the phone.

## Build the APK — option A: Android Studio (about 10 minutes the first time)
1. Install Android Studio (free): https://developer.android.com/studio
2. File > Open > select this `RadeecalCardScanner` folder. Wait for "Gradle sync" to finish
   (it downloads the Android build tools once).
3. Build > Build App Bundle(s) / APK(s) > Build APK(s).
4. Click "locate" in the popup. The file is `app/build/outputs/apk/debug/app-debug.apk`.
   For the release build run `gradlew assembleRelease` → `app/build/outputs/apk/release/app-release.apk`.

## Build the APK — option B: GitHub (no software to install)
1. Create a private repository on github.com and upload this folder's contents
   (keep the `.github` folder).
2. Open the repository's **Actions** tab. The "Build APK" workflow runs automatically.
3. When it shows a green tick, open the run and download **Radeecal-Card-Scanner-APK**
   (a zip containing the .apk).

## Install on a phone
Copy the .apk to the phone (WhatsApp/Drive/USB), tap it, and allow "Install unknown apps"
for the app you opened it from. On first launch, enter the owner name and email.

## Notes
- The APK is signed with the standard debug key, which is fine for sharing within the team.
  For Google Play, generate your own key in Android Studio: Build > Generate Signed App Bundle / APK.
- App code: `app/src/main/assets/index.html` (the whole app UI) and
  `app/src/main/java/com/radeecal/cardscanner/MainActivity.java` (camera, saving and sharing files).
- Exports are saved to Downloads/Radeecal on the phone.
- OCR: Tesseract.js (Apache 2.0), Excel: SheetJS Community Edition (Apache 2.0), bundled under assets/lib.
