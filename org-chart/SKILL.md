---
name: org-chart
description: Turns a staff list from a CSV file or spreadsheet (name, title, manager or manager ID, team) into a clean org chart rendered with Mermaid, Graphviz (dot) or draw.io - validates the reporting lines first (missing managers, cycles, duplicate names, multiple roots), then generates the diagram and exports SVG or PNG. Use when the user asks for an org chart, organization chart, reporting structure, team hierarchy diagram, or uploads an employee list, HR export or roster and wants it drawn.
---

# Org Chart from a Staff List

Convert a roster into an accurate, readable org chart, and catch data problems before they turn into a wrong picture.

## When to use

- A CSV, Excel or Google Sheets export of people with their managers.
- Updating an org chart after a reorg.

## When not to use

- Live HR system integrations or headcount decisions: this skill draws what the data says, nothing more.

## Before you start

- Staff data is personal data. Work on it locally; do not paste it into online diagram tools or third-party services. Ask whether the chart may show names, or titles only.
- Confirm the columns: a unique ID per person, display name, title, manager ID (or manager name), and optional team or location.
- Ask what to show: whole company, one department, or N levels from a given leader.
- Ask the target: Mermaid (Markdown docs and wikis), Graphviz (best automatic layout for large trees), or draw.io (editable by hand afterward).

## Workflow

1. **Load and clean** with Python and pandas (or read the sheet directly):
   ```python
   import pandas as pd
   df = pd.read_csv("staff.csv", dtype=str).fillna("")
   df = df.apply(lambda c: c.str.strip())
   ```
   If managers are given by name, map names to IDs and stop on any name that matches zero or several people.
2. **Validate the tree:**
   ```python
   ids = set(df["id"])
   roots = df[df["manager_id"] == ""]
   missing = df[(df["manager_id"] != "") & (~df["manager_id"].isin(ids))]
   dupes = df[df["id"].duplicated(keep=False)]

   parent = dict(zip(df["id"], df["manager_id"]))
   def has_cycle(start):
       seen, cur = set(), start
       while cur:
           if cur in seen:
               return True
           seen.add(cur)
           cur = parent.get(cur, "")
       return False
   cycles = [i for i in df["id"] if has_cycle(i)]
   ```
   Report roots (usually one), unknown managers, duplicate IDs and cycles to the user before drawing. Do not guess fixes.
3. **Generate the diagram.** Use IDs as node keys and escape quotes in labels.

   Mermaid:
   ```python
   lines = ["flowchart TD"]
   for r in df.itertuples():
       label = f'{r.name}<br/>{r.title}'.replace('"', "'")
       lines.append(f'  {r.id}["{label}"]')
   for r in df.itertuples():
       if r.manager_id:
           lines.append(f"  {r.manager_id} --> {r.id}")
   open("org.mmd", "w").write("\n".join(lines))
   ```
   Render with the Mermaid CLI if installed: `mmdc -i org.mmd -o org.svg`. Mermaid node IDs must be plain (letters, digits, underscores); prefix numeric IDs (`p123`).

   Graphviz:
   ```python
   out = ["digraph org {", "  rankdir=TB;", '  node [shape=box, style="rounded"];']
   for r in df.itertuples():
       out.append(f'  "{r.id}" [label="{r.name}\\n{r.title}"];')
   for r in df.itertuples():
       if r.manager_id:
           out.append(f'  "{r.manager_id}" -> "{r.id}";')
   out.append("}")
   open("org.dot", "w").write("\n".join(out))
   ```
   Render: `dot -Tsvg org.dot -o org.svg` or `dot -Tpng org.dot -o org.png`. Group teams with `subgraph cluster_<team> { ... }`.

   draw.io: use its CSV import (Arrange > Insert > Advanced > CSV, location varies by version). The CSV needs a header block of `#` directives, including `# connect:` to draw manager links. Start from the org chart example that draw.io shows in that dialog and replace the data rows; check the draw.io documentation on CSV import for the directive format.
4. **Make large charts readable.**
   - Over roughly 50 people: split into one chart per department and a top-level chart of leaders.
   - Wide teams: in Graphviz, chain hidden edges or use `rankdir=LR` for very flat teams.
   - Show assistants, dotted-line reports or vacancies with a distinct style and a legend (dashed edges for dotted lines).
5. **Open the output and look at it** before handing it back.

## Checks / Common mistakes

- Every person appears exactly once; count nodes against rows.
- One root unless the user expects several (for example board-level roles).
- Interim or acting titles and open roles marked as such.
- Names with commas or quotes broken in CSV parsing: read with a real CSV parser.
- Contractors or people without managers silently dropped.
- Do not include salary, performance or other sensitive columns in the chart.

## Output

The validation report (issues found, or "no issues"), the diagram source (`.mmd`, `.dot` or `.csv` for draw.io), and the rendered SVG or PNG path.
