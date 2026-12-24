---
name: visionos-watchos
description: Builds visionOS and watchOS apps with SwiftUI, covering visionOS windows, volumes with volumetric window style, immersive spaces with RealityView and immersion styles, entity gestures and ornaments, plus watchOS app structure, WidgetKit complications in accessory families, and HealthKit workout sessions with HKWorkoutSession and HKLiveWorkoutBuilder. Use when a user asks for an Apple Vision Pro app, a visionOS window, volume or immersive space, RealityKit content in SwiftUI, an Apple Watch app, a watch face complication or Smart Stack widget, or workout tracking on Apple Watch.
---

# visionOS and watchOS with SwiftUI

Builds SwiftUI apps for Apple Vision Pro and Apple Watch using each platform's scene types, frameworks and permission rules.

## When to use

- New visionOS app or visionOS target for an iPad or iPhone app.
- RealityKit content in windows, volumes or immersive spaces.
- watchOS app, complications, or workout tracking.

## When not to use

- UIKit-only or Unity-based visionOS apps (different tooling).
- Medical diagnosis features. Health data apps that make medical claims may be regulated; the user needs regulatory and legal review.

## Before you start

- Ask for Xcode version and minimum OS versions (visionOS, watchOS). APIs change each year at WWDC; check Apple's developer documentation for the minimum version of any API used, and mark newer APIs with `if #available`.
- Ask whether the watch app is standalone or paired with an iPhone app.
- Confirm the Apple Developer account can add capabilities (HealthKit, App Groups).
- Health and location data is sensitive personal data: collect only what is needed, keep it on device unless the user designs otherwise, and never log it.

## Workflow: visionOS

### 1. Choose scene types

```swift
@main
struct GalleryApp: App {
    @State private var style: ImmersionStyle = .mixed
    var body: some Scene {
        WindowGroup { ContentView() }                       // 2D window
        WindowGroup(id: "globe") { GlobeView() }
            .windowStyle(.volumetric)                        // bounded 3D volume
            .defaultSize(width: 0.6, height: 0.6, depth: 0.6, in: .meters)
        ImmersiveSpace(id: "space") { SpaceView() }
            .immersionStyle(selection: $style, in: .mixed, .progressive, .full)
    }
}
```

- Open with environment actions: `@Environment(\.openWindow) var openWindow` then `openWindow(id: "globe")`; `@Environment(\.openImmersiveSpace) var openImmersiveSpace` then `await openImmersiveSpace(id: "space")`, and `dismissImmersiveSpace`.
- Only one immersive space can be open at a time.

### 2. RealityKit content

```swift
RealityView { content in
    if let model = try? await Entity(named: "Scene", in: realityKitContentBundle) {
        content.add(model)
    }
} update: { content in
    // react to SwiftUI state
}
```

- `Model3D(named:)` is the simple way to show one model in a window.
- Build scenes in Reality Composer Pro (the `RealityKitContent` package Xcode creates).
- Gestures on entities need `InputTargetComponent` and a `CollisionComponent`; then `.gesture(TapGesture().targetedToAnyEntity().onEnded { value in ... })`.

### 3. Interaction and layout

- Users look and pinch. Make targets large enough (Apple's guidelines give a minimum size) and add `.hoverEffect()` to custom controls.
- Use `.ornament(attachmentAnchor:)` for toolbars outside the window, and `.glassBackgroundEffect()` for custom panels.
- Hand tracking, scene reconstruction and world tracking use ARKit (`ARKitSession` with providers such as `HandTrackingProvider`), need usage descriptions in Info.plist, and work only while an immersive space is open.

## Workflow: watchOS

### 4. App structure

- A SwiftUI `App` with `NavigationStack` or a vertical `TabView`; keep screens short and glanceable.
- Use the Digital Crown with `.digitalCrownRotation`.
- Share data with an iPhone app through `WatchConnectivity` (`WCSession`) or App Groups plus a shared store.

### 5. Complications (WidgetKit)

```swift
struct StepsWidget: Widget {
    var body: some WidgetConfiguration {
        StaticConfiguration(kind: "Steps", provider: StepsProvider()) { entry in
            StepsView(entry: entry)
        }
        .supportedFamilies([.accessoryCircular, .accessoryRectangular,
                            .accessoryInline, .accessoryCorner])
    }
}
```

- Provide a `TimelineProvider` with `placeholder`, `getSnapshot` and `getTimeline`.
- Reload after data changes with `WidgetCenter.shared.reloadTimelines(ofKind: "Steps")`. Reloads are budgeted by the system; do not call it on every small change.
- Design for each family and for tinted (accented) rendering.

### 6. Workouts (HealthKit)

1. Add the HealthKit capability and the Workout processing background mode; add `NSHealthShareUsageDescription` and `NSHealthUpdateUsageDescription` to Info.plist.
2. Request authorization: `healthStore.requestAuthorization(toShare: [HKObjectType.workoutType()], read: [heartRateType, energyType])`.
3. Start:

```swift
let config = HKWorkoutConfiguration()
config.activityType = .running
config.locationType = .outdoor
let session = try HKWorkoutSession(healthStore: healthStore, configuration: config)
let builder = session.associatedWorkoutBuilder()
builder.dataSource = HKLiveWorkoutDataSource(healthStore: healthStore, workoutConfiguration: config)
session.delegate = self; builder.delegate = self
let start = Date()
session.startActivity(with: start)
try await builder.beginCollection(at: start)
```

4. Read live data in `workoutBuilder(_:didCollectDataOf:)` using `builder.statistics(for:)`.
5. End: `session.end()`, then `try await builder.endCollection(at: Date())` and `try await builder.finishWorkout()`.

Check the HealthKit docs for the async or completion-handler forms available on the target watchOS version.

## Checks

- Runs in the visionOS and watchOS simulators; test on device for performance, hand input, sensors and workouts (the simulator cannot give real heart rate).
- All `Info.plist` usage descriptions present and clear; app handles denied permissions.
- Immersive spaces dismiss cleanly and the app returns to a window.
- Complications show correct placeholder and data in every supported family.
- Workout session ends and saves even if the app is backgrounded.

## Common mistakes

- Opening a second immersive space without dismissing the first.
- Entities with no collision shape, so taps never arrive.
- Calling HealthKit before authorization, or asking for more data types than needed.
- Using iOS-only APIs in shared code without `#if os(...)` checks.

## Output

- Swift files by target, with required capabilities and Info.plist keys listed.
- Minimum OS versions per API used, and what to test on a real device.
