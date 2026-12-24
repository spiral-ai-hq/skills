---
name: storybook
description: Writes Storybook stories in Component Story Format 3 for a component library, with args, argTypes and controls, decorators, parameters, autodocs, play functions that drive the component with userEvent and assert with expect, and runs them as interaction tests in CI. Use when a user asks to add or fix Storybook stories, write .stories.tsx or .stories.ts files, set up controls, write play functions or interaction tests, mock data or providers for stories, or upgrade story syntax to CSF3.
---

# Storybook Stories and Interaction Tests

Writes stories that document each component state and double as automated tests.

## When to use

- Adding stories for new or untested components.
- Making controls useful (typed args, sensible argTypes).
- Writing play functions and running them as tests in CI.

## When not to use

- Full end-to-end flows across pages and a backend; use Playwright or Cypress.
- Pixel diff testing alone; see a visual regression setup (it can run on top of stories).

## Before you start

- Check the Storybook version: `npx storybook --version` or the `storybook` entry in `package.json`. Import paths changed between major versions (for example, Storybook 9 moved test utilities to `storybook/test` and framework types to the framework package, such as `@storybook/react-vite`). Read the "Migration guide" in the Storybook docs for the installed version and match its imports.
- Find the framework (React, Vue, Angular, Svelte, Web Components) and builder (Vite or Webpack) in `.storybook/main.*`.
- Look at two existing stories and follow their folder layout, naming and decorators.
- If Storybook is not installed: `npx storybook@latest init`.

## Workflow

### 1. One file per component

`Button.stories.tsx` next to `Button.tsx`. CSF3 shape (React shown; replace the types import with the one for the installed framework and version):

```tsx
import type { Meta, StoryObj } from "@storybook/react-vite";
import { fn, expect } from "storybook/test";
import { Button } from "./Button";

const meta = {
  title: "Components/Button",
  component: Button,
  tags: ["autodocs"],
  args: { children: "Save", onClick: fn() },
  argTypes: {
    variant: { control: "select", options: ["primary", "secondary", "danger"] },
    size: { control: "radio", options: ["sm", "md", "lg"] },
  },
} satisfies Meta<typeof Button>;

export default meta;
type Story = StoryObj<typeof meta>;

export const Primary: Story = { args: { variant: "primary" } };
export const Disabled: Story = { args: { disabled: true } };
```

### 2. Cover the states that matter

For each component: default, every variant, disabled, loading, empty, error, long text, and narrow viewport if layout changes. One story per state; names say the state.

### 3. Args and controls

- Put shared defaults in `meta.args`; stories only override what differs.
- Pass event handlers as `fn()` so they show in the Actions panel and can be asserted.
- Hide props that do not make sense as controls: `argTypes: { ref: { table: { disable: true } } }`.
- Do not pass non-serializable values (functions, class instances) as controls; set them in `args` or a `render` function.

### 4. Decorators and providers

Wrap stories that need context (theme, router, i18n, store, query client) with a decorator, globally in `.storybook/preview.tsx` or per story file:

```tsx
decorators: [(Story) => <ThemeProvider theme={light}><Story /></ThemeProvider>],
```

Mock network calls with Mock Service Worker (the `msw-storybook-addon` package) or by passing data as props; do not call real APIs from stories.

### 5. Play functions

```tsx
export const SubmitsForm: Story = {
  play: async ({ canvas, userEvent, args }) => {
    await userEvent.type(canvas.getByLabelText("Email"), "a@example.com");
    await userEvent.click(canvas.getByRole("button", { name: "Save" }));
    await expect(args.onSubmit).toHaveBeenCalled();
  },
};
```

In older versions the play context has `canvasElement` instead of `canvas`; use `const canvas = within(canvasElement)` with `within` and `userEvent` imported from the version's test package. Query by role and label, as Testing Library recommends. Await every `userEvent` call and every `expect`.

### 6. Run stories as tests

- Storybook 8.5 and later can run stories as Vitest tests with the Vitest addon (`npx storybook add @storybook/addon-vitest` on Storybook 9). Check the "Testing" docs for the installed version.
- Older setups use the test runner: `npx test-storybook` against a running or built Storybook.
- In CI: build with `npx storybook build`, then run the tests. Fail the job on any failing story.

## Checks

- `npx storybook dev` starts with no console errors; every new story renders.
- Each play function passes in the Interactions panel and in the CI run.
- Controls change the component as expected.
- Story titles fit the existing sidebar tree.
- No real secrets, user data or production URLs in story args or mocks.

## Common mistakes

- Mixing imports from two Storybook major versions.
- Forgetting `await` in play functions, which makes tests pass falsely.
- Querying by CSS class or test ID when a role or label exists.
- Putting app-wide providers in each story instead of `preview`.
- Snapshotting random data; seed it or use fixed fixtures.

## Output

- The new or updated `.stories.*` files and any `preview` changes.
- The command used to run the tests and its result.
- A list of components or states still without stories.
