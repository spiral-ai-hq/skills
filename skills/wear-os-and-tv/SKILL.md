---
name: wear-os-and-tv
description: Builds Wear OS and Android TV apps with Jetpack Compose for Wear OS and Compose for TV, covering round screen layouts with scrolling lists and time text, rotary and swipe to dismiss input, Tiles with ProtoLayout, TV launcher setup and banners, D-pad focus handling, and manifest features for watch and TV. Use when the user asks to build or fix a Wear OS app, a watch tile, rotary crown scrolling, an Android TV or Google TV app, leanback launcher entries, TV focus or D-pad navigation, or to test on watch and TV emulators.
---

# Wear OS and Android TV with Compose

Build watch and TV apps that fit the device: small round screens with rotary input, and ten foot screens driven by a D-pad.

## When to use

- New Wear OS apps or tiles, or porting phone UI to the watch.
- Android TV and Google TV apps, focus bugs, and launcher setup.

## When not to use

- Watch faces (they use the Watch Face Format or Watch Face APIs; check the Wear OS docs).
- Phone or tablet UI, and Apple platforms.

## Before you start

- Ask for minSdk, the Compose BOM or library versions in use, and the target devices.
- Wear Compose and TV Compose libraries move fast and rename components between versions (for example Material 2 to Material 3 artifacts for Wear). Check the "Compose for Wear OS" and "Compose for TV" guides on developer.android.com and the library release notes for the exact artifact and component names before writing code.
- Set up emulators: a Wear OS AVD (round and square) and a TV AVD in Android Studio Device Manager.

## Workflow

### Wear OS

1. Manifest:

```xml
<uses-feature android:name="android.hardware.type.watch" />
<application ...>
    <meta-data android:name="com.google.android.wearable.standalone"
               android:value="true" />
</application>
```

   Set standalone to true only if the app works without a phone app.
2. Use the Wear Compose artifacts (`androidx.wear.compose:compose-material3` or `compose-material`, `compose-foundation`, `compose-navigation`), not the phone Material library. Phone components do not size or scroll correctly on round screens.
3. Screen structure: an app scaffold with time text at the top, a scaling or transforming lazy list that scales items near the edges, and a position indicator. Add padding so the first and last items are not clipped by the round edge.
4. Rotary input: the Wear lazy lists support rotary scrolling in current versions. For custom scrollable content, add the rotary modifier from the Wear foundation library and request focus. Test with the emulator's rotary control.
5. Navigation: `SwipeDismissableNavHost` with a Wear nav controller gives swipe to go back. Do not block swipe dismiss on the root screen.
6. Tiles: implement a `TileService` (from `androidx.wear.tiles`) that returns a tile built with ProtoLayout (`androidx.wear.protolayout`) in `onTileRequest`, and resources in `onTileResourcesRequest`. Register it:

```xml
<service android:name=".MyTileService" android:exported="true"
    android:permission="com.google.android.wearable.permission.BIND_TILE_PROVIDER">
    <intent-filter>
        <action android:name="androidx.wear.tiles.action.BIND_TILE_PROVIDER" />
    </intent-filter>
    <meta-data android:name="androidx.wear.tiles.PREVIEW"
               android:resource="@drawable/tile_preview" />
</service>
```

   Keep tiles glanceable and fast; they are not a scrolling UI. Use a freshness interval or `TileService.getUpdater(context).requestUpdate(...)` to refresh.

### Android TV

1. Manifest: declare TV support without excluding phones unless the app is TV only:

```xml
<uses-feature android:name="android.software.leanback" android:required="false" />
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
<application android:banner="@drawable/tv_banner" ...>
    <activity ...>
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LEANBACK_LAUNCHER" />
        </intent-filter>
    </activity>
</application>
```

   The banner shows in the TV launcher; check the current required size in the TV docs.
2. Use Compose for TV Material (`androidx.tv:tv-material`) for TV components such as cards, carousels and navigation drawers. For rows and grids, check the docs; the TV specific lazy lists were deprecated in favor of the standard Compose foundation lazy layouts.
3. Focus: every interactive element must be focusable and show a clear focused state. Set initial focus with a `FocusRequester` in a `LaunchedEffect`, restore focus when returning to a screen, and use `focusProperties` or focus groups to control where D-pad moves go.
4. Handle remote keys with `Modifier.onKeyEvent` or `onPreviewKeyEvent` (center, back, media keys). Do not trap the Back key.
5. Design for distance: large text, overscan safe padding around edges, no hover or touch only actions.

## Checks / Common mistakes

- Phone Material components on Wear: clipped edges, no scaling.
- Missing focus indication on TV, or focus jumping to the wrong item after navigation.
- `android.hardware.touchscreen` left required, so the app does not show for TV in Play.
- Tiles doing network work on the request thread; fetch ahead and cache.
- Test on both round and square watch emulators, and with D-pad only on TV.

## Output

- The code and manifest changes, the library versions assumed, and how to run on each emulator.
- Anything to verify against the current Android docs before release.
