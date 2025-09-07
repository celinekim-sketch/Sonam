
# uniquest — Build & Release Guide

This project is a **Flutter** mobile app with Android and iOS targets.
Detected:
- `pubspec.yaml` → version **1.0.0+1**, Dart SDK **>=3.2.0 <4.0.0**
- Android appId: **com.inlight.uniquest**
- iOS bundle id: **com.inlight.uniquest**
- Firebase config present: `android/app/google-services.json`, `ios/Runner/GoogleService-Info.plist`
- Uses: Firebase (Auth/Analytics/Messaging/DynamicLinks), Google Maps, Kakao, Naver, Apple Sign-In, MobX, Retrofit/Dio, Local Notifications, etc.

> ⚠️ Signing keys are **not** included in the repo. You can still make debug builds immediately; for release builds, follow the signing steps below.

---

## 0) Prerequisites

- **Flutter SDK (stable)** installed and on PATH (`flutter --version`).
- Java 17 (Temurin/Adoptium), Android SDK & NDK via Android Studio.
- Xcode (for iOS) + CocoaPods (`sudo gem install cocoapods`).
- Play Console & App Store Connect accounts (for distribution).

**Clone & bootstrap**

```bash
# In project root
flutter clean
flutter pub get

# (iOS) Install pods
cd ios && pod install --repo-update && cd ..
```

---

## 1) Android Builds

### 1.1 Debug APK (no signing)

```bash
cd android
./gradlew assembleDebug
# Artifact: android/app/build/outputs/apk/debug/app-debug.apk
```

### 1.2 Release AAB (Play Console upload)

Create a signing keystore (if you don’t already have one):

```bash
keytool -genkeypair -v -keystore ~/uniquest.keystore -alias uniquest \
 -keyalg RSA -keysize 2048 -validity 10000
```

Place the keystore path & passwords in `~/.gradle/gradle.properties` (preferred) or `android/gradle.properties`:

```
UNIQUEST_STORE_FILE=/Users/you/uniquest.keystore
UNIQUEST_STORE_PASSWORD=***
UNIQUEST_KEY_ALIAS=uniquest
UNIQUEST_KEY_PASSWORD=***
```

Wire it in `android/app/build.gradle` (release block already present in most templates):

```gradle
android {{
    ...
    signingConfigs {{
        release {{
            storeFile file(System.getenv("UNIQUEST_STORE_FILE") ?: project.findProperty("UNIQUEST_STORE_FILE"))
            storePassword System.getenv("UNIQUEST_STORE_PASSWORD") ?: project.findProperty("UNIQUEST_STORE_PASSWORD")
            keyAlias System.getenv("UNIQUEST_KEY_ALIAS") ?: project.findProperty("UNIQUEST_KEY_ALIAS")
            keyPassword System.getenv("UNIQUEST_KEY_PASSWORD") ?: project.findProperty("UNIQUEST_KEY_PASSWORD")
        }}
    }}
    buildTypes {{
        release {{
            minifyEnabled true
            shrinkResources true
            signingConfig signingConfigs.release
        }}
    }}
}}
```

Build the AAB:

```bash
cd android
./gradlew bundleRelease
# Artifact: android/app/build/outputs/bundle/release/app-release.aab
```

Upload `app-release.aab` to **Google Play Console**.

---

## 2) iOS Builds

### 2.1 Debug run (simulator or device)

```bash
flutter run -d ios
```

If CocoaPods complains, run `cd ios && pod repo update && pod install && cd ..`.

### 2.2 Archive for TestFlight / App Store

You need:
- An Apple Developer account.
- An iOS **App ID** matching `com.inlight.uniquest`.
- Certificates & Provisioning Profiles (or use **Fastlane Match**).

Using Xcode GUI:
1. Open `ios/Runner.xcworkspace` in Xcode.
2. Set the **Signing & Capabilities** team and bundle id.
3. Product → **Archive**, then Distribute → App Store / TestFlight.

Using CLI + Fastlane (recommended once signing is set up):

```bash
gem install fastlane
cd ios
fastlane init   # choose automatic screenshots: No
# Configure Fastfile lanes, then:
fastlane build  # or fastlane beta / fastlane release
```

> **APNs**: Since the app uses `firebase_messaging`/notifications, configure an **APNs Auth Key (.p8)** in Firebase → Project Settings → iOS app → Cloud Messaging.

---

## 3) Environment & API Keys

Create a `.env` (or use Flutter flavors) for provider keys (Kakao, Naver, Google Maps, etc.). Confirm these are not hardcoded.

- **Android**: add your Maps API key to `android/app/src/main/AndroidManifest.xml` as a `<meta-data android:name="com.google.android.geo.API_KEY" ...>`.
- **iOS**: add the same in `AppDelegate`/`Info.plist` per `google_maps_flutter` docs.

Firebase files already exist:
- `android/app/google-services.json`
- `ios/Runner/GoogleService-Info.plist`

---

## 4) GitHub Actions (CI) — Android AAB

Add the workflow at `.github/workflows/build-android.yml` and set repository **Secrets**:
- `UNIQUEST_STORE_FILE_BASE64` (base64 of your keystore)
- `UNIQUEST_STORE_PASSWORD`
- `UNIQUEST_KEY_ALIAS`
- `UNIQUEST_KEY_PASSWORD`

The workflow will reconstruct the keystore and build `app-release.aab`. Artifacts will be downloadable from the Actions run.

---

## 5) GitHub Actions (CI) — iOS (Archive)

iOS signing is stricter. You can still archive without distribution using automatic signing on a macOS runner. For TestFlight, add secrets for App Store Connect API (Issuer ID, Key ID, Private Key `.p8`) and use Fastlane `deliver`/`pilot`.

---

## 6) Common Pitfalls & Fixes

- **Android “Unable to load class ‘com.android.build.api.variant.AndroidComponentsExtension’”** → Use Android Gradle Plugin 8.x and Gradle 8.x. Update via `android/gradle/` files.
- **iOS “No profiles for ‘com.inlight.uniquest’”** → Ensure correct team & bundle id; regenerate provisioning profiles.
- **Map SDK on iOS shows blank** → Add API key in `AppDelegate` as per `google_maps_flutter` docs.
- **Kakao/Naver login redirect issues** → Register correct URL schemes in iOS `Info.plist` and Android `AndroidManifest.xml` per respective SDK guides.

---

## 7) Next Steps

1. Decide which platform to ship first (Android usually faster).
2. Provide keystore (Android) and Apple signing (iOS).
3. I can tailor Fastlane lanes for beta/release once you confirm store accounts.
