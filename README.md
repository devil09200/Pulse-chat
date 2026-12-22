# PulseChat (Android)

PulseChat is a real-time Android messaging, status updates, communities, and WebRTC voice/video calling application built with **Kotlin**, **Jetpack Compose**, **Material Design 3**, **Firebase**, and **WebRTC**.

- **Application ID:** `com.aistudio.pulsechat.vrmqtz`
- **Namespace:** `com.example`
- **Min SDK / Compile & Target SDK:** `24` / `36` (`Java 11` bytecode, Kotlin `2.2.10`, AGP `9.1.1`, Gradle `9.3.1`)

---

## Features

- **Authentication:** Google Sign-In via Jetpack `CredentialManager` + Firebase Authentication (`GoogleAuthHelper.kt`, `LoginScreen.kt`).
- **Real-Time Messaging:** 1-on-1 private chats, group chats, reply quotes, read receipts, pin/mute/delete, compressed JPEG photo attachments, and AAC (`.m4a`) voice notes (`PulseChatRepository.kt`, `ChatScreen.kt`, `MediaUtils.kt`).
- **Contacts Integration:** Runtime `READ_CONTACTS` permission, `ContactsContract` device contact lookup, normalized SHA-256 `phone_directory` registration checks, search, refresh, and SMS/share invites (`ContactsHelper.kt`, `ContactsScreen.kt`).
- **Status / Updates:** Photo, video, and rich styled text status updates with drawing/crop/text overlay editor, ExoPlayer media playback, 24-hour expiration, privacy controls (`everyone`, `contacts`, `contacts_except`, `only_share_with`, `private`), viewer tracking, and Firebase Storage uploads (`ui/status/*`).
- **Communities:** Create communities, broadcast announcements, and link topic group chats (`CommunitiesScreen.kt`).
- **WebRTC Voice & Video Calling:** Real-time peer-to-peer calling using `stream-webrtc-android`, Google STUN servers + optional configurable TURN servers, ICE restart recovery, mic mute, speaker routing, front/back camera flip, and full-screen remote + floating local video (`calling/WebRTCClient.kt`, `CallSignaling.kt`, `CallActivity.kt`).
- **Incoming Call Notifications:** Firebase Cloud Messaging (`CallNotificationService.kt`) paired with the `notifyIncomingCall` Firebase Cloud Function (`functions/index.js`) for background incoming call alerts with Accept/Decline actions (`IncomingCallActivity.kt`, `CallActionReceiver.kt`).

---

## Project Structure

```text
.
├── app/
│   ├── build.gradle.kts                 # Android app build, signing & Secrets plugin config
│   ├── google-services.json             # Firebase Android client config (replace for your own project)
│   ├── proguard-rules.pro               # R8/ProGuard keep rules (Firestore models, WebRTC, CredentialManager)
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml      # Permissions, activities, FileProvider, FCM service
│       │   ├── java/com/example/
│       │   │   ├── MainActivity.kt
│       │   │   ├── auth/                # CredentialManager Google Sign-In helpers
│       │   │   ├── calling/             # WebRTCClient, CallSignaling, CallActivity, IncomingCallActivity, FCM service
│       │   │   ├── data/                # Models, error mapper, PulseChatRepository
│       │   │   ├── ui/                  # Compose screens, components, theme, ViewModel, XML status suite
│       │   │   └── util/                # ContactsHelper, MediaUtils (image compression, voice recorder/player)
│       │   └── res/                     # Adaptive launcher icons, drawables, fonts, XML layouts, themes, strings
│       └── test/                        # Robolectric + Firebase emulator security rules & unit tests
├── functions/
│   ├── index.js                         # Cloud Function (`notifyIncomingCall`) using FCM HTTP v1
│   └── package.json                     # Node 20 Cloud Functions dependencies
├── gradle/
│   ├── libs.versions.toml               # Centralized Gradle version catalog
│   └── wrapper/gradle-wrapper.properties
├── .vscode/
│   ├── extensions.json                  # Recommended VS Code extensions
│   └── tasks.json                       # VS Code build/install/test tasks
├── .env.example                         # Optional TURN relay placeholder variables
├── build.gradle.kts                     # Top-level Gradle plugin declarations
├── settings.gradle.kts                  # Gradle repositories & rootProject.name ("PulseChat")
├── firebase.json                        # Firestore rules, functions & local emulator configuration
├── firebase-blueprint.json              # Firestore schema documentation
├── firestore.rules                      # Participant-isolated Firestore security rules
├── firestore.test.js                    # Node.js Firestore security rules test suite
└── storage.rules                        # Firebase Storage security rules for status media
```

---

## Windows + VS Code Setup

### 1. Prerequisites on Windows
1. **JDK 17 or JDK 21** (required to run Gradle `9.3.1` / Android Gradle Plugin `9.1.1`; check with `java -version`).
   - Install e.g. Eclipse Temurin JDK 17/21 and set `JAVA_HOME`.
