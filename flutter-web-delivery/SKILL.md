---
name: flutter-web-delivery
description: Builds and ships a Flutter web app with the right renderer and realistic load-time and SEO expectations - CanvasKit vs WebAssembly (skwasm) builds and their browser support, a first-load size budget, deferred imports and icon tree shaking, a loading screen in index.html, path URLs with an index.html fallback on the server, and an honest note on search indexing. Use when the user asks to "deploy Flutter web", "Flutter web loads slowly", "build Flutter web with wasm", "Flutter web SEO" or "fix 404s on refresh in Flutter web".
---

# Flutter web delivery

Use this to build, size and host a Flutter web app.

## 1. Version and renderer

- `flutter --version`. Renderer options in current Flutter: **CanvasKit** (default `flutter build web`; Skia compiled to WebAssembly, runs the app as JavaScript) and **skwasm** (`flutter build web --wasm`; the app compiled to WebAssembly with WasmGC; falls back to CanvasKit/JS when the browser lacks support). The old HTML renderer was deprecated and removed in recent releases; if the project still uses `--web-renderer html`, plan the move.
- Browser support tradeoff to explain:
  - CanvasKit/JS: works in all modern evergreen browsers.
  - Wasm (skwasm): needs WasmGC support (recent Chrome/Edge; Firefox and Safari support depends on version), and for multi-threaded rendering the page must be cross-origin isolated (`Cross-Origin-Opener-Policy: same-origin`, `Cross-Origin-Embedder-Policy: require-corp` or `credentialless`). Without those headers it runs single-threaded. Check current support on the Flutter docs page "Support for WebAssembly (Wasm)".
  - Wasm builds need packages that do not use `dart:html` / `package:js`; they must use `package:web` and `dart:js_interop`. `flutter build web --wasm` reports incompatible packages.

## 2. Build

```sh
flutter build web --release                 # CanvasKit/JS
flutter build web --release --wasm          # Wasm with JS fallback
flutter build web --release --base-href /app/   # when served from a sub-path
```
Output goes to `build/web/`. Icon tree shaking is on by default in release (`--tree-shake-icons`); it fails if icons are built from non-constant `IconData` (fix those rather than passing `--no-tree-shake-icons`).

## 3. Size budget and first-load report

Measure what the browser downloads:

```sh
cd build/web
ls -l main.dart.js main.dart.wasm main.dart.mjs 2>/dev/null
du -sh canvaskit assets
gzip -c main.dart.js | wc -c          # compressed size (also try: brotli -c main.dart.js | wc -c)
```
Also check fonts in `assets/fonts` and `assets/FontManifest.json`, and the CanvasKit files the app loads (from `build/web/canvaskit/` or the CDN). In Chrome DevTools → Network (disable cache, "Fast 4G" throttling), record total transferred bytes and time to first frame.

Set a budget with the user (example: main bundle under 2 MB compressed, first frame under 3 s on Fast 4G) and report against it, comparing file sizes per build.

Reduce size:
- Deferred imports for large features: `import 'package:my_app/reports.dart' deferred as reports;` then `await reports.loadLibrary();` before use. Each becomes a separate `main.dart.js_N.part.js` file.
- Remove unused packages and large assets; subset or drop unused font weights; compress images (WebP).
- Self-host CanvasKit if the CDN is blocked or slow for users (configure via `flutter_bootstrap.js` / `engineInitializer` config `canvasKitBaseUrl` per your Flutter version's "Customizing web app initialization" doc).

## 4. Loading screen

Flutter's `web/index.html` loads `flutter_bootstrap.js` (current template). Add a lightweight HTML/CSS splash inside `<body>` that shows immediately and is removed when Flutter's first frame renders (Flutter replaces the body content, or remove it in the `onEntrypointLoaded` → `runApp` callback in a custom `flutter_bootstrap.js`). Keep it pure CSS (no large images) so it appears before any Dart loads.

## 5. Service worker

Ask which caching strategy the team wants. The default Flutter service worker (`flutter_service_worker.js`) is deprecated in recent releases; options are: no service worker (plain HTTP caching), or the team's own (e.g. Workbox). Whatever is chosen, make sure new deploys are picked up: serve `index.html`, `flutter_bootstrap.js` and `version.json` with `Cache-Control: no-cache`, and hashed/static assets with long caching.

## 6. Path URLs and server fallback

```dart
import 'package:flutter_web_plugins/url_strategy.dart';
void main() { usePathUrlStrategy(); runApp(const MyApp()); }
```
Then the server must return `index.html` for unknown paths, or refreshes and deep links return 404:

- Firebase Hosting (`firebase.json`): `"rewrites": [{ "source": "**", "destination": "/index.html" }]`
- Netlify (`build/web/_redirects`): `/*  /index.html  200`
- Nginx: `location / { try_files $uri $uri/ /index.html; }`
- Vercel (`vercel.json`): `"rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]`

Keep the `--base-href` and the `<base href>` in `index.html` consistent with the hosting path. Add COOP/COEP headers in the same config if using multi-threaded Wasm.

## 7. SEO: state it plainly

Flutter web renders to a canvas; content is not HTML text that search engines index like a normal site, and there is no server-side rendering. Say this plainly. When search traffic matters, propose a separate HTML landing site (static site or the team's web framework) for marketing and indexable pages, with the Flutter app on a sub-path or subdomain. Set `<title>`, meta description and Open Graph tags in `index.html` for link previews.

## Output

```
Flutter <ver>; build: flutter build web --release [--wasm] [--base-href ...]
| File | Size | Compressed | Budget | Status |
|---|---|---|---|---|
| main.dart.js | | | | |
| canvaskit/ | | | | |
| fonts/assets | | | | |
First frame (Fast 4G, cold cache): <s>
Hosting config changes: <file — rewrite rule, cache headers, COOP/COEP>
Notes: renderer tradeoff, SEO statement, deferred libraries added
```
