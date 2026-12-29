# Google Play Store Setup Guide — AMMAN BRT RUNNER

This Android project compiles cleanly out-of-the-box on GitHub Actions (`./gradlew assembleDebug` / `bundleRelease`) with zero external API keys required.

## Included Native Features
- **Studio App Icons**: High-res `ic_launcher.png` & `ic_launcher_round.png` generated for all 5 Android densities (`mdpi` to `xxxhdpi`).
- **Zero-Flash Dark Launch Theme**: `#0B1224` native window background matching the animated HTML splash screen.
- **Native `AndroidBridge`**:
  - `AndroidBridge.vibrate(ms)` — Native Android tactile haptics (`VIBRATE` permission included).
  - `AndroidBridge.shareScoreText(text)` — Native Android Share Sheet for WhatsApp/Instagram.
  - `AndroidBridge.submitLeaderboardScore(score)` — Ready for Google Play Games Services v2 (`com.google.android.gms:play-services-games-v2`).
  - `AndroidBridge.showRewardedAd(callbackName)` — Ready for AdMob (`com.google.android.gms:play-services-ads`).
- **In-App Privacy Policy**: Built directly into the Settings modal for Google Play Console compliance.

## Optional: Connecting AdMob & Play Games Later
1. Add `implementation("com.google.android.gms:play-services-ads:23.6.0")` and/or `implementation("com.google.android.gms:play-services-games-v2:20.1.2")` to `app/build.gradle.kts`.
2. Add your AdMob App ID (`com.google.android.gms.ads.APPLICATION_ID`) and Play Games App ID (`com.google.android.gms.games.APP_ID`) as `<meta-data>` entries inside `AndroidManifest.xml`.
3. Connect `submitLeaderboardScore` and `showRewardedAd` inside `MainActivity.kt`.
