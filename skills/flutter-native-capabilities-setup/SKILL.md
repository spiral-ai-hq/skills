---
name: flutter-native-capabilities-setup
description: Sets up the iOS and Android native project files that Flutter push notifications, background work and permissions need - detects plugins such as firebase_messaging, flutter_local_notifications, workmanager, permission_handler and geolocator, applies Info.plist usage strings, capabilities, entitlements, AppDelegate, AndroidManifest permissions, services, receivers and channels, checks SDK levels and runtime permission flow, and gives a device test plan. Use when the user says "set up push notifications in Flutter", "add location permission", "background tasks in Flutter" or "my Flutter notifications don't work on iOS/Android".
---

# Flutter native capabilities setup

Use this when a Flutter plugin needs native configuration in `ios/` and `android/`.

## 1. Detect plugins and versions

Read `pubspec.yaml` and `pubspec.lock` for: `firebase_messaging`, `firebase_core`, `flutter_local_notifications`, `workmanager`, `permission_handler`, `geolocator`, `background_fetch`, `camera`, `image_picker`. Note each version. Then open each plugin's README on pub.dev **for that version**: native setup steps change between majors, and the README is the source of truth. Also read `ios/Podfile` (`platform :ios`), `ios/Runner/Info.plist`, `ios/Runner/AppDelegate.swift`, `android/app/build.gradle(.kts)` (`minSdk`, `targetSdk`, `compileSdk`), `android/app/src/main/AndroidManifest.xml`.

## 2. iOS

**Info.plist usage strings** (app is rejected or crashes without them when the API is used). Each needs a user-facing reason:

| Need | Keys |
|---|---|
| Location in use | `NSLocationWhenInUseUsageDescription` |
| Location always | also `NSLocationAlwaysAndWhenInUseUsageDescription` |
| Camera / photos / mic | `NSCameraUsageDescription`, `NSPhotoLibraryUsageDescription`, `NSMicrophoneUsageDescription` |
| Contacts, calendar, Bluetooth | `NSContactsUsageDescription`, `NSCalendarsUsageDescription` (iOS 17: `NSCalendarsFullAccessUsageDescription`), `NSBluetoothAlwaysUsageDescription` |

**permission_handler on iOS**: permissions are compiled out unless enabled with preprocessor macros in the `Podfile` `post_install` block (e.g. `'PERMISSION_LOCATION=1'`, `'PERMISSION_NOTIFICATIONS=1'`), per its README.

**Capabilities and entitlements** (Xcode → Runner target → Signing & Capabilities; writes `Runner.entitlements`):
- Push: "Push Notifications" (`aps-environment`) and "Background Modes" → "Remote notifications" (`UIBackgroundModes` contains `remote-notification`). An APNs auth key must be uploaded to Firebase for FCM; ask the user to do this in the Firebase console.
- Background location: Background Modes → "Location updates" (`location`).
- Background fetch / processing (workmanager): `fetch` and/or `processing` in `UIBackgroundModes`, and `BGTaskSchedulerPermittedIdentifiers` listing task ids, plus registration in `AppDelegate` as the workmanager README for your version shows.

**AppDelegate**: flutter_local_notifications needs `UNUserNotificationCenter.current().delegate = self as UNUserNotificationCenterDelegate` (as its README shows) so foreground notifications display.

## 3. Android

**Manifest permissions** (`android/app/src/main/AndroidManifest.xml`):

| Need | Permission |
|---|---|
| Notifications (Android 13 / API 33+) | `android.permission.POST_NOTIFICATIONS` (runtime) |
| Exact alarms for scheduled notifications | `SCHEDULE_EXACT_ALARM` or `USE_EXACT_ALARM` (policy-restricted; only if needed) |
| Reschedule after reboot | `RECEIVE_BOOT_COMPLETED` |
| Location | `ACCESS_COARSE_LOCATION`, `ACCESS_FINE_LOCATION`; background: `ACCESS_BACKGROUND_LOCATION` (API 29+, requested separately after foreground) |
| Foreground service | `FOREGROUND_SERVICE` plus the type permission (API 34+: e.g. `FOREGROUND_SERVICE_LOCATION`) and `android:foregroundServiceType` on the `<service>` |

**Receivers and services**: flutter_local_notifications scheduled notifications need its `ScheduledNotificationReceiver` and `ScheduledNotificationBootReceiver` `<receiver>` entries as its README lists. firebase_messaging merges its own service; add the default channel meta-data `com.google.firebase.messaging.default_notification_channel_id` if you use a custom channel.

**Notification channels** (API 26+): create channels in Dart at startup with `AndroidFlutterLocalNotificationsPlugin.createNotificationChannel(...)` (id, name, importance) before showing notifications.

**SDK levels**: check `minSdk` against each plugin's minimum and `targetSdk` against current Google Play requirements; raising `targetSdk` changes behaviors (e.g. API 33 notification permission, API 34 foreground service types). `compileSdk` must be at least what plugins require.

## 4. Runtime permission flow in the UI

- Request at the moment of need with an explanation first (not all at app launch).
- Notifications: `FirebaseMessaging.instance.requestPermission()` or `Permission.notification.request()`.
- Handle every result: granted, denied (explain and offer retry), permanently denied / restricted (`openAppSettings()`), iOS provisional authorization.
- Location: request "when in use" first; ask for "always"/background only for a feature that needs it, after foreground is granted.

## 5. Secrets and signing

Never commit or change signing keys (`key.properties`, `*.jks`, `*.keystore`, provisioning profiles), `GoogleService-Info.plist` or `google-services.json` without asking the user first. If they are missing, tell the user which file is needed and that `flutterfire configure` (FlutterFire CLI) generates the Firebase ones.

## 6. Verify

- `flutter build ios --no-codesign` and `flutter build apk --debug` succeed.
- `cd ios && pod install` succeeds after Podfile changes.
- Push, background and notification behavior must be tested on real devices (iOS simulators have limited push support; background tasks do not run on schedule in simulators).

## Output

```
Plugins: <name version>...
## iOS
| File | Change | Why (plugin) |
|---|---|---|
## Android
| File | Change | Why (plugin) |
|---|---|---|
SDK check: minSdk <n> (required <n>), targetSdk <n>
Needs user action: <APNs key upload, Firebase config files, signing>
## Device test plan
| # | Platform | Steps | Expected |
|---|---|---|---|
| 1 | iOS device | fresh install → trigger permission → deny → open settings | denial handled, settings link works |
| 2 | Android 13+ | send FCM message with app in background, killed, foreground | notification shown in each state |
```
