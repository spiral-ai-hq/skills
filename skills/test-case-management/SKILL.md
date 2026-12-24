---
name: test-case-management
description: Reads and writes test cases, test cycles or executions and results in Zephyr Scale, Xray and qTest, through their web UI, CSV import and REST or GraphQL APIs, and maps automated test results (JUnit XML, Cucumber JSON) back to test cases. Use when a user asks to export or import test cases, create a test run or test cycle, update execution status, link tests to Jira issues or requirements, report pass rates, or sync CI results into Zephyr, Xray or qTest.
---

# Test Case Management

Move test cases and results in and out of Zephyr, Xray and qTest without losing links or history.

## When to use
- Bulk create or update test cases from a spreadsheet or Markdown.
- Create a cycle or run and record results, manual or from CI.
- Export cases or results for a report or migration.

## When not to use
- Writing the automated tests themselves.
- Changing tool administration (custom fields, workflows, permissions) without the admin's approval.

## Before you start
1. Which tool and which edition: Zephyr Scale or Zephyr Squad (they are different products), Xray Cloud or Xray Server/Data Center, qTest Manager. Cloud and server APIs differ.
2. Access: an API token or client ID and secret with the right project permissions. Ask the user to put it in an environment variable. Never paste it into chat or files.
3. Project key or ID, folder or module structure, required custom fields and allowed status values.
4. Whether to work in a sandbox project first. Recommend a dry run on a few records for any bulk write.

Check the vendor's current API reference before calling anything: SmartBear "Zephyr Scale Cloud REST API", Xray "Cloud REST API" and "GraphQL API" docs, Tricentis "qTest Manager API". Endpoints and fields below are a starting point to confirm.

## Workflow
1. Read before writing. Pull the existing cases in the target folder and note IDs, keys and custom fields, so updates hit the right records and you avoid duplicates.
2. Normalize the input into one table: key (if existing), name, objective or summary, preconditions, steps (action, data, expected result), priority, labels, linked requirement keys, folder.
3. Choose the write path:
   - Small or one-off: the tool's CSV or Excel importer in the UI. Map columns in the import wizard and keep the mapping file.
   - Repeatable or large: the API, in pages, with a rate-limit-aware loop and logging of each created ID.
4. Tool notes:
   - Zephyr Scale Cloud: REST API v2 with a bearer token from the Zephyr Scale settings. Resources include test cases, test cycles and test executions. Test case keys look like `PROJ-T123`.
   - Xray Cloud: authenticate with client ID and secret to get a token, then use the GraphQL API for tests, test sets and test executions, and the REST import endpoints for results. Xray accepts its own JSON format, JUnit XML, Cucumber JSON, TestNG and others for result import. Tests are Jira issues, so Jira links and fields apply.
   - qTest Manager: REST API with a bearer token. Cases live under modules, runs under releases, cycles and suites. Results are submitted as test logs on a test run.
5. Recording results from CI:
   - Make sure each automated test maps to a case key (in the test name, an annotation or a tag the importer reads).
   - Import the report file into a new or existing execution or cycle. Record build number, environment and revision.
6. Verify after writing: re-read the created records, compare counts with the input, and spot-check three records field by field.

Example shape for importing a JUnit report to Xray Cloud (confirm path and parameters in the docs):

```bash
TOKEN=$(curl -s -H "Content-Type: application/json" -X POST \
  --data "{\"client_id\":\"$XRAY_ID\",\"client_secret\":\"$XRAY_SECRET\"}" \
  https://xray.cloud.getxray.app/api/v2/authenticate | tr -d '"')
curl -s -H "Authorization: Bearer $TOKEN" -H "Content-Type: text/xml" \
  --data @junit.xml \
  "https://xray.cloud.getxray.app/api/v2/import/execution/junit?projectKey=PROJ"
```

## Checks / Common mistakes
- Updating by name instead of key creates duplicates.
- Steps lose their structure if imported as one text field. Map action, data and expected separately.
- Status names are configurable per instance. Read the allowed values first.
- Re-running an import may create a new execution each time. Decide whether to reuse one.
- Rate limits: back off on HTTP 429 and resume from the last logged ID.
- Do not delete cases or executions in bulk without explicit approval. History and traceability are lost.
- Test data in steps should not contain real customer data.

## Output
- A summary: records created, updated, skipped and failed, with keys.
- The mapping used (columns or fields) and any assumptions.
- For results: execution or cycle key, pass, fail, blocked and not-run counts, and a link.
- A log file of the IDs written, kept locally.
