---
name: ms-project-planner
description: Reads and builds Microsoft Project plans and Microsoft Planner boards, including parsing .mpp and Project XML (MSPDI) files with MPXJ, building task lists with durations, dependencies (finish-to-start, start-to-start, finish-to-finish, start-to-finish), lags and milestones, checking the critical path, drawing Gantt charts, and managing Planner plans, buckets and tasks through the Microsoft Graph API. Use when someone asks to "read this .mpp file", "convert MS Project to Excel", "build a project plan with dependencies", "make a Gantt chart", "import tasks into Planner", or "report on Planner tasks".
---

# Microsoft Project and Planner

Read existing Project files, build dependency-driven plans, and manage Planner boards.

## When to use
- Extracting tasks, dates and dependencies from .mpp or Project XML files.
- Building a plan from a list of work, with a Gantt chart.
- Creating or reporting on Planner plans and tasks.

## When not to use
- Portfolio and resource management across many projects in Project Online or Project for the web; check those products' current docs and the user's admin.
- Contractual schedules where delay claims are at stake; a qualified planner should review.

## Before you start
Ask for:
1. The file (.mpp, .xml, .xlsx or .csv) or the list of work, and which Project version created it if known.
2. Calendar rules: working days, holidays, hours per day, and the time zone.
3. For Planner: the Microsoft 365 group or plan, and access. Graph delegated permissions `Tasks.ReadWrite` (and group read permissions as needed); admin consent may be required.
4. Output: Excel, CSV, a Gantt image, a Project XML file to open in Project, or Planner tasks.

## Workflow
1. **Read .mpp files** with MPXJ (Java library with Python and .NET packages; Python package `mpxj` needs a Java runtime):
   ```python
   import jpype, mpxj
   jpype.startJVM()
   from org.mpxj.reader import UniversalProjectReader
   project = UniversalProjectReader().read("plan.mpp")
   for t in project.getTasks():
       print(t.getID(), t.getName(), t.getStart(), t.getFinish(), t.getDuration())
       for r in t.getPredecessors() or []:
           print("  pred", r.getPredecessorTask().getID(), r.getType(), r.getLag())
   jpype.shutdownJVM()
   ```
   Java package names changed between MPXJ versions (older versions use `net.sf.mpxj`); check the MPXJ docs for the installed version.
2. **Build a plan.** For each task: ID, name, duration, predecessors with type (FS, SS, FF, SF) and lag, owner, and milestone flag (zero duration). Use summary tasks for phases. Avoid hard start dates ("Must start on") unless there is a real external date.
3. **Schedule.** Forward pass for early start and finish, backward pass for late dates; total float = late start minus early start; zero float tasks form the critical path. Respect the working calendar. Check for loops in dependencies.
4. **Hand off to Project.** Write Project XML (MSPDI) with MPXJ's writer, or a CSV or Excel the user imports with Project's Import Wizard. Open and check in Project when available.
5. **Gantt chart.** Use a Mermaid `gantt` block for quick sharing, or matplotlib horizontal bars for an image; mark milestones and the critical path, and show today's date.
6. **Planner through Graph** (`https://graph.microsoft.com/v1.0`):
   - Plans of a group: `GET /groups/{group-id}/planner/plans`.
   - Buckets: `GET /planner/plans/{plan-id}/buckets`; create with `POST /planner/buckets`.
   - Tasks: `GET /planner/plans/{plan-id}/tasks`; create with `POST /planner/tasks` (`planId`, `bucketId`, `title`, `dueDateTime`, `assignments`).
   - Update: `PATCH /planner/tasks/{task-id}` with the `If-Match` header set to the task's current `@odata.etag`; details (description, checklist) are at `/planner/tasks/{task-id}/details`.
   Basic Planner tasks have no dependencies; keep dependencies in the plan document, or check the current Planner premium features docs.
7. **Report.** Tasks by bucket, assignee and progress (`percentComplete` 0, 50, 100), overdue tasks, and upcoming milestones.

## Checks / Common mistakes
- Durations in Project files may be in elapsed or working time; read the units.
- Dates shift with the calendar; state the calendar used.
- Planner writes fail with 412 if the etag is stale; re-read and retry.
- Imported dependencies need the right type and lag, not only predecessor IDs.
- Keep owner names and emails in the user's tenant; do not paste them into other tools.

## Output
- A task table (ID, name, start, finish, duration, predecessors, float, critical) as CSV or Excel.
- A Gantt chart image or Mermaid block.
- Project XML file or Planner change log, and a list of open questions (missing durations, loops, hard dates).
