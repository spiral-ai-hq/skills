---
name: mutation-testing
description: Sets up and runs mutation testing with StrykerJS, Stryker.NET or PIT (pitest) for Java, reads the mutation report, and turns surviving and no-coverage mutants into stronger unit tests. Use when a user asks about mutation score, mutation testing, Stryker, PIT or pitest, why tests pass with weak assertions, how good a test suite really is, or wants to improve tests beyond line coverage.
---

# Mutation Testing

Find what the tests do not check by mutating the code, then close the gaps with targeted tests.

## When to use
- Coverage is high but bugs still slip through.
- A team wants a mutation score in CI or a quality gate.
- Reviewing test quality for a critical module.

## When not to use
- No working unit test suite yet. Write tests first.
- Very slow test suites with no way to scope the run. Fix speed or scope first.

## Before you start
1. Language, build tool and test runner (Jest, Vitest, Mocha, Karma; xUnit, NUnit, MSTest; JUnit 4 or 5 with Maven or Gradle).
2. Confirm the test suite passes cleanly. Mutation tools stop or give wrong results on a red baseline.
3. Pick a scope: one module or package. Full-repo runs can take hours.
4. Check the tool's current docs for config keys and plugin versions: stryker-mutator.io for StrykerJS and Stryker.NET, pitest.org for PIT.

## Workflow
1. Install and configure.

   StrykerJS:
   ```bash
   npm init stryker@latest       # interactive setup, writes a config file
   npx stryker run
   ```
   Typical config keys: `mutate` (globs of source files), `testRunner`, `reporters` (for example `html`, `clear-text`, `progress`), `thresholds` (`high`, `low`, `break`), `incremental`.

   Stryker.NET:
   ```bash
   dotnet tool install -g dotnet-stryker
   dotnet stryker            # run from the test project folder
   ```

   PIT with Maven:
   ```bash
   mvn test-compile org.pitest:pitest-maven:mutationCoverage
   ```
   Set `targetClasses` and `targetTests` in the plugin config. JUnit 5 needs the `pitest-junit5-plugin` dependency. For Gradle, use the `info.solidsoft.pitest` plugin. Reports go to `target/pit-reports/` (Maven) or `build/reports/pitest/` (Gradle).

2. Run on the chosen scope. Record runtime, mutants generated and score.
3. Read the report. Statuses to know:
   - Killed: a test failed. Good.
   - Survived: tests ran and passed. A gap or an equivalent mutant.
   - No coverage: no test runs that code.
   - Timeout: usually counted as detected (infinite loop caused by the mutant).
   - Compile or runtime error, ignored: not counted.
4. Triage survivors, highest-risk code first. For each one, ask: what behavior change does this mutant make, and which test should notice?
   - Changed boundary (`<` to `<=`): add a test at the exact boundary value.
   - Removed call (void method call removed): assert the side effect.
   - Negated condition or replaced return value: assert the return value, not only that no exception was thrown.
   - Arithmetic operator swap: use inputs where the operators give different results (not 0 or 1).
5. Write the test, re-run only that file or class, confirm the mutant is now killed.
6. Mark true equivalent mutants (no observable behavior change) with the tool's ignore or disable mechanism and a comment explaining why. Do not do this to hide real gaps.
7. For CI: use incremental mode or limit to changed files, and set a `break` threshold the team agrees on. Start below the current score, then raise it.

## Checks / Common mistakes
- Tests that only assert "does not throw" or call `toBeDefined` let most mutants survive.
- Snapshot tests can kill mutants for the wrong reason. Prefer specific assertions.
- Do not chase 100 percent. Logging, toString and defensive code often produce low-value mutants.
- Flaky tests cause false kills or false survivors. Fix flakiness first.
- Exclude generated code, migrations and config from `mutate` or `targetClasses`.
- Make sure the run actually used your tests: "no coverage" for well-tested code often means a wrong test path or runner setting.

## Output
- Score before and after, scope, and run time.
- A table of surviving mutants addressed: file, line, mutator, test added.
- Remaining survivors with a reason (equivalent, low value, follow-up).
- The config changes and the command to reproduce the run.
