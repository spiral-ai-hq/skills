---
name: mobile-exploratory-qa
description: Runs time-boxed exploratory testing of an iOS or Android app on a simulator, emulator or real device, captures screenshots, screen recordings and device logs, and files clear bug reports with steps to reproduce, expected and actual results and environment details. Use when a user asks to explore or smoke test a mobile app build, do a bug bash, test an APK, IPA or TestFlight build, capture adb or simctl screenshots and logs, or write up mobile bugs for Jira, Linear or GitHub Issues.
---

# Mobile Exploratory QA

Explore a mobile app with a charter, find real bugs and hand back reports a developer can act on.

## When to use
- A new build needs a quick look before release.
- A feature needs exploratory coverage beyond scripted tests.
- Bugs need to be reproduced and documented with evidence.

## When not to use
- Writing automated UI tests (XCUITest, Espresso, Maestro, Appium). Use a test-automation workflow.
- Testing apps the user does not own or is not authorized to test.

## Before you start
Ask for or check:
1. The build: file (APK, AAB, IPA, simulator .app) or store or TestFlight link, version and build number.
2. Target platforms and OS versions, devices or simulators to use.
3. Test accounts and data. Never use real customer accounts. Keep credentials out of reports.
4. Focus: the feature or risk area, and what is out of scope.
5. Where bugs go (tracker, project, labels) and the expected severity scale.
6. Tools available: Xcode with `xcrun simctl`, Android SDK with `adb` and `emulator`.

## Workflow
1. Write a charter: "Explore <area> with <resources> to find <risks>." Time-box it (for example 45 to 90 minutes).
2. Set up and install:

```bash
# iOS Simulator
xcrun simctl list devices available
xcrun simctl boot "iPhone 15"
xcrun simctl install booted path/to/App.app
xcrun simctl launch booted com.example.app

# Android emulator or device
adb devices
adb install -r app-debug.apk
adb shell monkey -p com.example.app -c android.intent.category.LAUNCHER 1
```

3. Explore with heuristics. Cover:
   - Interruptions: incoming call or notification, backgrounding, screen lock and return, app kill and relaunch.
   - Network: offline, slow network, switching Wi-Fi to cellular mid-request.
   - Orientation and window size, dynamic type or font scale, dark mode.
   - Permissions: deny, allow once, revoke in Settings, then return.
   - Input: empty, very long, emoji, right-to-left text, paste, keyboard covering fields.
   - State: first launch, upgrade from previous version, logged out mid-flow, deep links.
   - Accessibility basics: VoiceOver or TalkBack labels on key controls.
4. Capture evidence as you go:

```bash
# iOS
xcrun simctl io booted screenshot bug-01.png
xcrun simctl io booted recordVideo bug-01.mp4      # Ctrl+C to stop
xcrun simctl spawn booted log stream --predicate 'process == "AppName"' > ios.log

# Android
adb exec-out screencap -p > bug-01.png
adb shell screenrecord /sdcard/bug-01.mp4          # Ctrl+C, then:
adb pull /sdcard/bug-01.mp4
adb logcat -c && adb logcat -v time > android.log
```

5. Keep session notes: time, action, observation, question. Note what was covered and what was not.
6. Reproduce each bug at least twice before filing. Find the shortest path.
7. File each bug with the template below. One bug per report.

```
Title: [Area] Short symptom, where it happens
Environment: app version/build, OS version, device or simulator, network, account type
Steps to reproduce:
1. ...
Expected: ...
Actual: ...
Frequency: 3/3, or 1/5
Severity: (team's scale) and why
Evidence: screenshot, video, log excerpt with timestamps
Notes: workaround, first bad build if known
```

## Checks / Common mistakes
- Screenshots and logs can contain personal data, tokens or emails. Crop or redact before attaching. Keep raw logs local.
- Include the build number. "Latest" is not a version.
- Simulator-only bugs (camera, push, performance) may not reproduce on hardware. Say where it reproduced.
- Trim logs to the relevant time window and keep the crash stack trace.
- Do not merge several symptoms into one report.
- Check the tracker for duplicates before filing.

## Output
- A session report: charter, time spent, builds and devices, areas covered, areas not covered, open questions.
- A list of bugs filed or drafted, each with severity and a link or the full text.
- Evidence files named by bug number.
