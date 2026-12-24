---
name: php-characterization-tests
description: Pins the current behavior of legacy PHP code with characterization (golden-master) tests before a refactor - finds entry points and their globals, superglobals and database calls, adds PHPUnit or Pest without touching production code, records real outputs as snapshots across edge-case inputs, fakes PDO and time only in test code, and reports bugs instead of fixing them. Use when the user says "add tests before we refactor this legacy PHP", "golden master tests", "characterization tests" or "this old PHP has no tests".
---

# PHP characterization tests

Use this before anyone refactors legacy PHP with no or weak tests. The goal is to pin what the code does today, bugs included.

## 1. Map the target

1. Find entry points of the target code: controller actions, front scripts (`index.php?page=...`), public functions and class methods, CLI scripts, cron scripts.
2. For each, list what it touches:
   ```sh
   rg -n '\$_(GET|POST|REQUEST|SESSION|COOKIE|SERVER|FILES)|global \$|\$GLOBALS' path/to/target
   rg -n 'mysqli_|mysql_|new PDO|->query\(|->prepare\(|DB::|wpdb' path/to/target
   rg -n 'time\(\)|date\(|new DateTime|microtime|rand\(|mt_rand|uniqid|random_int' path/to/target
   rg -n 'header\(|echo |print |exit|die\(|file_put_contents|mail\(' path/to/target
   ```
3. Note outputs: return values, echoed HTML, headers, database writes, files, emails, exit codes.

## 2. Add the test harness without changing production code

- If PHPUnit or Pest is already in `composer.json`, use it and its config. Otherwise add PHPUnit as dev-only: `composer require --dev phpunit/phpunit` (pick the major supported by the project's PHP version, e.g. PHPUnit 9 for PHP 7.3–8.0, 10 for 8.1+, 11 for 8.2+).
- If the app has no autoloader for the target, write `tests/bootstrap.php` that `require`s the needed files and sets globals the code expects, and point `phpunit.xml` `bootstrap="tests/bootstrap.php"` to it.
- Isolate global state: `#[RunInSeparateProcess]` / `@runInSeparateProcess` for code that defines constants, calls `header()` or `exit`; `#[BackupGlobals(true)]` / `backupGlobals="true"` for superglobals.
- Capture echoed output with `ob_start()` / `ob_get_clean()` or PHPUnit's `expectOutputString` in a helper.

## 3. Golden-master snapshots

1. Choose a spread of inputs per entry point: typical values, empty string, `null`, `0` and negative numbers, very long strings (10 000+ chars), non-ASCII (`"Zoë Ålborg 東京"`), invalid types, missing keys in arrays/superglobals, boundary dates.
2. Run each input against the current code and record the real output to a snapshot file, e.g. `tests/snapshots/<entry>/<case>.txt` (or use `spatie/phpunit-snapshot-assertions` if the user accepts the dependency).
3. Tests compare current output to the snapshot. First run creates; later runs compare. Normalize only true noise (timestamps, generated ids) and list every normalization.
4. For database writes, snapshot the rows written (query the fake/test database after the call).

## 4. Seams in test code only

- **Database**: point the code at a throwaway database (SQLite in-memory via PDO if the SQL is portable, or a disposable MySQL/PostgreSQL container with a schema dump) through configuration the code already reads. If the code builds its own connection with hard-coded credentials, a test-only config file or environment variable is the seam; if that is impossible, say so.
- **Time**: if the code reads time through a function, override it in the test namespace (namespaced function fallback works only for unqualified calls in namespaced code); otherwise freeze input dates in the test data, or record that time-dependent output was normalized.
- **Randomness**: `mt_srand(1234)` / `srand(1234)` before the call when the code uses `mt_rand`/`rand`.
- **Mail, HTTP, files**: redirect to a temp directory or a fake via config; never send real email or call real APIs.
- Never edit production code to add a seam in this step. List each place a seam was not possible.

## 5. Bugs found

Never fix a bug the tests reveal. Pin the current (buggy) output, and add a note in the test:

```php
// CHARACTERIZATION: current behavior returns -1 for empty cart; looks like a bug (expected 0). Not fixed; reported.
```

List each in the output for the team to decide.

## 6. Run and measure coverage

```sh
vendor/bin/phpunit --testsuite characterization
XDEBUG_MODE=coverage vendor/bin/phpunit --coverage-text --coverage-filter path/to/target
```
(PCOV also works: `php -d pcov.enabled=1 vendor/bin/phpunit --coverage-text`.) Without Xdebug or PCOV, say coverage was not measured. Run the suite twice to check it is deterministic.

## Output

```
Target: <paths>  Runner: PHPUnit <ver> / Pest <ver>
Test files: <list>
| Entry point | Inputs pinned | Outputs captured | Seams used | Not isolable |
|---|---|---|---|---|
Normalizations: <field — why>
Suspected bugs (pinned, not fixed): <file:line — behavior>
Coverage of target: <lines %> (tool) / not measured
Deterministic: yes (2 runs identical) / no (<why>)
```
