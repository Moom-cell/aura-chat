# Aura Chat — Native Android Application (`com.aurachat.app`)

Aura Chat is a complete native Android messaging project written in **Kotlin** and **Jetpack Compose** targeting **Android 8.0 (API 26)** through **Android 15 (API 35)**.

## What Is Included
- **Authentication**: Unique username reservation (Firestore transaction), email/username login, forgot password, persistent session, logout.
- **Messaging**: Real-time 1:1 and group chats, delivery & read receipts, typing indicators, online/last-seen presence, reply, forward, copy, edit, delete (for me / everyone), message search.
- **Audio & Video Calling**: Native WebRTC engine (`io.getstream:stream-webrtc-android`) with Firestore signaling, incoming call screen, call history, mute, speaker routing, and camera switching.
- **Media Sharing**: Firebase Storage upload pipeline for photos, videos, voice notes (`MediaRecorder` AAC), audio files, and documents.
- **24-Hour Status / Stories**: Photo/video/text stories with `expiresAt = +24h`, audience privacy modes (`everyone`, `contacts`, `except`, `only`), viewer tracking, emoji reactions, and scheduled Cloud Function purge.
- **52 Complete Themes**: `AuraThemes.kt` includes Royal Gold, Midnight Black, Royal Blue, Purple Luxury, Emerald Green, Rose Pink, Neon, Glassmorphism, Dark Luxury, Sunset, Ocean, Galaxy, Silver, Crimson, Lavender, plus 37 additional curated palettes with dark/light mode override.
- **Complete Customization**:
  - **App Icon & App Name Switching**: 6 real `<activity-alias>` launcher entries toggled via `PackageManager.setComponentEnabledSetting` plus `ShortcutManagerCompat` custom gallery picture shortcut pinning.
  - **Independent Per-Chat Wallpapers**: Stored inside DataStore keyed strictly by `chatId` (so Ali's wallpaper never alters Ahmed's wallpaper or any group chat), with brightness and crop zoom controls.
  - **Inbox Background**: Personal gallery image with blur, brightness, and transparency sliders.
  - **Typography & Colors**: Font family selection, text size scaling, bubble colors, and one-tap reset.
- **Settings Hub**: Account, privacy, security, notifications, themes, app icon, app name, wallpapers, inbox background, storage cache management, and help.

## Important Honesty Note
No external API keys or Firebase credentials are hardcoded in this repository. Before running against a live backend or compiling a signed APK:
1. Follow `FIREBASE_SETUP.md` to attach your own `app/google-services.json` and deploy Firestore/Storage rules & Cloud Functions.
2. Follow `WEBRTC_SETUP.md` if you want reliable cross-network TURN relay servers for calls.
3. Follow `APK_BUILD_GUIDE.md` to compile and install the APK in Android Studio or via GitHub Actions.
4. This project was generated in a Node.js web environment where the Android SDK/Gradle daemon is not installed, so it has **not** been compiled into a binary APK here. Open it in Android Studio Ladybug (or newer) to run Gradle sync and build/verify on an emulator or device.
