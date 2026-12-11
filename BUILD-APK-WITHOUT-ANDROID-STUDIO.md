# Build the APK without installing Android Studio

This project includes a GitHub Actions workflow that builds the APK in the cloud.

1. Create/sign in to a GitHub account.
2. Create a new repository (Public or Private) named `offline-club-android`.
3. Upload the contents of this project folder to the repository root (the `app` folder, root Gradle files, and `.github` folder must be at the top level).
4. Open the repository's **Actions** tab and select **Build Offline Club APK**.
5. Click **Run workflow**. Wait for the workflow to finish successfully.
6. Open the completed workflow run and download the artifact named `offline-club-debug-apk`.
7. Extract the downloaded artifact. It contains `app-debug.apk`.
8. Send `app-debug.apk` to your Android phone and install it. Android may ask you to allow installs from that file manager/browser; only proceed with the APK you built from your own repository.

This produces a debug APK for testing, not a Play Store release. The app currently uses manual screen-time entry; automatic usage tracking is not included.
