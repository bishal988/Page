PAGE Café POS - Android Studio Project
=====================================

WHAT IS INCLUDED
- The uploaded PAGE Café offline POS HTML is bundled in app/src/main/assets/index.html.
- Android WebView launcher so the app opens the local HTML without internet.
- JavaScript and local storage are enabled so the existing order/cart data can persist on the phone.
- Menu photos embedded in the HTML remain included.

IMPORTANT
This is an Android Studio project source ZIP, NOT a compiled APK.
An Android SDK/Gradle build environment is required to create the APK.
The previous CodeOnTheGo build error was caused by a missing local Maven dependency, so this project is configured to use Google's and Maven Central's repositories.

BUILD IN ANDROID STUDIO
1. Extract this ZIP.
2. Open the extracted PAGE_Cafe_Android_Project folder in Android Studio.
3. Allow Gradle sync and install the Android SDK platform requested by the project (API 35).
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. The APK is normally created at app/build/outputs/apk/debug/app-debug.apk.
6. Install the APK on your Android phone.

OFFLINE / UPDATES
- The bundled menu works offline.
- The current HTML's menu editing/export/import features are preserved as supplied.
- To change the bundled app version later, replace app/src/main/assets/index.html with the updated HTML and rebuild the APK.
- A remote update system is not configured in this first Android wrapper. It can be added later, but requires a hosted update source and version-check logic.

PACKAGE
Application ID: com.pagecafe.pos
App name: PAGE Café POS
Minimum Android: 6.0 (API 23)


CLOUD APK BUILD (NO ANDROID SDK ON YOUR PHONE)
==============================================
This project includes .github/workflows/build-apk.yml.

1. Sign in to GitHub and create a NEW repository (for example: page-cafe-pos).
2. Upload/extract the contents of this project into the repository. The .github folder must be at the repository root.
3. Open the repository's Actions tab.
4. Select "Build PAGE Cafe POS APK".
5. Tap "Run workflow" (or wait for the automatic build after pushing to main).
6. When the workflow finishes successfully, open that workflow run.
7. Under Artifacts, download "PAGE-Cafe-POS-debug-APK".
8. Extract the downloaded artifact ZIP. It contains app-debug.apk.
9. Open app-debug.apk on your Android phone and allow installation from that source if Android asks.

NOTE
- GitHub Actions builds the APK in the cloud; it does not automatically install it on your phone.
- This is a debug/test APK, not a Play Store release-signed APK.
- You must have a GitHub account and upload this project to your repository before the workflow can run.
- The app currently bundles the offline HTML/menu. Remote menu synchronization is not implemented yet.
