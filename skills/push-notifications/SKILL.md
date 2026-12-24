---
name: push-notifications
description: Sets up push notifications for an app on iOS and Android together. Covers creating an APNs auth key (.p8), Firebase Cloud Messaging (FCM) with the HTTP v1 API, device token registration, permission prompts (iOS authorization and the Android 13 POST_NOTIFICATIONS permission), Android notification channels, payload design for alert and data messages, and testing on the iOS Simulator, devices and the Firebase console. Use when someone asks to add push notifications, configure APNs or FCM, send a test push, debug tokens that receive nothing, or design notification payloads for a mobile app.
---

# Push Notifications (iOS and Android)

Sets up and tests push delivery on both platforms from one backend: APNs for iOS, FCM for Android (and optionally for iOS through FCM).

## When to use / When not to use

- Use for: first-time setup, moving from the legacy FCM API to HTTP v1, permission prompt design, payload design, "pushes do not arrive" debugging.
- Not for: web push in browsers (different protocol, VAPID keys), SMS, or in-app messaging that needs no push.

## Before you start

Ask for or check:
- App framework: native Swift/Kotlin, React Native, Flutter, Expo, or other. Cross-platform libraries have their own setup steps; read that library's current docs before writing code.
- Apple Developer account access (to create a key) and the app's bundle ID.
- A Firebase project with the Android app registered (package name) and its `google-services.json`. For iOS through FCM, also `GoogleService-Info.plist`.
- Who sends pushes: your own server, a vendor, or a serverless function.
- Never ask the user to paste the .p8 key or service account JSON into chat. They go into a secret store.

## Workflow

1. **APNs key (iOS).** In the Apple Developer portal, Certificates, Identifiers and Profiles, create a key with "Apple Push Notifications service (APNs)" enabled. Record the Key ID and Team ID. The .p8 file downloads once; store it as a secret. One key works for all apps on the team, sandbox and production.
2. **Enable the capability.** In Xcode, add the Push Notifications capability. Add Background Modes, Remote notifications only if you send silent (`content-available`) pushes.
3. **FCM (Android).** Add the Firebase Messaging SDK. Use the HTTP v1 API to send; the legacy server-key API is shut down. Create a service account with permission to send messages and use its credentials to get OAuth 2.0 access tokens (the Firebase Admin SDK does this for you).
4. **iOS through FCM (optional).** Upload the APNs .p8 key, Key ID and Team ID in Firebase project settings, Cloud Messaging. Then one FCM send reaches both platforms.
5. **Ask for permission at the right moment.** Ask after the user sees why notifications help, not at first launch.
   - iOS: `UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .sound, .badge])`, then `UIApplication.shared.registerForRemoteNotifications()`.
   - Android 13 (API 33) and up: declare `<uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>` and request it at runtime. Below 13 it is granted by default.
   - Consider provisional authorization on iOS (`.provisional`) to deliver quietly without a prompt.
6. **Create Android channels.** On Android 8 (API 26) and up, every notification needs a channel. Create channels at startup with clear names ("Order updates", "Marketing"). Users control each channel.
7. **Register tokens.** Send the APNs device token or FCM registration token to your backend with user ID, platform, app version and environment (sandbox or production). Tokens change: handle refresh callbacks (`onNewToken` on Android, the FCM token refresh delegate or `didRegisterForRemoteNotificationsWithDeviceToken` on iOS) and update the record.
8. **Design payloads.**
   - APNs JSON: `{"aps": {"alert": {"title": "...", "body": "..."}, "sound": "default", "badge": 1}, "order_id": "123"}`. Headers: `apns-topic` (bundle ID), `apns-push-type` (`alert` or `background`), `apns-priority` (10 immediate, 5 for background). Hosts: `api.sandbox.push.apple.com` for development builds, `api.push.apple.com` for TestFlight and App Store.
   - FCM HTTP v1: `POST https://fcm.googleapis.com/v1/projects/PROJECT_ID/messages:send` with body `{"message": {"token": "...", "notification": {"title": "...", "body": "..."}, "data": {"order_id": "123"}, "android": {"notification": {"channel_id": "orders"}}, "apns": {"payload": {"aps": {"sound": "default"}}}}}`.
   - `data` values in FCM must be strings.
   - Keep personal data out of payloads; send an ID and fetch details in the app.
9. **Handle taps and foreground.** Route taps to the right screen using the data keys. On iOS, implement `userNotificationCenter(_:willPresent:withCompletionHandler:)` to show pushes while the app is open. On Android, `notification` messages in the foreground go to `onMessageReceived`, not the tray.
10. **Clean up tokens.** Delete tokens when APNs returns 410 (`Unregistered`) or FCM returns `UNREGISTERED` / 404.

## Testing

- iOS Simulator: save a payload with a `"Simulator Target Bundle"` key, or run `xcrun simctl push booted com.example.app payload.apns`.
- Real iOS device: send to the sandbox host from a debug build. A token from a debug build fails on the production host and the reverse (`BadDeviceToken`).
- Android: Firebase console, Messaging, "Send test message" to a registration token.
- From the server: send one message to a single token and log the full response before any bulk send.
- Test each app state: foreground, background, killed, and permission denied.

## Checks / Common mistakes

- Sandbox vs production host mismatch is the most common iOS failure.
- Set `apns-push-type` on every APNs request and make it match the payload (`background` with `content-available` only); Apple requires it on some platforms and may delay or drop mismatched pushes.
- Silent pushes are throttled and are not guaranteed; never use them for anything that must arrive.
- Android notifications without a valid channel do not show on API 26 and up.
- Battery savers on some Android brands delay or block delivery; test on more than one device.
- Service account JSON or .p8 committed to the repo: rotate it.
- Expired or rotated tokens stored forever inflate failure counts; prune on error codes.
- Check the current Apple "Sending notification requests to APNs" and Firebase "Send a message using FCM HTTP v1" docs for header and field changes.

## Output

Hand back:
- The setup steps done and the ones left for the user (portal and console clicks).
- Client code for permission, token registration and tap handling, per platform.
- A server send function with error handling and token cleanup.
- A test log showing a delivered push per platform and app state.
