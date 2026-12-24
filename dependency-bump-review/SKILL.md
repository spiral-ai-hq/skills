---
name: dependency-bump-review
description: Reviews a Renovate or Dependabot pull request by reading what actually changed between the old and new package versions, finding affected call sites and giving a merge or hold verdict per package. Use when the user says "review this Dependabot PR", "is this Renovate bump safe", "can I merge this dependency upgrade", or shares a PR that only changes package.json, a lockfile, requirements, go.mod, Cargo.toml or Gemfile.
---

# Dependency bump review

Use this for a bot-opened (or hand-made) PR whose main change is a dependency version.

## Inputs

- The PR number or diff. With GitHub CLI: `gh pr view <n> --json title,body,files,headRefName` and `gh pr diff <n>`.
- Network access to the package registry and the package's source repository. Without it, use the release notes the bot pasted into the PR body and say the review is limited to them.

## Steps

1. **List what moved.** Read the manifest and lockfile diff and build a list of every package with from → to version, and whether it is direct (in the manifest) or transitive (lockfile only).
   - npm: `package.json` + `package-lock.json` / `pnpm-lock.yaml` / `yarn.lock`. Why a transitive package is present: `npm explain <pkg>`, `pnpm why <pkg>`, `yarn why <pkg>`.
   - Python: `requirements*.txt`, `pyproject.toml` + `poetry.lock` / `uv.lock`. Why: `pipdeptree -r -p <pkg>` if installed.
   - Go: `go.mod` + `go.sum`. Why: `go mod why -m <module>`.
   - Rust: `Cargo.toml` + `Cargo.lock`. Why: `cargo tree -i <crate>`.
   - Ruby: `Gemfile` + `Gemfile.lock`.
   Classify each jump by Semantic Versioning 2.0.0: major, minor, patch. Note that for `0.x` versions a minor bump may break the API.
2. **Read the changes between the two versions** for every direct bump. In order of preference:
   - The project's `CHANGELOG.md` / `CHANGES` / `HISTORY` at the new tag, read from the old version's entry up to the new one.
   - GitHub releases: `gh release list -R <owner>/<repo>` then `gh release view <tag> -R <owner>/<repo>` for each tag in the range.
   - The code diff when notes are thin: `gh api repos/<owner>/<repo>/compare/<old_tag>...<new_tag> --jq '.commits[].commit.message'`, or for npm `npm diff --diff=<pkg>@<old> --diff=<pkg>@<new>`.
   - Find the repository with `npm view <pkg> repository.url`, the PyPI JSON API (`https://pypi.org/pypi/<pkg>/json`, `info.project_urls`), or `cargo info <crate>`.
   Summarise into three lists: **breaking changes**, **deprecations**, **security fixes** (with GHSA or CVE ids exactly as published; check `https://osv.dev` or `gh api /advisories?affects=<pkg>` and never invent an id).
3. **Find affected code.** For each API the notes mark as changed, renamed or removed, search the repo and list `file:line` hits, for example `rg -n "from 'pkg'|require\('pkg'\)" ` then `rg -n "\bremovedFunction\b"`. Also check config files the package reads (for example `.eslintrc*`, `jest.config.*`, `tsconfig.json`). Zero hits is a finding: say so.
4. **Check supply-chain signals** for each changed package, direct or transitive:
   - Major-version jump.
   - New or changed install scripts: `npm view <pkg>@<new> scripts` and compare `preinstall`, `install`, `postinstall` with `<old>`. In the lockfile, `hasInstallScript: true` appearing is a flag.
   - Publisher or maintainers changed: `npm view <pkg>@<old> maintainers` vs `@<new>`; on PyPI compare the release uploader on the project's release history page.
   - Package renamed, deprecated or moved: `npm view <pkg> deprecated`; a lockfile `resolved` URL pointing at a different registry or a git URL.
   - A transitive package that is new to the lockfile entirely.
5. **Check CI.** `gh pr checks <n>`. A green build only counts as proof if tests exercise the package. Find tests that import it (`rg -l "<pkg>" -g '*test*' -g '*spec*'`). If none do, say "CI green but untested for this package".
6. **Decide per package.**
   - **Merge**: patch/minor, no breaking change touching our code, no supply-chain flag, CI covers it.
   - **Merge after change**: name the exact code change (file:line, old call → new call).
   - **Hold**: a supply-chain flag that a person must check, a breaking change with no clear migration, or a release yanked or flagged after publication. Say what would clear the hold.

If the PR groups many packages, review the direct ones fully and the transitive ones only for step 4 flags.

## When to ask the user

- No PR number, branch or diff given: ask which PR.
- The package's repository or changelog cannot be reached: ask whether to proceed on the bot's pasted notes alone, and mark the verdict "limited review".
- A private registry package: ask where its release notes live.

## Rules

- Never mark a major-version bump "Merge" without reading its notes.
- Quote advisory ids and version numbers only from the source; if a source is missing, write "not found", never a guess.
- Do not run install scripts to check them; read them with `npm view` or from the tarball (`npm pack <pkg>@<new>` then `tar -xzf` and read `package.json`).

## Output

**PR #<n>**: <k> packages (<d> direct, <t> transitive). Overall: Merge / Merge after changes / Hold.

| Package | From → To | Type | Direct? | Breaking changes that touch us | Security fixes | Flags | Verdict |
|---|---|---|---|---|---|---|---|
| `axios` | 1.6.8 → 1.7.4 | minor | Direct | none found | GHSA-xxxx (as published) | none | Merge |

Then for each package that is not a plain Merge:
- **What changed:** 1-3 bullets from the notes, with a link to the release or changelog.
- **Where we use it:** `path/file.ts:42`, ...
- **Required change or hold reason.**

Finish with **CI coverage**: which checks ran, and which bumped packages no test exercises.
