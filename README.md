# Purvottar 3D - Android project (Kotlin + WebView)

The full game is in `app/src/main/assets/purvottar-3d.html` (unchanged copy of the original file).
`MainActivity.kt` loads it through WebViewAssetLoader at
`https://appassets.androidplatform.net/assets/purvottar-3d.html` and refuses every other host,
so the game never needs the internet. Landscape, full-screen, hardware-accelerated WebGL.

## Build the APK - choose ONE way

### A) No PC needed: GitHub (phone browser works)
1. Create a free GitHub account, make a new repository, and upload ALL files from this folder
   (keep the `.github/workflows/build-apk.yml` path exactly).
2. Open the repository -> Actions tab -> "Build debug APK" -> Run workflow.
3. After ~5 minutes open the finished run -> Artifacts -> `purvottar-3d-debug-apk` -> download and unzip.
   Inside is `app-debug.apk`.

### B) Android Studio (PC)
1. Install Android Studio (Koala or newer). File -> Open -> select this folder. Wait for Gradle sync.
2. Build -> Build Bundle(s) / APK(s) -> Build APK(s).
3. APK: `app/build/outputs/apk/debug/app-debug.apk`

### C) Command line (PC with JDK 17, Android SDK and Gradle 8.7)
    gradle assembleDebug
APK: `app/build/outputs/apk/debug/app-debug.apk`

## Install on the phone
1. Copy `app-debug.apk` to the phone (WhatsApp/Drive/USB), or download it directly on the phone.
2. Tap the file. If asked, allow "Install unknown apps" for that app (Files / Chrome / WhatsApp).
3. Tap Install, then Open "Purvottar 3D". Needs Android 8.0 or newer.
4. Tap the screen once to enable sound. Left side = joystick, right side = camera.
