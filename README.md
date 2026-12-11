# Offline Club – Android app (v1.0)

A native Android starter app built with Kotlin and Jetpack Compose, using the Offline Club cream + sage green identity.

## Included in this first version
- Home dashboard and 7-day challenge progress
- Seven short daily challenge tasks with completion tracking
- Offline activity ideas with checkboxes
- Manual screen-time and starting-baseline entry
- Local persistence using Android SharedPreferences
- Bottom navigation and offline-first operation

## Important limitation
Screen time is entered manually in this version. The app does not silently read app usage. Automatic tracking would require a separate Usage Access permission flow and additional device testing; it is intentionally not enabled in this starter release.

## Build with Android Studio
1. Install Android Studio (recent stable version) and Android SDK Platform 35.
2. Open this folder (`offline_club_android`) in Android Studio.
3. Let Gradle sync complete. Use JDK 17.
4. Connect an Android phone with USB debugging enabled, or create an emulator.
5. Press **Run**.

Package: `com.offlineclub.app`  
Minimum Android: Android 8.0 (API 26)  
Target SDK: 35

This is the editable Android Studio source project, not a prebuilt APK.
