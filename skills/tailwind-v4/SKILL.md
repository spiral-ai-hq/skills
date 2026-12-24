---
name: tailwind-v4
description: Configures and uses Tailwind CSS v4 with its CSS-first setup, including the @import "tailwindcss" entry, @theme design tokens, @plugin, @source, @utility and @custom-variant directives, the Vite and PostCSS plugins, dark mode, and upgrading a project from Tailwind v3 with the official upgrade tool and the renamed utilities. Use when a user mentions Tailwind 4, tailwind.config.js migration, @theme, theme variables, Tailwind plugins like typography or forms, utilities not applying after an upgrade, or setting up Tailwind in Vite, Next.js or another bundler.
---

# Tailwind CSS v4

Sets up Tailwind v4 the CSS-first way and moves v3 projects over without silent style regressions.

## When to use

- New project on Tailwind v4, or adding Tailwind to an existing build.
- Defining brand tokens (colors, fonts, spacing, breakpoints) in CSS.
- Upgrading from v3, or fixing classes that broke after the upgrade.

## When not to use

- Projects pinned to v3 that must support older browsers. v4 targets modern browsers (Safari 16.4+, Chrome 111+, Firefox 128+ per the upgrade guide). Stay on v3.4 if older browsers are required.

## Before you start

- Check the installed version: `npm ls tailwindcss`.
- Find the build tool (Vite, Next.js, PostCSS, plain CLI) and the main CSS file.
- For upgrades: a clean git working tree, Node.js 20 or newer for the upgrade tool, and a way to view key pages before and after.
- Read the current "Upgrade guide" and "Installation" pages on tailwindcss.com; minor versions add directives.

## Workflow

### 1. Install

Pick one integration:

```bash
# Vite
npm install tailwindcss @tailwindcss/vite
# PostCSS (Next.js and others)
npm install tailwindcss @tailwindcss/postcss
# Standalone CLI
npm install tailwindcss @tailwindcss/cli
npx @tailwindcss/cli -i ./src/input.css -o ./dist/output.css --watch
```

Vite config: `import tailwindcss from "@tailwindcss/vite"` and add `tailwindcss()` to `plugins`.
PostCSS config: `export default { plugins: { "@tailwindcss/postcss": {} } }`. In v4, `postcss-import` and `autoprefixer` are no longer needed.

### 2. Main CSS file

```css
@import "tailwindcss";

@theme {
  --color-brand-500: oklch(0.62 0.19 255);
  --color-brand-700: oklch(0.48 0.17 255);
  --font-display: "Inter", sans-serif;
  --breakpoint-3xl: 120rem;
}
```

Each theme variable creates utilities from its namespace: `--color-*` gives `bg-brand-500`, `text-brand-700`; `--font-*` gives `font-display`; `--breakpoint-*` gives the `3xl:` variant. Theme values are also emitted as CSS variables, so use `var(--color-brand-500)` in custom CSS.

- Replace a whole namespace: `--color-*: initial;` then define your own.
- Use `@theme inline { ... }` when a token refers to another variable.

### 3. Content detection

v4 finds class names automatically and skips files in `.gitignore`. Add sources it misses (for example a UI package in `node_modules`):

```css
@source "../node_modules/@acme/ui";
```

### 4. Plugins, custom utilities and variants

```css
@plugin "@tailwindcss/typography";
@plugin "@tailwindcss/forms";

@utility content-auto {
  content-visibility: auto;
}

@custom-variant dark (&:where(.dark, .dark *));
```

By default `dark:` follows `prefers-color-scheme`; the `@custom-variant` line above switches it to a `.dark` class.

A legacy JavaScript config still works if loaded explicitly: `@config "../tailwind.config.js";`. Some v3 options (for example `corePlugins`, `safelist`, `separator`) are not supported; check the upgrade guide.

### 5. Component styles

In Vue, Svelte or CSS modules `<style>` blocks, `@apply` needs the theme in scope:

```css
@reference "../app.css";
.btn { @apply rounded-md bg-brand-500 px-3 py-2; }
```

Prefer utilities in markup or the `@utility` directive over many `@apply` rules.

### 6. Upgrade from v3

1. Commit, then run `npx @tailwindcss/upgrade` on a new branch.
2. Review the diff: it moves config into CSS, updates dependencies and renames classes in templates.
3. Fix what it cannot do (dynamic class names built from strings, classes in JavaScript data, plugin code).

Key renames and behavior changes in v4:

| v3 | v4 |
|---|---|
| `shadow-sm`, `shadow` | `shadow-xs`, `shadow-sm` |
| `rounded-sm`, `rounded` | `rounded-xs`, `rounded-sm` |
| `blur-sm`, `blur` | `blur-xs`, `blur-sm` |
| `outline-none` | `outline-hidden` |
| `ring` (3px) | `ring-3`; bare `ring` is now 1px |
| `bg-opacity-50` | `bg-black/50` |
| `!font-bold` | `font-bold!` |
| `bg-[--brand]` | `bg-(--brand)` |
| `@tailwind base; ...` | `@import "tailwindcss";` |
| `theme(colors.red.500)` | `var(--color-red-500)` |

Other changes: default border and divide color is `currentColor` (add a color explicitly); `hover:` applies only on devices that support hover; `space-x-*` and `space-y-*` selectors changed (prefer `gap` in flex and grid); prefixes are written as `@import "tailwindcss" prefix(tw);` and used as `tw:flex`.

## Checks

- Build passes and the output CSS contains the expected custom utilities (search the built file for `brand-500`).
- Compare key pages before and after the upgrade with screenshots; borders, shadows, rings and spacing are the usual regressions.
- No leftover `@tailwind` directives or unused `tailwind.config.js` unless loaded with `@config`.
- Dynamic class names are complete strings in source (`"bg-red-500"`, not `` `bg-${color}-500` ``).

## Output

- The changed config and CSS files, with a short list of manual fixes made.
- Any classes or plugins that need the user's decision, and pages to check visually.
