NIGHT TIDE - Android project
============================
OPTION A - Android Studio (easiest)
  1. Install Android Studio, File > Open > select this folder, wait for Gradle sync.
  2. Build > Build Bundle(s) / APK(s) > Build APK(s).
  3. The APK is in app/build/outputs/apk/debug/app-debug.apk  -> copy to the phone and install
     (allow "install unknown apps").

OPTION B - no install, build in the cloud (GitHub, free)
  1. Create a GitHub repo and upload everything in this folder (keep the .github folder).
  2. Open the Actions tab > "Build APK" > run it (it also runs on every push).
  3. Download the "NightTide-apk" artifact -> unzip -> app-debug.apk.

OFFLINE PLAY (optional): the game needs three.js r128. Put a copy of three.min.js (r128) in
app/src/main/assets/www/ next to index.html. Without it, the game downloads three.js from a CDN on
start-up, so the first run needs internet.

Back button = pause menu. Screen is locked to landscape.
