---
name: cypress-tests
description: Writes, runs and fixes Cypress end-to-end and component tests, covering stable selectors, cy.intercept network stubs and waits, cy.session login caching, component mounting, retries and flaky test diagnosis. Use when a user asks to add a Cypress test, fix a failing or flaky Cypress spec, stub an API in Cypress, set up cypress.config.js or cypress.config.ts, mount a React or Vue component with cy.mount, or run Cypress in CI.
---

# Cypress Tests

Write Cypress tests that pass for the right reason and keep passing in CI.

## When to use
- New end-to-end or component specs in a project that uses Cypress.
- A spec fails or flakes locally or in CI.
- Network stubbing, fixtures, login setup, CI configuration.

## When not to use
- The project uses Playwright, WebdriverIO or another runner. Follow that tool instead of adding Cypress.
- Pure unit tests of functions with no DOM. A unit test runner is a better fit.

## Before you start
1. Check the installed version: `npx cypress version`, and read `cypress.config.js` or `.ts`. Config keys and some commands changed across major versions, so check the Cypress changelog for the installed one.
2. Find existing patterns: `cypress/support/e2e.*`, `cypress/support/component.*`, custom commands in `cypress/support/commands.*`, fixtures in `cypress/fixtures/`.
3. Ask how the app is started for tests (dev server URL, `baseUrl`), and how test users and data are seeded.
4. For a flaky test, get the failing CI log, screenshot and video if recorded.

## Workflow
1. Selectors. Prefer `data-cy` or `data-testid` attributes. Add one to the app if needed. Avoid CSS classes, nth-child and long text that changes. `cy.contains('button', 'Save')` is fine for user-visible labels that are stable.
2. Structure a spec:

```js
describe('checkout', () => {
  beforeEach(() => {
    cy.intercept('GET', '/api/cart', { fixture: 'cart.json' }).as('getCart')
    cy.login('buyer@example.test')         // custom command using cy.session
    cy.visit('/checkout')
    cy.wait('@getCart')
  })

  it('submits the order', () => {
    cy.intercept('POST', '/api/orders', { statusCode: 201, body: { id: 'o1' } }).as('createOrder')
    cy.get('[data-cy=place-order]').click()
    cy.wait('@createOrder').its('request.body').should('include', { total: 42 })
    cy.get('[data-cy=order-confirmation]').should('contain', 'o1')
  })
})
```

3. Login with `cy.session` so it runs once per spec and is cached:

```js
Cypress.Commands.add('login', (email) => {
  cy.session(email, () => {
    cy.request('POST', '/api/test/login', { email })   // use the app's real test login route
  })
})
```

   Prefer a programmatic login through `cy.request` over clicking through the UI in every test.
4. Network. Use `cy.intercept` with an alias and `cy.wait('@alias')` instead of `cy.wait(ms)`. Stub third-party and slow endpoints. Keep at least one test per critical flow that hits the real backend.
5. Component tests. Run with `npx cypress open --component`. Mount with `cy.mount(<Comp prop="x" />)` after the framework mount command is registered in `cypress/support/component.*`.
6. Run headless: `npx cypress run --spec "cypress/e2e/checkout.cy.js" --browser chrome`. Use `--e2e` or `--component` to pick the testing type.
7. Retries in config, for CI only, as a safety net and not as a fix:

```js
retries: { runMode: 2, openMode: 0 }
```

## Fixing flaky tests
- Read the command log at the failing step. Most flake is a race between an action and an async render or request.
- Replace fixed waits with an assertion that retries (`.should(...)`) or a wait on an intercepted alias.
- Do not store element references in variables across re-renders. Re-query with `cy.get`.
- Avoid chaining actions after an action that re-renders the element. Split the chain and re-query.
- Check for test order dependence: run the spec alone and with `--spec` across the folder. Tests must not depend on data created by earlier tests.
- Animation and detached DOM errors: wait for a visible stable state or disable animations in the test build.
- `cy.then` callbacks do not retry. Move checks into `.should(cb)` when they must retry.

## Checks / Common mistakes
- Each test seeds or stubs its own data.
- No `cy.wait(<number>)` left in new code unless documented.
- Assertions check what the user sees or what the request sent, not internal state.
- `async/await` does not work with Cypress commands. Use the command chain.
- Run the changed spec at least three times headless before calling a flake fixed, and say how many runs passed.
- Do not commit `.only`.

## Output
- The new or changed spec files and any support or config changes.
- The exact command used to run them and the pass result.
- For a flake fix: the cause found and why the change removes it.
