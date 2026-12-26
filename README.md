# BetterPhoneLink-Linux

Standalone Linux-on-Android APK (`com.ccrstech.linuxondroid`) downloaded and installed on demand by [BetterPhoneLink](https://github.com/ios7jbpro/BetterPhoneLink).

Separating the Linux container runtime, proot/VirGL/GPU assets, and companion tooling into this repository keeps the main BetterPhoneLink installer small while delivering the full Linux environment when requested from the desktop app.

## Building

Requires JDK 17 and the Android SDK (`ANDROID_HOME`).

```bash
# Build the debug APK (app/build/outputs/apk/debug/app-debug.apk)
./gradlew :app:assembleDebug

# Run Robolectric unit tests
./gradlew :app:testDebugUnitTest
```

## Releases

GitHub Releases on this repository publish `BetterPhoneLink-Linux.apk`, which BetterPhoneLink fetches automatically when installing or updating the Linux environment on a connected Android device.
