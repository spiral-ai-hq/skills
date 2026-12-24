---
name: work-tracker-ops
description: Manages issues, tasks and projects in Linear, Asana and ClickUp through their APIs, covering triage of new issues, bulk updates of status, assignee, labels or due dates, searches and filters, and status or velocity reports, using the Linear GraphQL API, the Asana REST API and the ClickUp REST API with safe dry runs. Use when someone asks to "triage our Linear backlog", "bulk move Asana tasks", "update all ClickUp tasks with this tag", "export issues to a report", "find overdue tasks", or "write a script against the Linear, Asana or ClickUp API".
---

# Work Tracker Ops (Linear, Asana, ClickUp)

Read and change work items in bulk through the trackers' APIs, safely, and report on them.

## When to use
- Triage, bulk edits, clean-ups and reports across many issues or tasks.
- Scripts that sync or summarize tracker data.

## When not to use
- One or two edits a person can do in the UI faster.
- Changing workspace settings, permissions or billing.

## Before you start
Check:
1. Which tracker, workspace or team, and the exact scope (team, project, list, label).
2. Credentials: a personal API key or OAuth token held by the user, read from an environment variable. Never print or paste it.
3. Permission: the token's user must have access to every item touched.
4. Whether the user wants a dry run first. Default: yes for any write.

## Workflow
1. **Read before writing.** Pull the target set and show a count and a sample. Save the current values of every field you will change (a CSV or JSON), so the change can be undone.
2. **Linear** (GraphQL at `https://api.linear.app/graphql`; personal API key in the `Authorization` header, OAuth tokens as `Bearer`):
   ```graphql
   query($after: String) {
     issues(first: 50, after: $after,
            filter: { team: { key: { eq: "ENG" } }, state: { type: { eq: "triage" } } }) {
       nodes { id identifier title priority assignee { name } labels { nodes { name } } }
       pageInfo { hasNextPage endCursor }
     }
   }
   ```
   Update with `issueUpdate(id: ..., input: { stateId: ..., assigneeId: ..., priority: ... })`. Look up state and label IDs first (`workflowStates`, `issueLabels`). The `@linear/sdk` package wraps this in TypeScript.
3. **Asana** (REST at `https://app.asana.com/api/1.0`, `Authorization: Bearer TOKEN`):
   - List: `GET /projects/{project_gid}/tasks?opt_fields=name,assignee.name,due_on,completed,memberships.section.name&limit=100`, follow `next_page.offset`.
   - Update: `PUT /tasks/{task_gid}` with `{"data": {"completed": true}}` or `{"data": {"due_on": "2026-01-15"}}`.
   - Move section: `POST /sections/{section_gid}/addTask` with `{"data": {"task": "TASK_GID"}}`.
   - Search with filters: `GET /workspaces/{workspace_gid}/tasks/search` (needs a paid plan; check the docs).
4. **ClickUp** (REST at `https://api.clickup.com/api/v2`, `Authorization: TOKEN`):
   - List: `GET /list/{list_id}/task?page=0&include_closed=false`, increase `page` until a page returns no tasks or `last_page` is true.
   - Update: `PUT /task/{task_id}` with `{"status": "in progress"}` (status names must match the list's statuses exactly).
   - Custom fields: `POST /task/{task_id}/field/{field_id}` with `{"value": ...}`.
5. **Triage rules.** Write the rules as a table first (condition, action), show which items each rule hits, and get approval. Example: no assignee and label "bug" and priority urgent, assign to on-call.
6. **Apply in small batches,** log every change (item id, field, old value, new value, result), and stop on the first unexpected error.
7. **Rate limits.** Each API has limits and returns 429 when exceeded; back off using the `Retry-After` or rate limit headers. Check the current limits in the Linear, Asana and ClickUp developer docs.
8. **Reports.** Group by state, assignee, label, cycle or sprint; show created vs completed per week, overdue items, and age of open items. Output a CSV and a short summary.

## Checks / Common mistakes
- IDs vs names: APIs want IDs (state IDs, gids, field IDs). Resolve names once and reuse.
- Pagination: never assume the first page is everything.
- Webhooks and automations may fire on bulk edits and notify many people; warn the user, and check whether the tool can suppress notifications.
- Time zones on due dates: Asana `due_on` is a date, `due_at` a datetime; ClickUp uses Unix milliseconds.
- Verify a sample in the UI after writing.

## Output
- Dry run summary: items matched, changes planned, sample rows.
- After the run: change log file, counts of success and failure, and an undo file with the old values.
- Reports as CSV plus a short written summary.
