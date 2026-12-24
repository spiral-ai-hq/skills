---
name: power-automate-flows
description: Designs, builds and debugs Microsoft Power Automate cloud flows. Covers choosing automated, instant and scheduled triggers, trigger conditions, workflow expression language (triggerBody, body, outputs, items, variables, coalesce, formatDateTime), Apply to each and concurrency, try/catch/finally with Scopes and Configure run after, retry policies, pagination, and packaging flows in solutions with connection references and environment variables. Use when someone asks to build or fix a Power Automate flow, write a flow expression, handle errors in a flow, read a failed run, or move flows between environments.
---

# Power Automate Cloud Flows

Builds and fixes cloud flows that are reliable, readable and movable between environments.

## When to use / When not to use

- Use for: cloud flows (automated, instant, scheduled), expressions, error handling, solution packaging, run failure analysis.
- Not for: Power Automate Desktop (RPA) flows in depth, Logic Apps Standard workflows (similar language, different hosting), or Power Apps formulas (Power Fx is a different language).

## Before you start

- Ask for the trigger event, the systems involved (SharePoint, Outlook, Teams, Dataverse, HTTP), expected volume and the license type. Some connectors are premium; check the user's licensing with their admin rather than assuming.
- For debugging, ask for the run history: the failed action, its inputs and outputs (from the run view), and the error message. Ask the user to remove personal data before sharing.
- Ask whether the flow is in a solution and which environments it must move through (dev, test, prod).

## Workflow

1. **Pick the trigger.** Automated (an event, such as "When an item is created"), instant (button, Power Apps, Teams), or scheduled (Recurrence). Add **trigger conditions** in the trigger settings so the flow does not run for events it ignores, for example `@equals(triggerOutputs()?['body/Status/Value'], 'Approved')`.
2. **Name every action** clearly before writing expressions ("Get_manager", not "Get user profile (V2) 3"). Expressions refer to action names with spaces turned into underscores, so renaming later breaks them.
3. **Write expressions.** Common functions:
   - Data: `triggerBody()?['Title']`, `body('Get_item')?['Email']`, `outputs('Compose')`, `items('Apply_to_each')?['ID']`, `variables('count')`.
   - Safe access: use `?[...]` and `coalesce(x, 'default')` to avoid null errors.
   - Dates: `utcNow()`, `addDays(utcNow(), 7)`, `formatDateTime(utcNow(), 'yyyy-MM-dd')`, `convertTimeZone(utcNow(), 'UTC', 'Eastern Standard Time')`.
   - Logic: `if(equals(a, b), 'x', 'y')`, `and()`, `or()`, `not()`, `empty()`, `contains()`.
   - Arrays: `length()`, `first()`, `union()`, `join()`. Use Filter array and Select actions instead of loops where possible.
   Check the "Reference guide to workflow expression functions" in Microsoft Learn for exact signatures.
4. **Loops.** Apply to each runs one at a time by default. Turn on concurrency in its settings only when iterations are independent, and never with "Set variable" inside (variables are shared). Use Compose inside parallel loops.
5. **Pagination and thresholds.** List actions (SharePoint Get items, Dataverse List rows) return a limited page by default. Turn on Pagination in settings with a threshold, or use the action's row count and paging options. Use OData filter queries to fetch less.
6. **Error handling with Scopes.**
   - Scope "Try" holds the main actions.
   - Scope "Catch" runs after Try with Configure run after set to "has failed" and "has timed out".
   - Scope "Finally" runs after Catch on all outcomes if needed.
   - In Catch, get failure details: `filter` the result of `result('Try')` for items where `status` is `Failed`, then log the error and the run link built from `workflow()?['tags']?['environmentName']` and `workflow()?['run']?['name']`.
   - End the Catch with a Terminate action set to Failed so the run shows as failed.
7. **Retries.** HTTP and many connector actions have a retry policy in settings (default, exponential, fixed, none). Keep default for throttling (429) and transient errors; set none for calls that are not safe to repeat.
8. **Solutions and ALM.** Build in a solution from the start. Use **connection references** instead of personal connections, and **environment variables** for URLs, list names and email addresses. Move with managed solutions to test and prod. The Power Platform CLI can export and import (`pac solution export`, `pac solution import`); check `pac solution help` for current flags.
9. **Test.** Use the Test button with manual or recent trigger data. Check each action's inputs and outputs in the run view.

## Reading a failed run

1. Open the run and find the first red action.
2. Read its inputs: wrong ID, empty value, bad date format are the usual causes.
3. Check status codes: 400 bad input, 401/403 connection or permission, 404 missing item, 429 throttled, 502/504 timeouts.
4. If the expression failed, rebuild it in a Compose action to see its output.

## Checks / Common mistakes

- Trigger loops: a flow that updates the same item that triggers it. Add a trigger condition or check a field.
- Variables initialized inside loops (not allowed) or set inside concurrent loops.
- Time zones: `utcNow()` is UTC.
- Flows owned by one person stop when that person leaves. Add co-owners or use a service account per the org's policy.
- Hard-coded site URLs and list names that break in other environments.
- Read Microsoft Learn "Limits of automated, scheduled, and instant flows" for current action and throughput limits.

## Output

- A step list of the flow (trigger, then each named action with its settings and expressions).
- Expressions in code blocks, ready to paste.
- For debugging: the root cause, the fix, and how to verify with a test run.
