---
name: go-pprof-profiling
description: Makes Claude measure Go performance with benchmarks and pprof before changing code - CPU and heap profiles, top functions by flat and cumulative time, allocations per op - and accept only changes benchstat shows are significant, with tests green. Use when the user says "this Go code is slow", "reduce allocations", "profile our Go service", "optimize this hot path" or shares a pprof file.
---

# Go pprof profiling

Use this before optimizing any Go code. No benchmark, no change.

## 1. A benchmark or reproducible load first

- Library/function code: write or find a benchmark:
  ```go
  func BenchmarkParse(b *testing.B) {
      data := loadFixture(b)
      b.ReportAllocs()
      for b.Loop() {          // Go 1.24+; on older Go: for i := 0; i < b.N; i++ {
          Parse(data)
      }
  }
  ```
  Use `b.ResetTimer()` after setup when not using `b.Loop()`.
- Baseline run, saved:
  ```sh
  go test -run '^$' -bench 'BenchmarkParse' -benchmem -count 10 ./pkg/parser > old.txt
  ```
- Running service: a reproducible load (a fixed `hey`, `vegeta` or `k6` script, or a replayed request set) with the throughput and latency it produces.

Record Go version (`go version`), `GOMAXPROCS`, CPU model and input size.

## 2. Collect profiles

From a benchmark:
```sh
go test -run '^$' -bench 'BenchmarkParse' -benchmem -cpuprofile cpu.out -memprofile mem.out ./pkg/parser
```

From a running service (import `_ "net/http/pprof"` on an internal-only port, never the public listener):
```sh
go tool pprof -seconds 30 http://localhost:6060/debug/pprof/profile   # CPU
go tool pprof http://localhost:6060/debug/pprof/heap                    # live heap
go tool pprof -sample_index=alloc_space http://localhost:6060/debug/pprof/heap   # allocation volume
curl -s http://localhost:6060/debug/pprof/goroutine?debug=1 | head -50   # goroutine leaks
```

For contention: `-blockprofile` / `-mutexprofile` (set `runtime.SetBlockProfileRate` / `runtime.SetMutexProfileFraction` in a service). For latency over time: `go test -trace trace.out` then `go tool trace trace.out`.

## 3. Read the profiles

```sh
go tool pprof -top -nodecount=15 cpu.out          # sorted by flat
go tool pprof -top -cum -nodecount=15 cpu.out     # sorted by cumulative
go tool pprof -list 'parser\.Parse' cpu.out       # per-line cost
go tool pprof -sample_index=alloc_space -top mem.out
go tool pprof -http=:8081 cpu.out                 # flame graph in a browser, if available
```

Report before proposing any change:

| # | Function | flat | flat% | cum | cum% |
|---|---|---|---|---|---|

plus the benchmark's `ns/op`, `B/op` and `allocs/op`, and the top 5 allocation sites by `alloc_space`.

## 4. Fix order

1. **Algorithm and I/O**: wrong complexity, repeated work, chatty database or network calls.
2. **Allocations** (usually the biggest Go win, as GC cost follows allocation rate):
   - preallocate: `make([]T, 0, n)`, `strings.Builder.Grow`, `bytes.Buffer.Grow`;
   - reuse buffers; `sync.Pool` for short-lived large objects in hot paths;
   - avoid `fmt.Sprintf` in hot paths (`strconv.AppendInt`, `strconv.Itoa`, `append`);
   - avoid `[]byte`↔`string` conversions in loops; avoid interface boxing of small values;
   - check escapes: `go build -gcflags='-m' ./pkg/parser 2>&1 | grep 'escapes to heap'`.
3. **Contention**: shard locks, `sync.RWMutex` for read-heavy maps, fewer shared channels.
4. **Concurrency** last: add goroutines only when profiles show idle CPUs and the work is parallel; measure with the same benchmark under `-cpu 1,4,8`.

Profile-guided optimization (Go 1.21+): placing a representative CPU profile as `default.pgo` in the main package directory lets `go build` use it; mention it as an option, measured like any other change.

## 5. Compare with benchstat

After each single change:

```sh
go test -run '^$' -bench 'BenchmarkParse' -benchmem -count 10 ./pkg/parser > new.txt
benchstat old.txt new.txt
```

(Install: `go install golang.org/x/perf/cmd/benchstat@latest`.) Keep the change only if benchstat reports a significant difference (a delta with `p<0.05`, not `~`). Reject changes reported as `~` (no significant difference). Run `go test -race ./...` after each change; revert anything that changes behavior or fails.

Run benchmarks on an otherwise idle machine; say so if results came from a noisy CI runner or laptop on battery.

## Output

```
Go <version>, GOMAXPROCS <n>, <CPU>
## Baseline
<benchmark: ns/op, B/op, allocs/op>
## Profile top 5 (CPU flat / cum) and top allocation sites
<tables>
## Changes
| # | Change | File:line | ns/op old → new | allocs/op old → new | benchstat | Tests |
|---|---|---|---|---|---|---|
## Rejected
<change — benchstat "~" / broke tests>
```
