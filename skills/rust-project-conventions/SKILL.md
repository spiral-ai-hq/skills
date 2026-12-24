---
name: rust-project-conventions
description: Writes and reviews Rust code using only the Rust project's own sources - the Rust API Guidelines, the Reference, the Edition Guide and the Clippy docs - respecting edition and MSRV, borrowing before cloning, typed errors in libraries, and running cargo fmt, clippy with -D warnings and cargo test before done. Use when the user asks to "write idiomatic Rust", "review this Rust code", "design this crate's public API" or works in a repo with Cargo.toml.
---

# Rust project conventions

Use this for writing or reviewing Rust. Cite the source for every non-obvious rule, using only Rust project material:

- **Rust API Guidelines** (rust-lang.github.io/api-guidelines) — cite the id, e.g. `C-CASE`, `C-CONV`, `C-COMMON-TRAITS`, `C-FAILURE`.
- **The Rust Reference** (doc.rust-lang.org/reference) — cite the chapter.
- **The Edition Guide** (doc.rust-lang.org/edition-guide) — cite the edition section.
- **Clippy lint docs** (rust-lang.github.io/rust-clippy) — cite the lint name, e.g. `clippy::needless_pass_by_value`.

## 1. Read the crate before writing

From `Cargo.toml` (and the workspace root `Cargo.toml` if any):

- `edition` (2015, 2018, 2021, 2024). Edition changes syntax and prelude (e.g. 2021 disjoint closure captures and `TryFrom`/`TryInto` in the prelude; 2024 `unsafe extern` blocks and `gen` reserved).
- `rust-version` (MSRV). Never use a language feature or std API stabilized after it; check the "Stabilized in" version on doc.rust-lang.org/std. If there is no `rust-version`, ask, or assume the toolchain in `rust-toolchain.toml`.
- Workspace members, `[workspace.dependencies]`, `[lints]` tables, features.
- Library (`src/lib.rs`), binary (`src/main.rs`) or both.

## 2. Rules

**Ownership**
- Borrow before cloning. Parameters take `&str` over `&String`, `&[T]` over `&Vec<T>`, `&Path` over `&PathBuf` (`clippy::ptr_arg`). Take ownership (`String`, `Vec<T>`) only when the function stores it; consider `impl Into<String>` for constructors.
- Every `.clone()` you add gets a one-line reason (e.g. "needed: value moved into spawned task"). Remove clones `clippy::redundant_clone` flags.
- Prefer iterators over index loops (`clippy::needless_range_loop`).

**Errors**
- Libraries return `Result<T, E>` with a typed error enum, usually via `thiserror` (`#[derive(thiserror::Error)]`); implement `std::error::Error` and keep `source()` chains (`C-GOOD-ERR`).
- `anyhow` (or `eyre`) only in binaries and tests, with `.context("...")` at each layer.
- No `unwrap()` / `expect()` outside tests, examples and startup in `main` where failure must abort; where `expect` is used, the message says why it cannot fail. Use `?`.
- No `panic!` for recoverable errors (`C-FAILURE` docs must list any panic).

**Public API (API Guidelines checklist)**
- Naming `C-CASE`: `UpperCamelCase` types/traits, `snake_case` functions, `SCREAMING_SNAKE_CASE` consts; conversions `as_` (cheap borrow), `to_` (expensive), `into_` (consuming) (`C-CONV`); getters without `get_` (`C-GETTER`).
- Implement common traits where they make sense: `Debug` on all public types, `Clone`, `PartialEq`, `Eq`, `Hash`, `Default`, `Display` for user-facing types (`C-COMMON-TRAITS`, `C-DEBUG`).
- Conversions via `From`/`TryFrom`, not ad-hoc `from_x` functions (`C-CONV-TRAITS`).
- Docs: every public item documented, with `# Examples`; `# Errors` on functions returning `Result`, `# Panics` on functions that can panic, `# Safety` on `unsafe fn` (`C-FAILURE`, `C-EXAMPLE`).
- Future-proof: `#[non_exhaustive]` on public enums/structs that may grow (`C-STRUCT-PRIVATE`, Reference: "The non_exhaustive attribute"); sealed traits where downstream impls are not wanted (`C-SEALED`).
- Types are `Send`/`Sync` where possible (`C-SEND-SYNC`).

**unsafe**
- Only with a `// SAFETY:` comment stating the invariant upheld (`clippy::undocumented_unsafe_blocks`). Prefer safe abstractions; keep `unsafe` blocks minimal.

**Modules and features**
- Features are additive (Cargo Book: "Features" — feature unification); never `default-features` that remove APIs.
- Keep `pub` surface minimal; use `pub(crate)` for internals.

## 3. Verify before done

```sh
cargo fmt --all --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
```

For a workspace add `--workspace`. If features conflict so `--all-features` cannot build, run clippy and tests per feature set and say which. If an MSRV toolchain is installed, also `cargo +<msrv> check`. For libraries, `cargo doc --no-deps` should build without warnings (`RUSTDOCFLAGS="-D warnings"`).

Paste failing output if any step fails; do not report done on a failure. Do not silence lints with `#[allow(...)]` unless the reason is written next to it (`#[expect(lint, reason = "...")]` on Rust 1.81+).

## Ask the user when

- MSRV is undefined and the change needs a recent feature.
- A public API change would be semver-breaking (removed/renamed items, new required trait bounds); suggest checking with `cargo semver-checks` if they use it.

## Output

For a review:

| File:line | Finding | Rule (source) | Suggested change |
|---|---|---|---|
| src/lib.rs:31 | `fn load(path: &PathBuf)` | `clippy::ptr_arg` | take `&Path` |

For a change: summary, edition and MSRV assumed, each added `.clone()` with its reason, then results of `cargo fmt --check`, `cargo clippy -D warnings` and `cargo test`.
