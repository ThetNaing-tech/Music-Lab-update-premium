# Music Academy — Android Native project

This is an Android Studio project wrapping the existing bilingual Music Academy learning experience in a native Android application using an Android WebView. The HTML is bundled in `app/src/main/assets/index.html`, so the learning app opens offline and does not require hosting or a browser install.

## Build an APK

1. Install **Android Studio** (current stable) on a computer.
2. Open this `MusicAcademyAndroid` folder with **File → Open**.
3. Allow Gradle sync and install Android SDK Platform 35 if prompted.
4. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. The debug APK is generated at:
`app/build/outputs/apk/debug/app-debug.apk`
6. Transfer that APK to the Android phone and install it. If prompted, allow installation from that file manager.

## Project details

* Application ID: `com.musicacademy.app`
* Version: `1.0.0` (versionCode 1)
* Minimum Android: Android 6.0 (API 23)
* Target / compile SDK: 35
* Offline: yes; app content is bundled locally
* Languages: Myanmar + English, using the existing in-app language switch

## Important

This environment does not contain the Android SDK or Gradle build tooling, so a signed/compiled APK cannot be produced or tested here. This package is the complete Android Studio source project; Android Studio can compile it after installing the SDK. For Google Play distribution, create a release signing key and build a signed AAB/APK.

## Build APK in GitHub Actions (no Android Studio on your phone needed)

This project includes `.github/workflows/build-apk.yml`. Push the project to a GitHub repository, then open **Actions → Build Android APK → Run workflow**. When the workflow finishes, open its run and download the `MusicAcademy-debug-apk` artifact. This produces a debug APK; it is not a Play Store release-signed APK.

