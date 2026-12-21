# Firebase Backend Setup Guide

Aura Chat uses Firebase for Authentication, Cloud Firestore, Cloud Storage, Push Notifications (FCM), and scheduled 24-hour Status expiry cleanup. No credentials are pre-populated.

## 1. Create a Firebase Project
1. Go to [Firebase Console](https://console.firebase.google.com/) and create a project (e.g., `aura-chat-prod`).
2. Click **Add App → Android**.
3. Enter package name: `com.aurachat.app` (and optionally add `com.aurachat.app.debug` for debug builds).
4. Download `google-services.json` and place it at:
   ```
   app/google-services.json
   ```
   *(See `app/google-services.json.template` for the expected structure.)*

## 2. Enable Firebase Products
1. **Authentication → Sign-in method**: Enable **Email/Password**.
2. **Firestore Database**: Create database in production mode.
3. **Storage**: Create default bucket for avatars, chat media, and status videos/images.
4. **Cloud Messaging**: Enabled automatically for Android via `google-services.json`.

## 3. Deploy Security Rules & Indexes
Install the Firebase CLI (`npm install -g firebase-tools`), log in, and run from the `firebase/` directory:
```bash
cd firebase
firebase login
firebase use --add   # select your Firebase project
firebase deploy --only firestore:rules,firestore:indexes,storage:rules
```

## 4. Deploy Cloud Functions (Push Alerts & 24h Status Expiry)
Upgrade your Firebase project to the Blaze plan (required for scheduled Cloud Functions), then run:
```bash
cd firebase/functions
npm install
cd ..
firebase deploy --only functions
```
Functions deployed:
- `notifyOnNewMessage` — sends FCM notifications when messages arrive.
- `notifyOnIncomingCall` — sends high-priority call alerts.
- `cleanupExpiredStatuses` — runs every 60 minutes to delete expired 24-hour status stories.
