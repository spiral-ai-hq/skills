---
name: tauri-desktop-apps
description: Builds and reviews Tauri v2 (and v1) desktop apps with a safe Rust backend - detects the Tauri version, writes non-panicking commands that return serializable errors, grants a minimal capabilities/permission set, validates every frontend argument and path, keeps long work off the main thread with progress events, and builds bundles with cargo tauri build. Use when the user asks to "build a Tauri app", "add a Tauri command", "lock down Tauri permissions", "migrate Tauri v1 to v2" or "review our Tauri backend".
---

# Tauri desktop apps

Use this for desktop apps built with Tauri (Rust backend, web frontend).

## 1. Detect the version

- `src-tauri/Cargo.toml`: `tauri = "1.x"` or `"2.x"`; plugins `tauri-plugin-*`.
- `src-tauri/tauri.conf.json` (or `.json5` / `Tauri.toml`): v1 has `tauri.allowlist`; v2 has `app`, `bundle`, and permissions under `src-tauri/capabilities/*.json`.
- Frontend: `@tauri-apps/api` version in `package.json` (v2 imports `invoke` from `@tauri-apps/api/core`; v1 from `@tauri-apps/api/tauri`).

State the version. APIs and config differ: never mix v1 and v2 patterns. For a v1 → v2 move, follow the official "Upgrade from Tauri 1.0" guide and `npx @tauri-apps/cli migrate` (or `cargo tauri migrate`), then review its output.

## 2. Commands

```rust
#[derive(Debug, thiserror::Error)]
enum AppError {
    #[error("io: {0}")] Io(#[from] std::io::Error),
    #[error("not allowed: {0}")] Forbidden(String),
}
impl serde::Serialize for AppError {
    fn serialize<S: serde::Serializer>(&self, s: S) -> Result<S::Ok, S::Error> {
        s.serialize_str(&self.to_string())
    }
}

#[tauri::command]
async fn read_note(app: tauri::AppHandle, name: String) -> Result<String, AppError> { ... }
```

- Every command returns `Result<T, E>` where `E: Serialize` (a `String` or a serializable error type). No `unwrap()`, `expect()` or `panic!` on input-dependent paths.
- Register with `tauri::generate_handler![read_note, ...]` in the builder.
- Shared state via `app.manage(Mutex<State>)` and `tauri::State<'_, Mutex<State>>` parameters, not globals.
- Error messages returned to the frontend must not leak secrets or full system paths unnecessarily.

## 3. Permissions (least privilege)

**v2**: capabilities in `src-tauri/capabilities/<name>.json`:
```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "main-capability",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "dialog:allow-open",
    { "identifier": "fs:allow-read-text-file", "allow": [{ "path": "$APPDATA/notes/**" }] }
  ]
}
```
- Grant only permissions the frontend calls. Never `fs:default` with broad scopes like `$HOME/**` or `**`, never `shell:allow-execute` / `shell:allow-spawn` with unrestricted programs, unless the user explicitly needs it and accepts the risk.
- Prefer a narrow custom `#[tauri::command]` over exposing a general plugin permission.
- Remote URLs (`remote.urls` in a capability) get no permissions unless required.
- Set a Content Security Policy in `app.security.csp`; do not set it to `null`.

**v1**: keep `tauri.allowlist.all = false` and enable only the needed entries with scopes.

## 4. Validate all frontend input

The webview is untrusted (XSS or a compromised dependency can call any allowed command).

- Validate types, lengths and enums on every argument.
- Paths: join to an allowed base directory, canonicalize, then check the prefix:
  ```rust
  let base = app.path().app_data_dir()?.join("notes");
  let p = base.join(&name).canonicalize()?;
  if !p.starts_with(base.canonicalize()?) { return Err(AppError::Forbidden(name)); }
  ```
  Reject absolute paths and `..` components before joining as an extra guard. (`canonicalize` needs the file to exist; for new files canonicalize the parent.)
- Never pass frontend strings to a shell. Use `std::process::Command` with fixed program and arguments as separate items.
- URLs opened externally: allow only `https:` (and `mailto:` if needed).

## 5. Long work off the main thread

- Use `async` commands (run on Tauri's async runtime) or `tauri::async_runtime::spawn` / `spawn_blocking` for CPU or blocking I/O. Synchronous commands run on the main thread and freeze the UI.
- Report progress with events: v2 `app.emit("export-progress", payload)?` (trait `tauri::Emitter`); v1 `window.emit(...)`. Frontend listens with `listen("export-progress", cb)`. For high-rate streams in v2, use `tauri::ipc::Channel<T>` as a command argument.
- Support cancellation for long jobs (a cancel command flipping an `AtomicBool` or a `tokio_util::sync::CancellationToken`).

## 6. Build

```sh
cargo tauri build            # or: npm run tauri build / pnpm tauri build
```

Bundles are written to `src-tauri/target/release/bundle/`. Typical formats: Windows `msi` (WiX) and `nsis` (`.exe`); macOS `app` and `dmg`; Linux `deb`, `rpm`, `appimage`. Control with `bundle.targets` in `tauri.conf.json` or `--bundles`. Each OS builds only its own formats (cross-compiling bundles is not supported in general; use CI runners per OS). Code signing and notarization need the user's certificates: ask, never commit them.

Also run `cargo clippy --all-targets -- -D warnings` and `cargo test` in `src-tauri`.

## Output

```
Tauri <v1/v2>, plugins: <list>
| Command | Args validated | Error type | Async | Permission needed |
|---|---|---|---|---|
Capabilities: <file — permissions and scopes; anything broad flagged>
Build: <command> — bundles: <list of files per platform built>
Findings: <file:line — problem — fix>
```
