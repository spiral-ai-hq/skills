---
name: clang-tidy-triage
description: Turns on clang-tidy for a C or C++ project and fixes its findings in safe batches - compile_commands.json first, a small starting check set, counts per check before any change, one check per commit, --fix only for mechanical checks, rebuild and tests after each batch, and NOLINT only with a reason. Use when the user says "set up clang-tidy", "fix clang-tidy warnings", "clean up our C++ lint" or "add static analysis to our CMake project".
---

# clang-tidy triage

Use this to introduce clang-tidy or work down an existing backlog of findings.

## 1. Compilation database

clang-tidy needs the real compile flags.

- CMake: configure with `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON` (Makefile and Ninja generators only) and use `build/compile_commands.json`.
- Make or other builds: `bear -- make -j` creates `compile_commands.json`.
- Bazel, Meson: Meson writes it in the build dir by default; Bazel needs a tool such as `hedronvision/bazel-compile-commands-extractor`.

Check it exists and lists the sources: `jq length build/compile_commands.json`. Record `clang-tidy --version`; check names differ across versions.

## 2. Choose the check set

- If `.clang-tidy` exists, start from it. Do not widen it without asking.
- If none, propose a small start and ask before adding `readability-*` (noisy, style-opinionated):
  ```yaml
  Checks: >
    -*,
    bugprone-*,
    performance-*,
    modernize-use-nullptr,
    modernize-use-override,
    modernize-use-emplace,
    modernize-loop-convert,
    -bugprone-easily-swappable-parameters
  WarningsAsErrors: ''
  HeaderFilterRegex: '^(src|include)/'
  ```
  `HeaderFilterRegex` limits findings to project headers (match your layout). Exclude third-party and generated code.

## 3. Baseline run and counts

```sh
run-clang-tidy -p build -quiet 2>/dev/null > tidy.log    # parallel; ships with clang-tools (may be run-clang-tidy-<ver>)
grep -oE '\[[a-z0-9.-]+(,[a-z0-9.-]+)*\]$' tidy.log | sort | uniq -c | sort -rn
```

Without `run-clang-tidy`: `jq -r '.[].file' build/compile_commands.json | xargs -P8 -n1 clang-tidy -p build --quiet > tidy.log`.

Deduplicate: header findings repeat for every translation unit; count unique `file:line:col: check` lines:
```sh
grep -E 'warning:|error:' tidy.log | sort -u | sed -E 's/.*\[([^]]+)\]$/\1/' | sort | uniq -c | sort -rn
```

Report counts per check before changing any code.

## 4. Fix in batches: one check per commit

Order: checks that find real bugs first (`bugprone-use-after-move`, `bugprone-undefined-memory-manipulation`, `bugprone-dangling-handle`, `bugprone-integer-division`), then performance, then modernize.

For each check:

1. **Mechanical checks** (safe with `--fix` after a diff review): `modernize-use-nullptr`, `modernize-use-override`, `modernize-use-emplace`, `performance-unnecessary-copy-initialization`, `performance-for-range-copy`, `readability-braces-around-statements`.
   ```sh
   run-clang-tidy -p build -checks='-*,modernize-use-nullptr' -fix -quiet
   ```
   Run `clang-format` on changed files afterwards if the project uses it.
2. **Judgement checks** (fix by hand, read each site): `bugprone-*` in general, `performance-move-const-arg`, `modernize-loop-convert` (can change semantics when the container changes in the loop), `modernize-pass-by-value`, `cppcoreguidelines-*`.
3. Rebuild and run tests: `cmake --build build -j && ctest --test-dir build --output-on-failure`.
4. If the build or a test breaks, revert the batch (`git restore` or `git revert`), note it, and move to the next check.
5. Commit with a message naming the check: `clang-tidy: fix modernize-use-nullptr (213 sites)`.

## 5. Suppressions

- Only `// NOLINT(check-name): reason` or `// NOLINTNEXTLINE(check-name): reason` (or `NOLINTBEGIN(check)`/`NOLINTEND(check)` for a block). Never a bare `NOLINT`.
- To drop a check project-wide, remove it in `.clang-tidy` with a comment saying why.

## 6. Keep it from regressing

Once a check reaches zero, add it to `WarningsAsErrors` and run clang-tidy in CI on changed files only (e.g. `clang-tidy-diff.py -p1 -path build` on `git diff -U0 origin/main`).

## Output

```
clang-tidy <version>, compile_commands: <path> (<N> TUs)
| Check | Before | After | Fix method | Commit |
|---|---|---|---|---|
| modernize-use-nullptr | 213 | 0 | --fix, reviewed | abc1234 |
| bugprone-use-after-move | 4 | 0 | by hand | def5678 |
| readability-* | — | — | not enabled (awaiting your yes) | — |
Reverted batches: <check — what broke>
NOLINTs added: <file:line — check — reason>
```
