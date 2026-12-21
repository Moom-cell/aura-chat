# WebRTC Audio & Video Calling Setup

Aura Chat uses `io.getstream:stream-webrtc-android` with Firestore-based SDP/ICE signaling (`CallSignalingRepository.kt`).

## Default STUN Servers
Two public Google STUN servers (`stun:stun.l.google.com:19302`, `stun:stun1.l.google.com:19302`) are configured out of the box and work for direct peer connections on most Wi-Fi networks.

## Adding a TURN Server (Recommended for Production / Cellular NAT)
Users behind strict mobile carrier NAT or corporate firewalls need a TURN relay server (e.g., self-hosted `coturn`, Metered.ca, Twilio Network Traversal, or Cloudflare Calls).

Add your credentials to `local.properties` in the Android project root (never commit this file):
```properties
AURA_TURN_URL=turn:your-turn-server.example.com:3478
AURA_TURN_USER=your_username
AURA_TURN_PASS=your_password
```
`app/build.gradle.kts` automatically injects these into `BuildConfig.TURN_URL`, `BuildConfig.TURN_USER`, and `BuildConfig.TURN_PASS`, which `WebRtcCallManager.kt` appends to the ICE server list.
