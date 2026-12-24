---
name: go-official-idioms
description: Writes and reviews Go code using only the Go project's own guidance - Effective Go, Go Code Review Comments, the Go blog and release notes - respecting the go.mod go directive and build constraints, preferring the standard library, wrapping errors once per layer, and running gofmt, go vet and go test -race before done. Use when the user asks to "write idiomatic Go", "review this Go code", "is this Go style right" or works in a repo with go.mod.
---

# Go official idioms

Use this for writing or reviewing Go. Every non-obvious rule you apply must cite its source from the Go project itself:

- **Effective Go** (go.dev/doc/effective_go) — cite the section, e.g. "Effective Go: Errors".
- **Go Code Review Comments** (go.dev/wiki/CodeReviewComments) — cite the item, e.g. "CRC: Receiver Names".
- **Go blog** (go.dev/blog) — cite the post, e.g. "Go blog: Working with Errors in Go 1.13".
- **Release notes** (go.dev/doc/go1.N) — cite the version, e.g. "Go 1.22 release notes: enhanced routing patterns".
- **Go Doc Comments** (go.dev/doc/comment) for documentation style.

Do not cite third-party style guides as authority.

## 1. Read the version constraints first

1. Read the `go` directive in `go.mod` (and `toolchain` if present). Only use language features and standard library APIs available at that version:
   | Feature | Minimum `go` directive |
   |---|---|
   | Generics, `any` | 1.18 |
   | `errors.Join`, multiple `%w` in `fmt.Errorf` | 1.20 |
   | `log/slog`, `slices`, `maps`, `min`/`max`/`clear` builtins | 1.21 |
   | Per-iteration loop variables, `range` over int, `net/http` method and wildcard patterns (`"GET /items/{id}"`, `r.PathValue`) | 1.22 |
   | Range-over-func iterators, `iter` package | 1.23 |
2. Never raise the `go` directive yourself; if a change needs a newer version, say so and ask.
3. Check `//go:build` lines on files you touch and keep platform-specific code in its constrained files.

## 2. Rules to apply

**Formatting and naming**
- `gofmt` (or `goimports`) output is the only format. (Effective Go: Formatting)
- MixedCaps, no underscores; initialisms keep case: `userID`, `ServeHTTP`, `URL`. (CRC: Initialisms)
- Short receiver names, consistent across methods, never `this`/`self`. (CRC: Receiver Names)
- Package names short, lower case, no `util`/`common`/`helpers`; avoid stutter (`http.Server`, not `http.HTTPServer`). (Effective Go: Package names; CRC: Package Names)

**Errors**
- Return errors as the last value; check them immediately; indent the error path, keep the happy path unindented. (CRC: Indent Error Flow)
- Wrap with context once per layer: `fmt.Errorf("load config %s: %w", path, err)`. Error strings are lower case, no trailing punctuation. (CRC: Error Strings; Go blog: Working with Errors in Go 1.13)
- Compare with `errors.Is` / `errors.As`, never `==` on wrapped errors or string matching.
- Combine independent errors with `errors.Join` (1.20+).
- Handle an error once: either log it or return it, never both.
- Do not `panic` for ordinary errors. (CRC: Don't Panic)

**Design**
- Define interfaces in the package that uses them, small, and only when there is a second implementation or a test needs one. Return concrete types. (CRC: Interfaces)
- Accept `context.Context` as the first parameter named `ctx`; never store it in a struct. (CRC: Contexts)
- Keep packages flat until a split is clearly needed; avoid `internal/` mazes and `pkg/` by reflex.
- Keep `main` thin: parse flags/env, build dependencies, call a `run(ctx) error` function, exit non-zero on error.
- Goroutines must have a clear exit; know who stops them. (CRC: Goroutine Lifetimes)
- Prefer synchronous functions; let callers add concurrency. (CRC: Synchronous Functions)
- Zero values should be useful; avoid constructors when a zero value works. (Effective Go: Allocation with new)

**Standard library first**
- HTTP routing: `net/http.ServeMux` with method/wildcard patterns (1.22+) before adding a router.
- Logging: `log/slog` (1.21+) before adding a logging library.
- Slices and maps: `slices.Sort` and `slices.Contains` (1.21+), and `maps.Keys` (1.23+, returns an iterator; before 1.23 it exists only in `golang.org/x/exp/maps`) before hand-written helpers.
- Adding a third-party dependency needs a stated reason the standard library does not cover.

**Docs and tests**
- Every exported name has a doc comment starting with its name. (Go Doc Comments; CRC: Doc Comments)
- Table-driven tests with `t.Run` subtests; failure messages say got and want: `t.Errorf("Parse(%q) = %v, want %v", in, got, want)`. (CRC: Useful Test Failures)

## 3. Verify before done

Run, from the module root:

```sh
gofmt -l .            # must print nothing
go vet ./...
go test -race ./...
```

If `staticcheck` is installed the user may want it too, but it is not required by this skill. If any step fails, paste the failing output and fix it; do not report done on a failure. `-race` needs cgo; if `CGO_ENABLED=0` is forced, say the race detector was skipped and why.

## Output

For a review:

| File:line | Finding | Rule (source) | Suggested change |
|---|---|---|---|
| store/user.go:42 | logs and returns err, so the caller logs it twice | Go blog: Working with Errors in Go 1.13 | return `fmt.Errorf("load user: %w", err)` and log once at the top |

For a change: the diff summary, the `go` directive assumed, then the results of `gofmt -l`, `go vet` and `go test -race` (pass/fail and counts).
