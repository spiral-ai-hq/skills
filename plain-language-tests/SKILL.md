---
name: plain-language-tests
description: Writes simple automated tests for an app, such as unit tests with Vitest, Jest or pytest and end-to-end browser tests with Playwright, names them in plain sentences, and explains what each test checks, why it matters and what a failure means to someone who does not code. Use when a non-technical founder or vibe coder asks to add tests, check that sign-up or checkout still works after changes, understand what existing tests do, or get a plain-English test report.
---

# Plain-Language Tests

Adds a small set of tests that protect the app's most important flows, and explains them so a non-coder can read the results.

## When to use

- The user builds with AI tools and things keep breaking after changes.
- The user wants to know what existing tests cover, in plain words.
- Before launch, to protect sign-up, login, payment and the core feature.

## When not to use

- Full test strategy for a large engineering team; this is a starter set.
- Performance, load or security testing.

## Before you start

- Look at the project: `package.json` (framework, existing test scripts), `requirements.txt` or `pyproject.toml`, existing `tests/` folders. Reuse the test tool already present.
- Ask the user, in plain words: "What are the three things that must never break?" Usually sign-up or login, the main action, and payment.
- Ask whether there is a test account and a safe test environment. Tests must never charge real cards or email real customers. Use test keys and test data only.

## Choosing tools

- JavaScript or TypeScript web app: Vitest (Vite projects) or Jest for logic; Playwright for clicking through the app in a real browser.
- Python: pytest.
- Set up Playwright with `npm init playwright@latest`, which adds a config and example test.

## Workflow

1. **List the flows** as plain sentences, three to eight of them:
   - "A new visitor can create an account."
   - "A signed-in user can create a project and see it in the list."
   - "The price shown at checkout matches the cart total."
2. **Write one test per sentence**, using the sentence as the test name:
   ```ts
   import { test, expect } from '@playwright/test';

   test('a new visitor can create an account', async ({ page }) => {
     await page.goto('/signup');
     await page.getByLabel('Email').fill(`test+${Date.now()}@example.com`);
     await page.getByLabel('Password').fill('a-strong-test-password');
     await page.getByRole('button', { name: 'Sign up' }).click();
     await expect(page.getByText('Welcome')).toBeVisible();
   });
   ```
   ```ts
   import { describe, it, expect } from 'vitest';
   import { cartTotal } from '../src/cart';

   describe('cart total', () => {
     it('adds item prices times quantities', () => {
       expect(cartTotal([{ price: 10, qty: 2 }, { price: 5, qty: 1 }])).toBe(25);
     });
   });
   ```
   Prefer selectors a person would use (labels, button text) over CSS classes.
3. **Add a comment block** above each test with three lines: what it checks, why it matters, what a failure probably means.
4. **Add scripts** to `package.json` so running is one command, for example `"test": "vitest run"` and `"test:e2e": "playwright test"`.
5. **Run them** (`npm test`, `npx playwright test`, or `pytest`). Fix flaky waits by waiting for visible text, not fixed sleeps.
6. **Prove each test can fail.** Temporarily break the thing it checks (or change the expected value), confirm the test fails, then restore it. A test that never fails protects nothing.
7. **Explain results** in a table the user can read.

## Checks / Common mistakes

- Tests that depend on each other or on existing data break randomly. Each test creates what it needs.
- Never put real passwords or API keys in test files; use environment variables and test accounts.
- Do not test third-party services directly; check that the app shows the right result.
- Keep the set small; slow, broken tests get ignored.
- If the user uses CI (for example GitHub Actions), offer a workflow that runs tests on each push, and explain it in one paragraph.

## Output

1. The test files and any config or script changes.
2. A plain-language table:

   | Test | What it checks | Why it matters | If it fails |
   |---|---|---|---|

3. How to run the tests (one command) and how to read pass and fail output.
4. The latest run result, with any failures explained without jargon.
