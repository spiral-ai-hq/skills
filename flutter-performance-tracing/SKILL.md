---
name: flutter-performance-tracing
description: Finds and fixes jank in a Flutter app from a real profile-mode trace on a device - captures a timeline with DevTools or flutter drive and traceAction, lists frames over budget split into UI and raster time, finds rebuild and saveLayer causes, and proves each fix with a before/after table of frame times. Use when the user says "my Flutter app is janky", "scrolling stutters", "dropped frames", "Flutter performance" or "this screen is slow on device".
---

# Flutter performance tracing

Use this when a Flutter screen or interaction is slow. Work from a trace, not from reading code.

## 1. Pin down the problem

Ask (if not given):
- Which screen and which interaction (scrolling a list, opening a page, an animation, typing).
- Which device(s) and OS version where it is slow; the display refresh rate (60, 90, 120 Hz).
- Flutter version (`flutter --version`) and renderer (Impeller is the default on iOS and on recent Android versions; Skia otherwise).

## 2. Profile mode on a real device

```sh
flutter run --profile -d <device-id>        # list devices: flutter devices
```

Never measure in debug mode (JIT, assertions and debug checks make it far slower) and avoid emulators/simulators for numbers. Open DevTools from the URL `flutter run` prints (or `dart devtools`).

## 3. Capture a trace

**Interactive (DevTools)**: Performance page → enable "Track widget builds" (and "Track layouts" / "Track paints" if needed) → perform the interaction → export the timeline JSON from the Performance page and save it.

**Repeatable (recommended for before/after)**: an integration test that drives the interaction and records a summary:

```dart
// integration_test/scroll_perf_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';
import 'package:my_app/main.dart' as app;

void main() {
  final binding = IntegrationTestWidgetsFlutterBinding.ensureInitialized();
  testWidgets('feed scroll', (tester) async {
    app.main();
    await tester.pumpAndSettle();
    await binding.traceAction(() async {
      await tester.fling(find.byKey(const Key('feed')), const Offset(0, -2000), 3000);
      await tester.pumpAndSettle();
    }, reportKey: 'feed_scroll');
  });
}
```
```dart
// test_driver/perf_driver.dart
import 'package:flutter_driver/flutter_driver.dart' as driver;
import 'package:integration_test/integration_test_driver.dart';

Future<void> main() => integrationDriver(
  responseDataCallback: (data) async {
    final timeline = driver.Timeline.fromJson(data!['feed_scroll'] as Map<String, dynamic>);
    final summary = driver.TimelineSummary.summarize(timeline);
    await summary.writeTimelineToFile('feed_scroll', pretty: true, includeSummary: true);
  },
);
```
```sh
flutter drive --profile --driver=test_driver/perf_driver.dart --target=integration_test/scroll_perf_test.dart -d <device-id>
```
This writes `build/feed_scroll.timeline_summary.json` (fields include `average_frame_build_time_millis`, `90th_percentile_frame_build_time_millis`, `worst_frame_build_time_millis`, the same for `frame_rasterizer_time`, and `missed_frame_build_budget_count`) plus the full timeline. Save both for the before/after comparison.

## 4. Read the frames

- Budget per frame: 16.7 ms at 60 Hz, 11.1 ms at 90 Hz, 8.3 ms at 120 Hz. Build (UI thread) and raster each need to fit in it.
- List frames over budget and, for each, the UI-thread and raster-thread time. Decide which thread dominates.

## 5. UI-thread cost (build, layout)

Look for:
- Broad rebuilds: `setState` high in the tree; `context.watch` / `Consumer` / `BlocBuilder` around large subtrees. Narrow them (`select`, `buildWhen`, `ValueListenableBuilder`, move state down).
- Missing `const` constructors on static subtrees (`flutter analyze` with `prefer_const_constructors` lint).
- Work inside `build()`: sorting, filtering, JSON parsing, regex, date formatting. Move it to state/init or compute once; heavy CPU work to `compute()` / `Isolate.run()`.
- Non-lazy lists: `ListView(children: [...])` or `Column` in `SingleChildScrollView` with many items → `ListView.builder` / `SliverList.builder`; set `itemExtent` or `prototypeItem` when items have fixed height.
- Intrinsic layouts (`IntrinsicHeight`, `IntrinsicWidth`) and nested `shrinkWrap: true` lists.

DevTools "Rebuild stats" / widget build tracking shows which widgets rebuild per frame.

## 6. Raster-thread cost

Look for:
- `saveLayer` triggers: `Opacity` on large subtrees (use `FadeTransition`/`AnimatedOpacity`, or color alpha on the leaf), `ShaderMask`, `ColorFilter`, `BackdropFilter`, `ClipRRect`/`ClipPath` with `Clip.antiAliasWithSaveLayer`, heavy `BoxShadow`/elevation in long lists. DevTools' "Highlight oversized images" and the `debugDisableShadows` / `checkerboardOffscreenLayers` flags help locate them.
- Large images decoded at full size: set `cacheWidth`/`cacheHeight` on `Image` (or `ResizeImage`) to the displayed size times device pixel ratio.
- Shader compilation jank on first run: mostly solved by Impeller; on the Skia renderer, check whether jank only happens the first time an animation runs.
- `RepaintBoundary` around an often-repainting part (spinner, ticker) so the rest is not repainted; check with "Highlight repaints".

## 7. One change at a time

Change one thing, rebuild in profile mode, re-run the **same** trace on the same device, compare. Keep changes that improve p90 or worst frame time; revert changes that do not. Run `flutter test` after each change.

## Output

```
Device: <model, OS, Hz>  Flutter <ver>  Renderer: Impeller/Skia  Interaction: <what>
| Run | Build p50 | Build p90 | Build worst | Raster p50 | Raster p90 | Raster worst | Missed frames |
|---|---|---|---|---|---|---|---|
| Before | ms | ms | ms | ms | ms | ms | n |
| After change 1 (<what>) | ... |
Changes kept: <file:line — change — gain>
Changes reverted: <change — no gain>
Traces: <paths to saved timeline files>
```
