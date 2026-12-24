---
name: data-cloud-segments
description: "Guides a marketer or Salesforce admin through designing Salesforce Data Cloud (Data 360) segments and calculated insights that answer a business question: reads the org's data model objects first, writes insight SQL, estimates segment size, checks consent and data spaces, and outputs a definition for review before anything is published or activated. Use when the user asks to \"build a Data Cloud segment\", \"create a calculated insight\", \"audience for activation\", \"segment customers who...\" or \"Data Cloud SQL\"."
---

# Data Cloud segments and calculated insights

Use this to turn an audience question into a reviewed segment definition and calculated insight SQL in Salesforce Data Cloud. Nothing is published or activated without the user's explicit approval.

## Inputs

- The audience goal in business words ("customers who bought twice in 90 days but not in the last 30").
- The activation target (Marketing Cloud Engagement, Google Ads, Meta, an S3/SFTP file, Salesforce CRM) and the channel's identifier (email, phone, ad ID).
- The data space to use (default `default`).
- Access to the org: the Salesforce CLI (`sf`) authenticated to it, a connected MCP server, or exports/screenshots of the data model if neither.

## Step 1: read the data model before proposing anything

- List data model objects (DMOs) and fields in the data space. In the UI: Data Cloud › Data Model tab. Through the API, query metadata with the Data Cloud Query API or the Metadata endpoint your connection exposes; with `sf`, `sf sobject list --target-org <alias>` shows DMOs that are exposed to the platform (names end in `__dlm`).
- Read the fields of each DMO you plan to use (`sf sobject describe --sobject ssot__Individual__dlm --target-org <alias>`) and the relationships between them (Individual ↔ Contact Point Email, Individual ↔ Sales Order, Unified Individual via identity resolution).
- Confirm which object the segment is **on** (usually Unified Individual, or Unified Account for B2B). Segmenting on the unified object needs identity resolution to have run.

Never invent DMO or field API names. If a needed field is missing, say which data stream would need to supply it.

## Step 2: map the goal to criteria

For each condition write: DMO, field, operator, value, and the relationship path from the segment-on object (for example `Unified Individual → Unified Link Individual → Individual → Sales Order`). Use container paths explicitly when a condition is on a related object (Data Cloud segment builder applies conditions within a container per related object: "has Sales Order where…"; two conditions in one container must be true on the same record).

## Step 3: calculated insights (SQL)

Write when the criterion needs an aggregate (counts, sums, recency). Rules of Data Cloud calculated insights:

- `SELECT` with at least one **measure** (an aggregate: `COUNT`, `SUM`, `MAX`, `MIN`, `AVG`) and **dimensions** that appear in `GROUP BY`.
- Output column aliases end in `__c` (e.g. `total_orders__c`).
- Join DMOs on their key fields; use the unified ID to tie to the segment-on object.

Example:

```sql
SELECT
  ssot__SalesOrder__dlm.ssot__SoldToCustomerId__c AS customer_id__c,
  COUNT(ssot__SalesOrder__dlm.ssot__Id__c)        AS orders_90d__c,
  MAX(ssot__SalesOrder__dlm.ssot__OrderStartDate__c) AS last_order_date__c
FROM ssot__SalesOrder__dlm
WHERE ssot__SalesOrder__dlm.ssot__OrderStartDate__c >= current_date - INTERVAL '90' DAY
GROUP BY customer_id__c
```

Field names above are from the standard Sales Order DMO; replace them with the names you read in Step 1. Explain each measure in one plain sentence ("orders_90d__c: number of orders this customer placed in the last 90 days").

Check the SQL in the Calculated Insight builder's validation ("Check Syntax") before saving, and run it as a query first to see sample rows.

## Step 4: estimate size before publishing

- Run a count with the Query API or Data Explorer, mirroring the criteria (`SELECT COUNT(DISTINCT ...) FROM ... WHERE ...`), or use the segment builder's "Calculate population" (it does not publish).
- Flag: **zero** (criteria too strict or a join failing), **the whole population** (a condition not applied), or a sudden difference from the user's expectation. Show the count of each condition alone so the user sees which one narrows most.

## Step 5: consent and data space

- The activation target must only receive contacts with valid consent for that channel: check the Contact Point Consent / Party Consent DMOs (or the org's consent model) and add a condition (e.g. email consent status = opt-in for marketing purpose).
- Confirm the segment, its DMOs and the activation target are in the same data space.
- Check the activation's contact point (email, phone) exists for the members; members without it are dropped at activation, so count them.

## Step 6: hand over for review

Do not click Publish or Activate, and do not call any API that publishes or activates. Output the definition. If the user then explicitly approves, they publish (or tell you to) and choose the publish schedule.

## Output

```
# Segment: <name> · Data space: <space> · Segment on: <object>
Goal: <business words>
## Criteria
| # | Container / path | DMO.Field | Operator | Value | Count alone |
## Calculated insight
<SQL> + one line per measure
## Size estimate: <n> (as of <date>, method <query/calculate population>)
## Activation checklist
- [ ] Target: <target>, contact point: <field>, members with contact point: <n>
- [ ] Consent condition: <condition>
- [ ] Same data space for segment, DMOs, activation
- [ ] Refresh schedule chosen by user
- [ ] User approval to publish: pending
```
