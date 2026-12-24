---
name: motion-react
description: Builds React animations with Motion (the library formerly called Framer Motion), covering motion components, variants and staggered children, gestures, layout and shared layout animations with layoutId, exit animations with AnimatePresence, scroll linked effects, reduced motion support, bundle size with LazyMotion, and use in Next.js server components. Use when the user asks to animate a React or Next.js component, add enter or exit transitions, animate a list or modal, migrate from framer-motion imports to motion/react, or respect prefers-reduced-motion.
---

# Motion for React

Add animations to React apps with Motion that are smooth, interruptible and respectful of reduced motion settings.

## When to use

- Enter, exit, hover, tap and drag animations in React.
- Layout changes (reordering, expanding cards, shared element transitions).
- Scroll linked effects.

## When not to use

- Pure CSS transitions are enough (a simple hover color change).
- React Native; Motion for React targets the DOM.

## Before you start

- Check `package.json`. New projects install `motion` and import from `motion/react`. Older projects use `framer-motion`; the API is largely the same. Read the Motion upgrade guide on motion.dev before migrating a large codebase.
- Ask for the React and framework versions (Next.js App Router needs client components).

## Workflow

1. Install and import:

```bash
npm install motion
```

```tsx
import { motion, AnimatePresence } from "motion/react";
```

   Migration from framer-motion: replace `"framer-motion"` imports with `"motion/react"`, then run the type checker.
2. Basic animation: `initial`, `animate`, `transition`.

```tsx
<motion.div
  initial={{ opacity: 0, y: 8 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.2, ease: "easeOut" }}
/>
```

3. Variants and stagger, for lists:

```tsx
const list = {
  hidden: { opacity: 0 },
  show: { opacity: 1, transition: { staggerChildren: 0.05 } },
};
const item = { hidden: { opacity: 0, y: 6 }, show: { opacity: 1, y: 0 } };

<motion.ul variants={list} initial="hidden" animate="show">
  {items.map((i) => <motion.li key={i.id} variants={item}>{i.label}</motion.li>)}
</motion.ul>
```

   Children inherit the parent's variant names, so they only need `variants`.
4. Exit animations: wrap conditionally rendered elements in `AnimatePresence`, give each direct child a stable `key`, and set `exit`.

```tsx
<AnimatePresence>
  {open && (
    <motion.div key="modal" initial={{ opacity: 0 }} animate={{ opacity: 1 }}
                exit={{ opacity: 0 }} />
  )}
</AnimatePresence>
```

   Use `mode="wait"` when one element should leave before the next enters (route or step changes).
5. Layout animations: add `layout` to animate size and position changes caused by React re-renders. Use the same `layoutId` on two elements to animate between them (tabs underline, card to modal). Wrap independent groups in `LayoutGroup` if they affect each other.
6. Gestures: `whileHover`, `whileTap`, `whileFocus`, `drag` with `dragConstraints`. Keep gesture feedback short (around 100 to 200 ms).
7. Scroll: `const { scrollYProgress } = useScroll();` then `const scaleX = useTransform(scrollYProgress, [0, 1], [0, 1]);` and pass `style={{ scaleX }}`. Use `whileInView` with `viewport={{ once: true }}` for reveal on scroll.
8. Reduced motion: wrap the app in `<MotionConfig reducedMotion="user">` so transform and layout animations are turned off for users who ask, or branch with `useReducedMotion()` and replace movement with a fade.
9. Bundle size: use `LazyMotion` with `features={domAnimation}` and the `m` component instead of `motion` where size matters. Check the Motion docs for the current feature bundles.
10. Next.js App Router: motion components need the client. Add `"use client"` to the file, or import from `motion/react-client` in server components as the Motion docs describe.

## Checks / Common mistakes

- Animate `transform` and `opacity` where possible; animating `width`, `height` or `top` causes layout work. Use `layout` instead.
- Missing or unstable `key` inside `AnimatePresence`, so exits never run.
- `AnimatePresence` placed inside the conditional instead of around it.
- Index keys on reorderable lists break layout animations.
- Animations that block input or run on every render; keep `animate` values stable.
- Check in the browser with the OS reduced motion setting on and off, and on a low powered device profile in DevTools.

## Output

- The component code, the packages and versions assumed, and how reduced motion is handled.
