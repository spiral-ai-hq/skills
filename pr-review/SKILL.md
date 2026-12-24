---
name: pr-review
description: Reviews a code change (a diff, a pull request, a branch or a set of files) against neutral rules for correctness, tests, security, performance and readability, and returns findings ranked by severity with file and line references. Use when someone asks to review a PR or merge request, check a diff before merging, audit a patch, give review comments, or asks "is this change safe to ship". Works with any language; reads the project's own conventions first.
---

# Code Review

Review a change the way a careful senior engineer would: find the real problems first, rank them, and say exactly where they are and how to fix them.

## When to use

- A pull request, merge request, patch file or `git diff` needs review.
- Someone wants a second look before merging or releasing.

## When not to use

- Pure style cleanup with no behavior question: run the project's formatter and linter instead.
- A formal security audit or compliance sign-off: this review can flag issues, but a qualified security reviewer must sign off.

## Before you start

1. Get the change itself. Prefer the exact diff:
   ```bash
   git fetch origin
   git diff --merge-base origin/main...HEAD   # or the PR's base branch
   gh pr diff <number>                         # GitHub
   ```
2. Read the stated intent: PR title, description, linked issue. A change can be correct code and still the wrong change.
3. Read the project's rules: `CONTRIBUTING.md`, lint configs, existing patterns in neighboring files. Judge against those, not personal taste.
4. Ask what is out of scope if the diff is large (generated files, lockfiles, vendored code).

## Workflow

1. **Map the change.** List files touched and group them: logic, tests, config, migrations, docs. Note anything risky: auth, payments, data deletion, concurrency, schema changes, public APIs.
2. **Read surrounding code, not just the hunks.** Open each changed function in full and its callers. Many bugs live in what the diff did not change (a caller that now gets `null`, a second code path left behind).
3. **Correctness.** For each change ask:
   - What inputs reach this? Empty, null, very large, unicode, negative, duplicate, concurrent.
   - Are errors handled or silently swallowed? Are resources closed on every path?
   - Off-by-one, wrong comparison, inverted condition, integer overflow, time zones, floating-point money.
   - Does behavior change for existing callers or stored data?
4. **Tests.**
   - Is there a test that fails without the change and passes with it?
   - Are edge cases and the error path covered? Are tests checking behavior or just mocks?
   - Run them if you can: the project's test command, scoped to touched packages.
5. **Security.** Check the usual entry points:
   - Untrusted input reaching SQL, shell, file paths, templates, deserializers, redirects (injection, path traversal, XSS, SSRF, open redirect).
   - Missing authorization checks on new endpoints or new object lookups (IDOR).
   - Secrets in code, logs or error messages; personal data logged.
   - New dependencies: are they maintained and pinned?
6. **Performance and operations.** N+1 queries, unbounded loops or result sets, missing indexes for new queries, blocking calls on hot paths, missing timeouts on network calls, migrations that lock large tables.
7. **Readability and design.** Naming, dead code, duplicated logic, comments that lie, functions doing too much. Keep these brief and lowest priority.
8. **Rank every finding** with this scale:
   - **Blocker:** wrong results, data loss, security hole, crash on a normal path.
   - **Major:** bug on an edge path, missing test for risky logic, performance cliff.
   - **Minor:** maintainability, unclear naming, small inefficiency.
   - **Nit:** optional style. Skip nits entirely if there are blockers.
9. **Verify each blocker and major** before reporting: trace the code path or write a quick failing test. Drop anything you cannot support.

## Checks / Common mistakes

- Do not report "possible" issues you have not traced. False positives cost the author time and trust.
- Do not restate the diff back to the author.
- Do not demand rewrites to your preferred style when the project already has a convention.
- Check that the PR does what its description says, and nothing extra slipped in.
- Lockfile and generated-file changes: confirm they match the source change, do not review them line by line.
- If you could not run the tests, say so plainly.

## Output

A short report:

```
Summary: <one or two sentences: what the change does, overall verdict>
Verdict: approve | approve with changes | request changes

Blocker
- path/to/file.py:42 - <problem>. <why it matters>. Fix: <concrete suggestion>.

Major
- ...

Minor
- ...

Not checked: <anything you could not run or read>
```

Each finding names a file and line, the failing input or scenario, and a concrete fix. Keep the list short: the top issues, not every observation.
