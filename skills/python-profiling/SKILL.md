---
name: python-profiling
description: Makes Claude measure Python performance before optimizing - a reproducible benchmark, cProfile/py-spy/tracemalloc profiles, top hotspots with file and line - and prove every speed-up with before/after numbers while tests stay green. Use when the user says "this Python code is slow", "optimize this function", "why is my script using so much memory" or "speed up this service".
---

# Python profiling

Use this before changing any Python code for speed or memory. No measurement, no optimization.

## 1. Get a reproducible benchmark first

Refuse to optimize until one of these exists (write it with the user if not):

- A `pytest-benchmark` test: `def test_parse(benchmark): benchmark(parse, data)`; run `pytest --benchmark-only --benchmark-autosave` and compare later with `pytest --benchmark-compare`.
- A `timeit` run with fixed input: `python -m timeit -n 10 -r 5 -s "from mod import f, load; x = load('fixture.json')" "f(x)"`.
- A script with fixed input data and a fixed seed, timed with `time.perf_counter()` over several runs (report min and median).

Record the Python version (`python -VV`), machine and input size with the baseline. Ask the user for realistic input if the only data available is tiny.

## 2. Profile with the right tool

| Problem | Tool | Command |
|---|---|---|
| CPU, a script or test | cProfile + pstats | `python -m cProfile -o prof.out script.py` then `python -c "import pstats; pstats.Stats('prof.out').sort_stats('cumulative').print_stats(20)"` |
| CPU, a running service | py-spy | `py-spy record -o profile.svg --pid <PID>` (flame graph) or `py-spy top --pid <PID>`; may need `sudo` or `--nonblocking` |
| Memory growth | tracemalloc | `tracemalloc.start(25)`, take two `snapshot = tracemalloc.take_snapshot()`, print `snap2.compare_to(snap1, 'lineno')[:10]` |
| Memory, native allocations | memray | `memray run -o out.bin script.py` then `memray flamegraph out.bin` or `memray stats out.bin` |
| Line-level hot spot | line_profiler | decorate with `@profile`, run `kernprof -l -v script.py` |

If py-spy, memray or line_profiler are not installed and cannot be, use cProfile and tracemalloc (both in the standard library).

## 3. Report hotspots before proposing changes

Report the top five functions by cumulative time from the profile, with file and line, before suggesting any fix:

| # | Function | File:line | ncalls | tottime (s) | cumtime (s) | % of total |
|---|---|---|---|---|---|---|

Then say in one line what dominates: CPU in Python code, I/O wait (network, disk, database), C extension time, or garbage/allocation churn.

## 4. Choose fixes in this order

1. **Algorithm**: wrong complexity (list membership in a loop → `set`; repeated sort → `heapq` / `bisect`; nested loops → dict join).
2. **I/O**: batch queries (N+1 → one query), add connection reuse (`requests.Session`, pooled DB connections), stream large files, run independent I/O concurrently (`asyncio.gather`, `concurrent.futures.ThreadPoolExecutor`).
3. **Caching**: `functools.lru_cache` / `functools.cache` on pure functions; memoize expensive lookups per request.
4. **Vectorization**: move numeric loops to NumPy / pandas operations where data is already in arrays.
5. **Micro-optimizations** (local variable binding, comprehension vs loop, `str.join`): only if the user asks, and reject any that saves under 5% of total benchmark time.

For CPU-bound pure-Python work with no algorithmic fix, mention `multiprocessing` / `ProcessPoolExecutor`, or a compiled path (Cython, a Rust/C extension) as a larger option for the user to decide on.

## 5. One change at a time, proven

For each change:

1. Apply one change.
2. Run the full test suite (`pytest -q` or the project's runner). If anything fails, revert the change.
3. Re-run the **same** benchmark with the same input and settings.
4. Keep the change only if it is faster beyond run-to-run noise (compare medians across at least 5 runs; with pytest-benchmark use `--benchmark-compare-fail=median:5%` to fail on regressions).

Never change behavior for speed (different rounding, dropped validation, changed ordering) without saying so and getting a yes.

## Output

```
## Baseline
Python <version>, input <description>, benchmark: <command>
Median: <X> ms (min <Y>, runs <N>)

## Hotspots (cProfile, sorted by cumulative)
<top-5 table>

## Changes
| # | Change | File | Before (median) | After (median) | Speed-up | Tests |
|---|---|---|---|---|---|---|
| 1 | Replaced list lookup with set | parser.py:88 | 412 ms | 96 ms | 4.3x | pass |

## Total
<before> → <after> (<x>), memory peak <before> → <after> if measured
Rejected: <change — reason (under 5%, broke tests, no significant gain)>
```
