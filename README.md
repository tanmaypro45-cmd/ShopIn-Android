# ShopIn Android WebView Project

This is a complete, production-ready, APK-ready Android Studio project generated for **ShopIn**.

- **Target Website**: [https://shop-in-dun.vercel.app/](https://shop-in-dun.vercel.app/)
- **Package Name**: `com.shopin.app`
- **Language**: Kotlin
- **Min SDK**: 21 (Android 5.0+)
- **Target SDK**: 34 (Android 14+)

---

## 🚀 How to Build & Generate APK in Android Studio

1. **Extract ZIP**: Extract this archive to a folder on your computer.
2. **Open Android Studio**:
   - Launch Android Studio (Hedgehog / Iguana / Jellyfish / Koala or newer).
   - Click **Open** and select the extracted folder `ShopIn_Android_Studio_Project`.
3. **Gradle Sync**:
   - Wait for Android Studio to automatically index files and finish the Gradle Sync.
   - If prompted, click **Trust Project**.
4. **Run on Device / Emulator**:
   - Connect your Android phone via USB (with USB Debugging enabled) or start an Android Virtual Device (AVD).
   - Press **Shift + F10** or click the green **Play** button in Android Studio.

---

## 📦 Building Signed Release APK or AAB for Google Play

### Command Line:
- **Debug APK**: `./gradlew assembleDebug` (Output in `app/build/outputs/apk/debug/`)
- **Release APK**: `./gradlew assembleRelease`

### Android Studio GUI:
1. Go to **Build** > **Generate Signed Bundle / APK...**
2. Choose **APK** or **Android App Bundle (AAB)**.
3. Select your keystore (or click **Create new...** to create one).
4. Select **release** build variant and finish.

---

## ✨ Features Included
- 📱 **Native Splash Screen** (2000ms transition)
- 🌐 **Internet Connection Permission** & Access State Listener
- 🔄 **Pull-to-Refresh** gesture support linked to WebView
- 🔙 **Smart Back Button Handling** with double-tap exit prompt
- 📤 **File Upload & Camera Capture** via WebView WebChromeClient
- 📥 **Download Manager** integration with system notifications
- 📶 **Offline Fallback Page** (`offline.html` & retry screen)
- 🔒 **Secure Cleartext Traffic** config for HTTP/HTTPS safety
