# SHUBH — Android App Lock (v2.0.0)

**Control Your Time, Control Your Life.**

Native Android application built with **Kotlin**, **Jetpack Compose**, **DataStore**, **UsageStatsManager**, and **Foreground Services**.

## Supported Lock Durations
- 12 Hours Lock (`43,200,000 ms`)
- 24 Hours Lock (`86,400,000 ms`)
- 48 Hours Lock (`172,800,000 ms`)
- 72 Hours Lock (`259,200,000 ms`)
- 7 Days Lock (`604,800,000 ms`)

## Required Android Permissions
1. `PACKAGE_USAGE_STATS` — Detects when a locked application opens in the foreground.
2. `SYSTEM_ALERT_WINDOW` — Displays the SHUBH full-screen lock screen over blocked apps.
3. `RECEIVE_BOOT_COMPLETED` — Restores active lock countdowns automatically after device restart.
4. `FOREGROUND_SERVICE` & `FOREGROUND_SERVICE_SPECIAL_USE` — Keeps the lock monitor alive reliably.
5. `POST_NOTIFICATIONS` — Displays live countdown & auto-unlock notifications on Android 13+.
6. `SCHEDULE_EXACT_ALARM` — Guarantees automatic unlocking at the exact expiry millisecond.
7. Optional Device Admin (`BIND_DEVICE_ADMIN`) — Prevents accidental uninstallation during strict sessions.

## Building the Installable Release APK
This project includes a complete Gradle release build configuration with R8 minification, resource shrinking, and optional release keystore signing via environment variables (`SHUBH_KEYSTORE_PATH`, `SHUBH_KEYSTORE_PASSWORD`, `SHUBH_KEY_ALIAS`, `SHUBH_KEY_PASSWORD`).

### Option 1: Android Studio (Recommended)
1. Open the `android-app` folder in Android Studio Ladybug or newer.
2. Let Gradle sync using JDK 17 and Android SDK 35.
3. Run **Build → Generate Signed Bundle / APK → APK → release**.

### Option 2: Command Line
```bash
cd android-app
gradle testDebugUnitTest
gradle assembleRelease
```
The compiled APK will be generated at:
`android-app/app/build/outputs/apk/release/app-release.apk`

### Option 3: GitHub Actions CI
Push this repository to GitHub and trigger **Actions → Build Signed SHUBH Release APK**. Download the compiled release APK artifact from the workflow run.
