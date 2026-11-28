# SYLLABUS Android app

This Android Studio project wraps your original `SYLLABUS.html` in an Android WebView.
The original HTML is bundled at `app/src/main/assets/index.html`; JavaScript and DOM
storage are enabled so the existing tracker and its localStorage progress saving work.

## Build an APK in Android Studio
1. Open this folder in Android Studio.
2. Allow Gradle sync to finish (Android SDK 35 and Java 17 are required).
3. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. The debug APK will be at:
   `app/build/outputs/apk/debug/app-debug.apk`

## Build using GitHub Actions
1. Create a GitHub repository and upload the contents of this project.
2. Open the repository's **Actions** tab.
3. Run **Build SYLLABUS APK** (or push to the `main` branch).
4. Download the `SYLLABUS-debug-apk` artifact from the completed workflow run.

## Notes
- The APK is a debug build, suitable for installing/testing directly on your Android phone.
- The HTML currently loads Tailwind CSS and Google Fonts from their CDNs, so those visual
  resources need an internet connection. The tracker itself is bundled in the APK.
- Progress is stored locally in the app's WebView storage. Clearing app data can erase it;
  use the tracker’s Export Backup option to keep a backup.
