# BEAST KING — Android project

A standalone Android WebView workout app prototype with local progress saving, rank selection, XP, daily missions, and weekly cycle refresh.

## Build APK using GitHub Actions
1. Create a new GitHub repository named `Beast-King`.
2. Upload the contents of this folder to the repository root (not the folder itself).
3. Open the repository's **Actions** tab.
4. Select **Build Beast King APK** and run it, or push to `main`.
5. Open the completed workflow run and download the `Beast-King-debug-apk` artifact.
6. Extract the ZIP and install `app-debug.apk` on your Android phone.

## Notes
- This is the first working foundation, not the final feature-complete release.
- Workout progress is stored locally on the device using browser local storage.
- Weekly missions refresh when a new Monday cycle is detected.
- This initial prototype uses a fixed exercise library with progressive scaling. Later iterations can add richer exercise libraries, custom equipment settings, timers, reminders, safer readiness logic, and more detailed rank promotion requirements.
- The Android project uses Android Gradle Plugin 8.7.3 and Gradle 8.9 with Java 17.
