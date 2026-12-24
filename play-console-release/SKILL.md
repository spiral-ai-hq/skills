---
name: play-console-release
description: Ships Android app bundles to Google Play with Play App Signing, an upload key, Gradle signing config, testing tracks (internal, closed, open, production), staged rollouts, promotion between tracks and per-language release notes, automated with Gradle Play Publisher or fastlane supply and a Google Cloud service account. Use when the user asks to publish an AAB, set up Play Console uploads from CI, configure signing or an upload keystore, run a staged rollout, halt or promote a release, or fix Play upload errors such as version code conflicts.
---

# Play Console releases

Get a signed Android App Bundle onto the right Play track, with release notes and a controlled rollout, from a script or CI.

## When to use

- First time setup of upload signing and API access for automated uploads.
- Uploading to internal, closed, open or production tracks.
- Staged rollouts, halting a rollout, and promoting a build between tracks.

## When not to use

- Store listing design and screenshots.
- Policy disputes or account suspensions; point the user to Play Console Help and the policy center.

## Before you start

- Confirm the user has the right Play Console permissions for the app and can create a service account in Google Cloud.
- Ask for the package name, the current highest versionCode on Play, and the target track.
- Requirements change (target API level, testing requirements for new personal accounts before production access, API access setup). Check Play Console Help for the current rules before promising a timeline.
- Never commit keystores, passwords or service account JSON. Keep them in CI secrets.

## Workflow

1. Signing. New apps use Play App Signing: Google holds the app signing key, the developer signs uploads with an upload key. Create one:

```bash
keytool -genkeypair -v -keystore upload.jks -keyalg RSA -keysize 2048 \
  -validity 10000 -alias upload
```

   Back it up somewhere safe. If it is lost, the account owner can request an upload key reset in Play Console.
2. Gradle signing from environment variables (Kotlin DSL):

```kotlin
android {
    signingConfigs {
        create("release") {
            storeFile = file(System.getenv("UPLOAD_KEYSTORE") ?: "upload.jks")
            storePassword = System.getenv("UPLOAD_STORE_PASSWORD")
            keyAlias = "upload"
            keyPassword = System.getenv("UPLOAD_KEY_PASSWORD")
        }
    }
    buildTypes { getByName("release") { signingConfig = signingConfigs.getByName("release") } }
}
```

3. Build the bundle: `./gradlew bundleRelease`. Output: `app/build/outputs/bundle/release/app-release.aab`. Increase `versionCode` for every upload; Play rejects a code it has seen.
4. API access. Create a service account in Google Cloud, enable the Google Play Android Developer API, download its JSON key, and invite the service account email in Play Console Users and permissions with release rights for the app. Follow the current Play Console Help steps, since the setup screens have changed.
5. Option A, Gradle Play Publisher (plugin id `com.github.triplet.play`):

```kotlin
play {
    serviceAccountCredentials.set(file(System.getenv("PLAY_JSON") ?: "play.json"))
    track.set("internal")
    defaultToAppBundles.set(true)
}
```

   Release notes go in `src/main/play/release-notes/<language>/default.txt` (for example `en-US`). Upload with `./gradlew publishReleaseBundle`. Promote and stage with the promote task; check the plugin README for task names and options in the version you install (`./gradlew tasks --group publishing` lists them).
6. Option B, fastlane supply:

```ruby
lane :internal do
  gradle(task: "bundle", build_type: "Release")
  upload_to_play_store(track: "internal", json_key: ENV["PLAY_JSON"],
                       package_name: "com.example.app")
end

lane :production_10 do
  upload_to_play_store(track: "internal", track_promote_to: "production",
                       rollout: "0.1", skip_upload_aab: true,
                       json_key: ENV["PLAY_JSON"], package_name: "com.example.app")
end
```

   Release notes go in `fastlane/metadata/android/<language>/changelogs/<versionCode>.txt`. Run `fastlane supply init` once to pull existing metadata. Check `fastlane action upload_to_play_store` for current options.
7. Staged rollout. Start production at a small fraction, watch Android vitals and crash reports, then raise the fraction. A halted rollout stops new installs; users who already updated keep the build. Fix forward with a higher versionCode.

## Checks / Common mistakes

- versionCode not increased, or a higher code already used on another track.
- Uploading an APK where the app requires bundles.
- Wrong keystore: an upload signed with a key that is not the registered upload key is rejected.
- Release notes over the length limit, or missing for a language the listing uses.
- Mapping file not uploaded, so crash stacks are obfuscated. Both tools can upload it; R8 writes `mapping.txt`.
- Service account lacks permission for this app, giving 403 errors.
- New releases can go through review; do not promise a live time.

## Output

- The signing and upload config, the commands or lanes, and where secrets live.
- The track, versionCode, rollout fraction and release notes used, plus what to watch before raising the rollout.
