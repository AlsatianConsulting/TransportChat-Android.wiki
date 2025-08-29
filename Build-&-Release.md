# Build & Release

## Debug Build
1. Open in Android Studio.
2. Select a device or emulator.
3. Press **Run**.

## Release Build
1. Configure your **signing config** in `Gradle`.
2. **Build → Generate Signed Bundle / APK…**
3. Choose **Release**, sign, and build.

## Target & Min SDK
- Target: current stable Android SDK (recommend 34+)
- Min: adjust as needed; NSD and multicast behave better on newer devices.

## Permissions
- `INTERNET`, `ACCESS_WIFI_STATE`, `CHANGE_WIFI_MULTICAST_STATE`
- `POST_NOTIFICATIONS` (runtime on Android 13+)