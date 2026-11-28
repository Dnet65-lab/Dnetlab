# Forge Studio – Android

Offline WebView app; the whole editor is `app/src/main/assets/index.html`. No network permission.

## Build the APK
**Android Studio:** File ▸ Open this folder ▸ Build ▸ Build APK(s).
**Command line** (JDK 17, Android SDK, Gradle 8.7+): `gradle assembleRelease`
→ `app/build/outputs/apk/release/app-release.apk` (debug-signed, installable).
**No tooling:** push this folder to a GitHub repo; the included workflow builds the APK (Actions ▸ Build APK ▸ artifact).

To update the editor, replace `assets/index.html`.
