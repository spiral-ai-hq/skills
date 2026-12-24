---
name: composer-major-upgrade
description: Upgrades one Composer dependency across a major version without breaking a PHP app - reads composer.json, lock and CI, lists blockers with composer outdated and why-not, maps each breaking change from UPGRADE.md to code in the repo, runs Rector's matching set as a dry run, and runs PHPStan and tests after each step. Use when the user says "upgrade Symfony/Laravel/Guzzle/PHPUnit to the next major", "composer why-not", "bump this package major version" or "our composer update fails".
---

# Composer major upgrade

Use this to move one Composer package (or one framework family) across a major version.

## 1. Read the current state

- `composer.json`: `require` / `require-dev` constraints, `config.platform.php` (pins the PHP version Composer resolves for), `minimum-stability`, `extra.symfony.require` (Symfony Flex), scripts.
- `composer.lock`: installed version of the target and its dependents.
- CI config (`.github/workflows/*.yml`, `.gitlab-ci.yml`): PHP versions tested, `composer install` flags.
- `php -v` locally and the production PHP version (ask if unknown).

State: package, installed version, target major, PHP floor.

## 2. List blockers before changing anything

```sh
composer outdated --direct --major-only
composer why-not vendor/package 3.0          # alias: composer prohibits
composer why vendor/package                   # who requires it now
composer show vendor/package --all            # available versions and their requirements
```

`why-not` names every package or platform requirement (PHP version, extension) that blocks the target. For each blocker, find the first version of it that allows the target. If a blocker has no compatible release, stop and report.

## 3. Map breaking changes to this repo

For every major version crossed (e.g. 4 → 5 → 6, never skip reading one):

1. Read the package's `UPGRADE-<N>.md` / `UPGRADE.md`, `CHANGELOG.md` "BC breaks" section, or the official upgrade guide (Laravel "Upgrade Guide", Symfony `UPGRADE-x.y.md`, PHPUnit release announcements).
2. For each removed or changed class, method, config key or behavior, grep the repo:
   ```sh
   rg -n "OldClassName|->removedMethod\(|old_config_key" --type php -g '!vendor'
   ```
3. Keep only breaking changes that hit this repo, each with the files affected.
4. Before the major upgrade, fix deprecations on the current version first: run tests with deprecations shown (Symfony `SYMFONY_DEPRECATIONS_HELPER`, PHPUnit `--display-deprecations` on PHPUnit 10+, Laravel log channel `deprecations`).

## 4. Upgrade one package per branch

1. Branch: `upgrade/<package>-<major>`.
2. Change the constraint and update only that package and its needed dependents:
   ```sh
   composer require vendor/package:^3.0 --with-all-dependencies --no-update
   composer update vendor/package --with-all-dependencies
   ```
   Never run a blanket `composer update` across all packages. For a framework family (e.g. `symfony/*`), update the family together, nothing else.
3. Run Rector's matching set as a dry run when one exists (`rector/rector` with sets like `SymfonySetList`, `LevelSetList::UP_TO_PHP_82`, `PHPUnitSetList`; for Laravel the community `driftingly/rector-laravel` sets):
   ```sh
   vendor/bin/rector process src tests --dry-run
   ```
   Review the diff, then run without `--dry-run`. Rector covers mechanical changes only; behavior changes from the upgrade guide still need hand edits.
4. Apply hand edits for each mapped breaking change.
5. Commit with the breaking change named.

## 5. Verify after each step

```sh
composer validate --strict
vendor/bin/phpstan analyse            # at the project's configured level
vendor/bin/phpunit                    # or: vendor/bin/pest, php artisan test
```

Also run framework checks where they exist: `php bin/console lint:container` and `cache:clear` (Symfony), `php artisan config:cache` / `route:cache` (Laravel). Stop and report on the first new failure; do not pile further changes on a red build. Compare against a baseline run made on the main branch before the upgrade, so pre-existing failures are not blamed on it.

## Ask the user when

- A blocker needs a second package upgraded across a major (that is a separate upgrade; ask for the order).
- The target needs a higher PHP version than production runs.
- A breaking change alters behavior in a way that needs a product decision.

## Output

```
Package: vendor/package <from> → <to>  (PHP floor <x.y>)
## Blockers
| Blocker | Current | Needed | Resolution |
|---|---|---|---|
## Breaking changes affecting this repo
| Change (source) | Files | Fix applied |
|---|---|---|
## Results
Rector: <set> — <n files changed>
PHPStan: <level> — <errors before → after>
Tests: <passed/failed> (baseline <passed/failed>)
```
