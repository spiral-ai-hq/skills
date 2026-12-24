---
name: todoist
description: Manages Todoist tasks, projects, sections, labels and filters through the Todoist API and the official Python and TypeScript SDKs, including adding tasks with natural language due dates, bulk updates, writing Todoist filter queries such as today, overdue, priority and label filters, and setting up the user's own weekly review and daily planning routines. Use when someone asks to "add tasks to Todoist", "clean up my Todoist", "write a Todoist filter", "move all tasks with a label", "export my Todoist tasks", "plan my week in Todoist" or "automate Todoist with the API".
---

# Todoist

Read and change a user's Todoist tasks and projects, and help them run simple planning routines on top.

## When to use
- Adding many tasks at once, clean-ups, moves and re-labeling.
- Writing filter queries, and daily or weekly planning routines.

## When not to use
- Team task management that needs workflows, dependencies or reporting beyond Todoist; suggest a project tool.

## Before you start
Check:
1. The user's API token (Todoist Settings > Integrations > Developer). Read it from an environment variable; never print it.
2. API version. Todoist has moved its REST and Sync APIs to a unified API; read the current docs at developer.todoist.com for the base URL, endpoints and pagination before writing code. Prefer the official SDKs: Python `todoist-api-python`, TypeScript `@doist/todoist-api-typescript`.
3. Plan features: some features (for example reminders or the number of filters) depend on the user's plan. Check the Todoist help center rather than assuming.
4. Get approval before bulk edits or deletes.

## Workflow
1. **Read first.** List projects, sections, labels and active tasks with the SDK. Show counts and a sample.
   ```python
   import os
   from todoist_api_python.api import TodoistAPI
   api = TodoistAPI(os.environ["TODOIST_API_TOKEN"])
   projects = api.get_projects()
   tasks = api.get_tasks()
   ```
   Recent SDK versions return paginated iterators; check the SDK README for the installed version.
2. **Add tasks.** Use `content`, `description`, `project_id`, `section_id`, `labels`, `priority` and `due_string`. Note: in the API, `priority` 4 is the highest (shown as p1 in the app) and 1 is normal (p4). `due_string` takes natural language such as "every monday", "tomorrow 9am", "Jan 15".
3. **Bulk changes.** Save current values to a file first. Apply updates one task at a time (update, move, close) and log each result. Respect rate limits (check the current numbers in the API docs) and back off on HTTP 429.
4. **Filters.** Todoist filter query syntax combines terms with `&` (and), `|` (or), `!` (not), and parentheses. Examples:
   - `today | overdue`
   - `(today | overdue) & #Work`
   - `p1 & !#Someday`
   - `@waiting & created before: -14 days`
   - `no date & !#Inbox`
   - `assigned to: me & #Team`
   - `7 days & !subtask`
   Check the "Introduction to filters" help article for the full syntax; test each filter in the app before saving it.
5. **Routines.** Build the user's routine from their own habits, for example:
   - Daily: process Inbox to zero (project, date, label), then plan from `today | overdue`.
   - Weekly: review `no date & !#Someday`, overdue items, `@waiting` items, and each project for a next action.
   Save them as filters and a recurring task ("Weekly review every friday 4pm").
6. **Export.** Write tasks to CSV with project, section, labels, priority (as shown in the app), due date and URL.

## Checks / Common mistakes
- Priority numbering is inverted between API and app.
- Recurring tasks: closing completes the current occurrence and moves the date; do not delete them by mistake.
- Time zones: due times follow the user's Todoist time zone setting.
- Project and label names can repeat or change; use IDs in scripts.
- Task content may include personal notes; keep exports local.

## Output
- A summary of changes made (counts and a sample), with a backup file of previous values.
- Filter queries with what each one shows.
- The routine as a short checklist plus the filters and recurring tasks created.
