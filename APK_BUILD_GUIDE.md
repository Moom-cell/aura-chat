# APK Build & Release Guide

## Option 1: Build in Android Studio (Recommended)
1. Unzip `AuraChat-Android-Project.zip` to a local folder.
2. Open **Android Studio Ladybug (2024.2+)** with **JDK 17**.
3. Choose **File → Open** and select the extracted `android-project` folder.
4. Wait for **Gradle Sync** to download dependencies and generate `gradle-wrapper.jar`.
5. Place your real `google-services.json` inside `app/` (see `FIREBASE_SETUP.md`).
6. Build Debug APK: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
   - Output: `app/build/outputs/apk/debug/app-debug.apk`
7. Install on a connected Android 8.0+ device or emulator via **Run (Shift+F10)**.

## Option 2: Build via Command Line
```bash
# Bootstrap gradle-wrapper.jar if not opened in Android Studio yet
gradle wrapper --gradle-version 8.11.1

# Build Debug APK
./gradlew assembleDebug

# Build Release APK (requires signing keystore in local.properties)
./gradlew assembleRelease
```

### Release Signing Configuration (`local.properties`)
```properties
RELEASE_STORE_FILE=aura-release.jks
RELEASE_STORE_PASSWORD=your_store_password
RELEASE_KEY_ALIAS=aura_key
RELEASE_KEY_PASSWORD=your_key_password
```

## Option 3: Automated GitHub Actions Build
This project includes `.github/workflows/build-apk.yml`.
1. Push the extracted project to a GitHub repository.
2. Optionally add repository secrets: `GOOGLE_SERVICES_JSON_BASE64`, `AURA_TURN_URL`, `AURA_TURN_USER`, `AURA_TURN_PASS`.
3. Trigger the **Build Aura Chat Android APK** workflow from the **Actions** tab and download the `AuraChat-debug-apk` artifact.

## Note on Android Launcher Icon & Name Switching
- The 6 preset launcher icon/name aliases (`Aura Chat`, `Aura Gold`, `Aura Dark`, `Aura Wave`, `Aura Mint`, `Aura Rose`) use official `<activity-alias>` manifest declarations. Some Android launchers take 1–5 seconds to refresh the icon after switching.
- For a custom gallery photo icon and arbitrary custom app name, Android restricts runtime APK resource rewriting, so Aura Chat uses `ShortcutManagerCompat.requestPinShortcut` to pin a custom home-screen shortcut.
