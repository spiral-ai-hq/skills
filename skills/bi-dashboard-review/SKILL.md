---
name: bi-dashboard-review
description: Builds and reviews business intelligence work in Tableau and Looker. Covers Tableau calculated fields, LOD expressions, relationships and joins, filter order of operations and dashboard layout, and Looker LookML views, explores, joins, measures, derived tables and dashboards. Use when a user shares a .twb or .twbx workbook, LookML files (.view.lkml, .model.lkml, .dashboard.lookml), asks why a Tableau number is wrong, why a Looker explore fans out, or wants a dashboard reviewed for correctness and readability.
---

# BI Dashboard Review

Helps write and review Tableau workbooks and Looker LookML so the numbers are right and the dashboard is readable.

## When to use

- Writing or debugging Tableau calculated fields, LOD expressions, table calculations or filters.
- Writing or reviewing LookML views, explores, joins, measures or PDTs.
- A dashboard shows totals that do not match the source, or loads slowly.
- A design review before a dashboard goes to stakeholders.

## When not to use

- Picking a BI tool, or questions about other tools (Power BI DAX, Metabase). Say so and stop.
- Pure SQL modeling outside the BI layer.

## Before you start

- Ask which product and version: Tableau Desktop/Cloud/Server version; Looker (original) or Looker Studio. LookML applies only to Looker.
- Get the files: a .twb is XML and readable; a .twbx is a zip that contains the .twb plus extracts. For Looker, get the model, view and explore files, or the project's Git repo.
- Ask for one known-correct number (from SQL or finance) to reconcile against.
- Do not paste extracts or row-level customer data into outside tools. Work with schemas and aggregates.

## Workflow: Tableau

1. **Unpack** a .twbx: `unzip book.twbx -d book/` and read the .twb. Calculated fields are `<column ... caption=...><calculation formula=...>` elements.
2. **Check the data model.** In Tableau 2020.2+ the logical layer uses relationships; joins live in the physical layer. Joins duplicate rows when the join key is not unique on one side. Relationships aggregate each table at its own level first.
3. **Check calculations.**
   - Aggregate vs row level: you cannot mix `SUM([Sales])` and `[Sales]` in one expression without an aggregation or LOD.
   - Ratios: write `SUM([Profit]) / SUM([Sales])`, not `SUM([Profit]/[Sales])`.
   - LODs: `{FIXED [Customer ID] : MIN([Order Date])}` ignores dimension filters unless the filter is a context filter. `INCLUDE` and `EXCLUDE` respond to the view's dimensions.
   - Table calcs (`RUNNING_SUM`, `WINDOW_AVG`, `LOOKUP`) depend on "Compute Using". State the addressing explicitly.
   - Null handling: `ZN()` and `IFNULL()` where blanks should count as zero.
4. **Check filter order of operations:** extract filters, data source filters, context filters, FIXED LODs, dimension filters, INCLUDE/EXCLUDE LODs, measure filters, table calc filters. Most "my LOD ignores the filter" bugs come from this order. Confirm against Tableau's "Order of Operations" help page for the user's version.
5. **Check performance:** too many quick filters with "only relevant values", high-cardinality marks, live connections to slow sources. Use Performance Recording.

## Workflow: Looker (LookML)

1. **Read the model.** Each explore names a base view; joins declare `sql_on`, `type` and `relationship`.

   ```lookml
   explore: orders {
     join: customers {
       type: left_outer
       sql_on: ${orders.customer_id} = ${customers.id} ;;
       relationship: many_to_one
     }
   }
   ```

2. **Check `relationship`** on every join. A wrong value breaks symmetric aggregates and inflates sums. Every view used in a fanout join needs a `primary_key: yes` dimension.
3. **Check measures.** `type: sum` and `type: count_distinct` behave differently under fanout; `type: number` measures that divide should wrap the denominator with `NULLIF(..., 0)`.
4. **Derived tables:** `sql_trigger_value` or `datagroup_trigger` controls rebuilds of persistent derived tables. Check that the trigger matches source update timing.
5. **Validate:** run the LookML Validator in the IDE, and the Content Validator for broken dashboards and Looks. If the project uses Spectacles or LAMS, run those in CI.
6. **Dashboards:** LookML dashboards are `.dashboard.lookml` YAML. Check filters are wired to each tile via `listen`.

## Layout review (both tools)

- The top-left tile answers the main question. KPI tiles show the period and comparison.
- One idea per chart; consistent colors for the same dimension across tiles.
- Filters at the top or left, labeled with their defaults.
- Every metric has a tooltip or description with its definition.
- Check the dashboard at the size people use (laptop, TV, phone layout).

## Checks / Common mistakes

- Reconcile at least one total against source SQL before sign-off.
- Join fanout: count rows before and after the join.
- Date filters and time zones: confirm the database time zone versus the user's.
- Do not trust a total that a table calc computed if the view is filtered.
- Product features change by release. Check Tableau Help or Looker's LookML reference for the user's version before naming a parameter.

## Output

- A list of findings: file and field or LookML object, issue, fix, with corrected code.
- Reconciliation result (BI number vs source number).
- Layout notes in priority order.
