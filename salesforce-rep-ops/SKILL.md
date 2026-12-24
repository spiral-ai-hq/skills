---
name: salesforce-rep-ops
description: Helps a sales rep do daily Salesforce work, logging calls and emails as activities, updating opportunity stage, amount, close date and next step, keeping contacts and contact roles current, and running or building pipeline reports, through the Salesforce UI or the sf CLI and SOQL. Use when a user asks to log a call in Salesforce, update an opportunity, clean up their pipeline, find stale deals, write a SOQL query for their opportunities, or build a pipeline or forecast report.
---

# Salesforce Rep Ops

Keep a rep's Salesforce records accurate with little effort, and get pipeline answers fast.

## When to use
- After calls and meetings: log the activity and update the deal.
- Weekly pipeline review prep.
- Finding stale, past-due or incomplete opportunities.

## When not to use
- Admin work: new fields, validation rules, flows, permission sets. That is for the Salesforce admin.
- Changing records the rep does not own without their manager's agreement.

## Before you start
1. How the user works: Lightning UI only, or the `sf` CLI with an authorized org. Check with `sf org list`.
2. The org's stage names, required fields, forecast categories and any validation rules. Read them, do not assume defaults: `sf sobject describe --sobject Opportunity --target-org <alias>`.
3. Which records to touch, and confirmation before any write. Show the change, then apply it.
4. Customer data stays in Salesforce and local files. Do not paste notes or contact details into third-party tools.

Check the current Salesforce CLI command reference (`sf <command> --help`) before using flags; command names changed when `sfdx` became `sf`.

## Workflow
1. Log a call. In Lightning, use Log a Call on the opportunity or contact. With the CLI, a call is a Task:

```bash
sf data create record --sobject Task --target-org myorg \
  --values "Subject='Call: pricing follow-up' TaskSubtype='Call' Status='Completed' WhoId=003XXXX WhatId=006XXXX ActivityDate=2026-12-24 Description='Notes...'"
```
   Notes should cover: who attended, what they said, decisions, objections, next step with date.
2. Update the opportunity:

```bash
sf data update record --sobject Opportunity --record-id 006XXXX --target-org myorg \
  --values "StageName='Proposal' NextStep='Send revised quote by 1/8' CloseDate=2027-01-31"
```
   Use the org's exact stage picklist values. Update amount only with a source (quote, buyer statement).
3. Pipeline hygiene query:

```bash
sf data query --target-org myorg --query "
SELECT Id, Name, Account.Name, StageName, Amount, CloseDate, NextStep, LastActivityDate
FROM Opportunity
WHERE OwnerId = '005XXXX' AND IsClosed = false
ORDER BY CloseDate"
```
   Flag: close date in the past, no activity in 14 days (or the team's rule), empty next step, stage not moved in a long time, amount missing.
4. Propose fixes as a table (record, field, old value, new value, reason) and apply only what the user approves.
5. Reports. In the UI, build an Opportunities report filtered to My Opportunities, open, grouped by stage or close month, with sum of amount. Add a dashboard chart if asked. Report data can also be read through the Reports and Dashboards REST API; check the Salesforce REST API guide for the current version path.
6. Weekly summary: commit, best case and pipeline totals by forecast category, deals moved in and out, and risks.

## Checks / Common mistakes
- Record IDs: 15 or 18 character, right object prefix (006 opportunity, 003 contact, 001 account, 00Q lead).
- Dates in SOQL and CLI values use `YYYY-MM-DD`, no quotes in SOQL date literals.
- Validation rules may reject updates. Read the error and fix the field instead of retrying.
- Field and picklist values differ by org. Never assume standard stage names.
- Do not bulk-update with `sf data` import without a backup export of the records first.
- Use the correct target org. A sandbox and production can look alike.

## Output
- Created or updated record IDs with the fields changed.
- A pipeline hygiene table with suggested fixes.
- The SOQL or report definition used, so the user can rerun it.
