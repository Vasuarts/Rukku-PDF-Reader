# Rushika PDF Reader (Android)

A small offline PDF reader and opener.

- Pick PDFs from your phone, keep them in a searchable list, read with scroll and zoom.
- Appears in Android's **Open with** menu for PDFs (Files, WhatsApp, Gmail, etc.).
- PDF.js is bundled, so it works with no internet. Lists every PDF in shared storage (needs file access permission).

Package: `com.rushika.pdfreader` · Android 8.0+ (API 26) · no third-party libraries.

## Get the APK

### Option A: Android Studio
1. Install Android Studio and choose **Open** on this folder.
2. Wait for the Gradle sync, then **Build > Build APK(s)**.
3. The file is `app/build/outputs/apk/debug/app-debug.apk`. Copy it to your phone and tap it to install (allow "Install unknown apps" when asked).

### Option B: Command line
Needs JDK 17 and the Android SDK (set `ANDROID_HOME`).

    ./gradlew assembleDebug

### Option C: GitHub (no local tools)
1. Create a new GitHub repository and upload everything in this folder, including the hidden `.github` folder.
2. Open the **Actions** tab, run **Build APK**, then download the `Rushika-PDF-Reader-apk` artifact from the finished run.
3. Unzip it and install `app-debug.apk` on your phone.

## Where things are
- `app/src/main/assets/index.html`: the whole reader UI
- `app/src/main/java/com/rushika/pdfreader/MainActivity.java`: WebView shell, file picker, "Open with" support
