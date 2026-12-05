SnowDuel Android APK v1.3 — rebuild trigger

The Android project is in this directory.
The release APK is built from app/src/main/assets/index.html and the Android WebView wrapper.

Build locally:
  gradle assembleRelease

Output:
  app/build/outputs/apk/release/app-release.apk

The GitHub Actions workflow verifies the APK signature and publishes a direct APK asset:
  https://github.com/vlasgram-lang/snowduel/releases/latest/download/app-release.apk

The two player control groups are anchored below their respective characters.
The build uses adaptive canvas resolution, fewer background snowflakes, shorter projectile trails,
and a bounded particle pool to reduce load on older tablets.

The repository test-signing key is for sideload/testing only, not Google Play distribution.