2. **Android SDK** (via Android Studio or Android Command-Line Tools):
   - Install **Android SDK Platform 36**, **Android SDK Build-Tools 36.x**, and **Platform-Tools (`adb`)**.
   - Set `ANDROID_HOME` (for example `C:\Users\<YourUser>\AppData\Local\Android\Sdk`) and add `%ANDROID_HOME%\platform-tools` to your Windows `PATH`.
3. **Gradle 9.3.1** (or Android Studio's Gradle):
   - Install Gradle on Windows (e.g. `winget install Gradle.Gradle` or `choco install gradle`), **or** generate the Gradle Wrapper (`gradlew.bat`) once from the project root:
     ```powershell
     gradle wrapper
     ```
4. **Visual Studio Code**:
   - Open the extracted project folder in VS Code (`File -> Open Folder...`).
   - Install the recommended extensions prompted by `.vscode/extensions.json` (Kotlin, Gradle for Java, Java Extension Pack).

### 2. Local Environment Files (Do Not Commit Secrets)
1. **Android SDK Path (`local.properties`)**:
   Create `local.properties` in the project root (already gitignored):
   ```properties
   sdk.dir=C\:\\Users\\<YourUser>\\AppData\\Local\\Android\\Sdk
   ```
2. **Environment File (`.env`)**:
   Copy `.env.example` to `.env` in the project root (required by the Secrets Gradle Plugin):
   ```powershell
   Copy-Item .env.example .env
   ```
   - Leave the `TURN_SERVER_*_OPTIONAL` values as-is to use Google STUN servers only.
   - To enable a TURN relay for strict carrier/NAT networks, replace the placeholders in `.env` (never commit `.env`).
3. **Debug Keystore (`debug.keystore`)**:
   If `debug.keystore` is not already in the project root after exporting, generate the standard debug keystore for `debugConfig` signing:
   ```powershell
   keytool -genkeypair -v -keystore debug.keystore -storepass android -alias androiddebugkey -keypass android -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=Android Debug,O=Android,C=US"
   ```

---

## Building a Debug APK on Windows

Using PowerShell / Command Prompt / VS Code Terminal in the project root:

```powershell
# If using globally installed Gradle:
gradle :app:assembleDebug

# Or if you generated the Gradle wrapper (`gradle wrapper`):
.\gradlew.bat :app:assembleDebug
```

- **Debug APK Output Path:**
  `app\build\outputs\apk\debug\app-debug.apk`

- **Install to a connected Android device (USB debugging enabled):**
  ```powershell
  adb install -r app\build\outputs\apk\debug\app-debug.apk
  ```

You can also press **`Ctrl+Shift+B`** in VS Code (via `.vscode/tasks.json`) to run **Android: Build Debug APK**.

---

## Building a Signed Release APK

`app/build.gradle.kts` reads release keystore settings from environment variables (or `my-upload-key.jks` at the project root) with key alias `upload`:

```powershell
$env:KEYSTORE_PATH="C:\path\to\my-upload-key.jks"
$env:STORE_PASSWORD="your-store-password"
$env:KEY_PASSWORD="your-key-password"
gradle :app:assembleRelease
```

- **Release APK Output Path:**
  `app\build\outputs\apk\release\app-release.apk`

Never commit `.jks` files or keystore passwords to source control.

---

## Firebase Configuration & Deployment

If you connect your own Firebase project instead of the default project config:
1. **Create / Select a Firebase Project** in the [Firebase Console](https://console.firebase.google.com/).
2. **Register Android App** with package name `com.aistudio.pulsechat.vrmqtz` and add your SHA-1 / SHA-256 fingerprints (`keytool -list -v -keystore debug.keystore -alias androiddebugkey -storepass android`) so Google Sign-In works.
3. Download `google-services.json` into `app/google-services.json`.
4. **Authentication:** Enable **Google** sign-in provider.
5. **Cloud Firestore:** Ensure the named database configured in `app/src/main/res/values/firebase_applet_config.xml` (`firestore_database_id`) and `firebase.json` matches your project, then deploy rules:
   ```powershell
   firebase deploy --only firestore:rules
   ```
6. **Firebase Storage:** Enable Storage and deploy `storage.rules`:
   ```powershell
   firebase deploy --only storage
   ```
7. **Firebase Cloud Messaging & Cloud Functions (Blaze plan required):**
   Enable **Firebase Cloud Messaging API (V1)** in Google Cloud Console, update `DATABASE_ID` in `functions/index.js` if using a new database ID, and deploy:
   ```powershell
   cd functions
   npm install
   cd ..
   firebase deploy --only functions
   ```

---

## Running Security Rules & Unit Tests

Start the Firebase Auth & Firestore emulators (`127.0.0.1:8085` and `127.0.0.1:9099`), then run:

```powershell
# Tier 1: Node.js Firestore security rules tests
node --test firestore.test.js

# Tier 2: Android Robolectric & Kotlin Firestore rule tests
gradle :app:testDebugUnitTest
```
