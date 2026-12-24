---
name: visual-regression
description: Sets up and runs visual regression tests with Playwright screenshot assertions (toHaveScreenshot) to compare pages and components between commits or branches, keeps baselines stable with masking, disabled animations and a pinned Docker image, and reports which screens changed and by how much. Use when a user asks for screenshot testing, visual diffs, pixel comparison, catching CSS regressions, comparing a branch against main, updating baselines or snapshots, or reviewing the Playwright HTML report for image diffs.
---

# Visual Regression with Playwright

Captures screenshots of pages and components, compares them against baselines from a reference commit, and reports what moved.

## When to use

- Checking a CSS, design-token or dependency change did not break other screens.
- Comparing a feature branch with `main` before review.
- Adding screenshot checks to CI for key pages or Storybook stories.

## When not to use

- Testing behavior (clicks, data, routing); use functional assertions.
- Pages whose content changes on every load and cannot be mocked or masked.

## Before you start

- Check `@playwright/test` is installed (`npx playwright --version`) or add it: `npm init playwright@latest`.
- Get the list of URLs or stories to cover, the viewports, and how to start the app locally.
- Decide where baselines come from: committed to the repo, or generated fresh from the base commit on each run.
- Screenshots depend on OS, browser version and fonts. Plan to run baseline and comparison in the same environment, ideally the official Playwright Docker image whose tag matches the installed Playwright version (see "Docker" in the Playwright docs).
- Use test accounts and seeded data. Do not capture screens that show real customer data; screenshots end up in reports and artifacts.

## Workflow

### 1. Config

In `playwright.config.ts`:

```ts
import { defineConfig, devices } from "@playwright/test";
export default defineConfig({
  testDir: "./visual",
  use: { baseURL: "http://localhost:3000" },
  webServer: { command: "npm run start", url: "http://localhost:3000", reuseExistingServer: true },
  expect: {
    toHaveScreenshot: { maxDiffPixelRatio: 0.01, animations: "disabled", caret: "hide" },
  },
  projects: [
    { name: "desktop", use: { ...devices["Desktop Chrome"] } },
    { name: "mobile", use: { ...devices["Pixel 7"] } },
  ],
});
```

### 2. Tests

```ts
import { test, expect } from "@playwright/test";

const pages = ["/", "/pricing", "/settings"];
for (const path of pages) {
  test(`visual ${path}`, async ({ page }) => {
    await page.goto(path);
    await page.waitForLoadState("networkidle");
    await expect(page).toHaveScreenshot({
      fullPage: true,
      mask: [page.locator("[data-testid=clock]"), page.locator(".avatar")],
    });
  });
}
```

- Component level: `await expect(page.locator(".card")).toHaveScreenshot()`.
- Storybook: visit `/iframe.html?id=<story-id>&viewMode=story` on a built Storybook for each story ID (read the IDs from `index.json` in the build output).
- Hide unstable areas with `mask` or the `stylePath` option (a CSS file applied only during the screenshot).
- Freeze time with `page.clock` and mock network calls with `page.route` so data is fixed.

### 3. Generate baselines from the reference commit

```bash
git worktree add ../base main
cd ../base && npm ci && npx playwright test --update-snapshots
```

Copy the generated snapshot folders (`<spec>.ts-snapshots/`) into the branch checkout, or commit them on `main` as the accepted baselines. File names include the project and platform (for example a `-desktop-linux.png` suffix), so baselines made on macOS do not match runs on Linux.

### 4. Compare the branch

```bash
npx playwright test
npx playwright show-report
```

Failed comparisons write expected, actual and diff images to `test-results/` and show them in the HTML report with a slider.

### 5. Report what moved

For each failed test, record: page or component, viewport, the diff image, the size of the change (the error message gives the pixel count and ratio), and a one-line cause (for example, "button padding grew 4px"). Group by cause. Separate intended changes from regressions.

### 6. Accept intended changes

Only after the user confirms a change is intended: `npx playwright test --update-snapshots` (optionally with `--grep` for the affected tests), and commit the new baselines with a message naming the change.

## Checks

- Run the suite twice without code changes; it must pass both times. If not, find the flaky area and mask or stabilize it.
- Baseline and comparison ran in the same Docker image or OS and browser version.
- Web fonts finished loading before capture (`await page.evaluate(() => document.fonts.ready)`).
- Thresholds are tight enough to catch a 1 to 2 pixel shift on key components; loose thresholds hide real regressions.
- Screenshots contain no personal data or secrets.

## Common mistakes

- Updating snapshots to make CI green without reviewing the diffs.
- Generating baselines on a laptop and comparing in Linux CI.
- Full-page shots of long pages with lazy-loaded images that have not loaded yet.
- Leaving animations, carets, dates or random data unmasked.

## Output

- The config and test files added or changed.
- A change report: table of changed screens with diff images (paths or report link), size of change and cause, split into intended and unintended.
- Commands to reproduce and to accept the baselines.
