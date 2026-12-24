---
name: app-store-screenshots
description: Produces App Store and Google Play screenshots at the sizes each store currently requires, from iOS Simulator and Android emulator captures with a clean status bar, adds captions and device frames, and automates the set with fastlane snapshot, screengrab and frameit or with ImageMagick. Use when the user asks for app store screenshots, Play Store screenshots, store listing images, screenshot sizes for iPhone or iPad, a clean 9:41 status bar, captioned marketing screenshots, localized screenshot sets, or upload with fastlane deliver or supply.
---

# App Store and Google Play screenshots

Capture clean screenshots, size them for each store, add captions, and deliver a set ready to upload.

## When to use

- First listing or a refresh of store screenshots.
- Localized screenshot sets for many languages.
- Fixing rejected uploads because of wrong size or format.

## When not to use

- App preview videos (separate specs).
- Feature graphics and icons beyond noting they are needed.

## Before you start

- Read the current specs: Apple "Screenshot specifications" in App Store Connect Help, and Google "Add preview assets to showcase your app" in Play Console Help. Required device classes and pixel sizes change with new devices; do not rely on a remembered list.
- Ask which devices the app supports (iPhone, iPad, Mac, Apple Watch, Android phone, tablet, Wear OS, TV), the languages, the captions, and brand fonts and colors.
- Use demo accounts and fake data. Never show real customer names, emails or messages in screenshots.

## Workflow

1. Plan the set: 4 to 8 screens that tell one story, first screen showing the main value. Write one short caption per screen (a few words), and get approval before capturing.
2. Prepare data: seed a demo account or a debug build flag that loads fixture data, so every language and device shows the same state.
3. iOS capture. Boot a simulator for each required device class, then set a clean status bar and capture:

```bash
xcrun simctl boot "iPhone 16 Pro Max"
xcrun simctl status_bar booted override --time "9:41" \
  --batteryState charged --batteryLevel 100 --cellularBars 4 --wifiBars 3
xcrun simctl io booted screenshot home.png
xcrun simctl status_bar booted clear
```

   Use whichever simulator models match the required display sizes in Apple's current spec.
4. Android capture with demo mode for a clean status bar:

```bash
adb shell settings put global sysui_demo_allowed 1
adb shell am broadcast -a com.android.systemui.demo -e command enter
adb shell am broadcast -a com.android.systemui.demo -e command clock -e hhmm 0941
adb shell am broadcast -a com.android.systemui.demo -e command battery -e level 100 -e plugged false
adb shell am broadcast -a com.android.systemui.demo -e command notifications -e visible false
adb exec-out screencap -p > home.png
adb shell am broadcast -a com.android.systemui.demo -e command exit
```

5. Automate many screens and languages:
   - iOS: fastlane snapshot runs UI tests and captures with `snapshot("01Home")` calls; configure devices and languages in the `Snapfile`.
   - Android: fastlane screengrab runs instrumented tests that call `Screengrab.screenshot("01Home")`.
   - Frames and captions: fastlane frameit adds device frames and titles from a `Framefile.json` and `title.strings` per language.
   Check `fastlane action snapshot` and the fastlane docs for current options.
6. Captions without fastlane: compose with ImageMagick. Example canvas with a caption band above the capture:

```bash
magick -size 1290x2796 xc:"#0E1A2B" \
  \( home.png -resize 1100x \) -gravity south -geometry +0+80 -composite \
  -font Inter-Bold -pointsize 96 -fill white -gravity north \
  -annotate +0+180 "Plan your week in seconds" out/01-home.png
```

   Set the canvas size to the exact pixel size the store requires for that device class; the numbers above are an example only.
7. Export as PNG or JPEG without transparency (Apple rejects alpha in screenshots), in sRGB, named in display order.
8. Upload: App Store Connect or `fastlane deliver` (folders per language under `fastlane/screenshots`), Play Console or `fastlane supply` (images under `fastlane/metadata/android/<language>/images/phoneScreenshots`).

## Checks / Common mistakes

- Every image matches an accepted size exactly; check with `magick identify out/*.png`.
- No alpha channel; no status bar clutter (notifications, low battery, carrier names).
- Text inside safe margins and readable at thumbnail size.
- Captions fit in every language; German and Finnish run long. Check each locale.
- Screens show the real app UI. Both stores reject misleading screenshots; read the current store guidelines.
- No personal data or real customer content.

## Output

- The screenshot folders per store, device class and language, the caption text, and the commands or fastlane files used to regenerate them.
