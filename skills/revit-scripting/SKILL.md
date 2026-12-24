---
name: revit-scripting
description: Automates Autodesk Revit with pyRevit and the Revit API in Python. Covers collecting elements with FilteredElementCollector, reading and setting parameters, unit conversion, transactions, creating sheets and placing views, building and exporting schedules, and batch exports to PDF and DWG. Use when someone asks for a pyRevit script or button, Revit API code, a Revit macro in Python, bulk parameter edits, sheet creation, schedule export to CSV, or batch PDF or DWG export from a Revit model.
---

# Revit Scripting with pyRevit

Writes and debugs Python scripts that run inside Revit through pyRevit, using the Revit API.

## When to use / When not to use

- Use for: pyRevit pushbuttons, one-off scripts in the pyRevit or RevitPythonShell console, bulk edits, sheet and schedule automation, exports.
- Not for: Dynamo graphs (different tool), C# add-ins with full Visual Studio projects (possible, but a different setup), or Autodesk Platform Services cloud automation.

## Before you start

- Ask for the Revit version (year) and pyRevit version. API members change between Revit releases; check the Revit API docs for that year (revitapidocs.com or Autodesk's Revit API help) before using a member you are not sure of.
- Ask which engine: pyRevit runs IronPython 2.7 by default and also supports CPython 3. Some .NET patterns differ; keep scripts IronPython-compatible unless told otherwise.
- Ask for a test copy of the model. Never run a write script first on the live central model.
- Get the exact parameter names, category, and whether parameters are instance or type parameters.

## Workflow

1. **Set up the button (if a tool is wanted).** pyRevit loads folders by name:
   `MyTools.extension/MyTools.tab/Main.panel/Export.pushbutton/script.py`
   Add the extension folder path in pyRevit Settings, then reload.
2. **Standard imports.**
   ```python
   from pyrevit import revit, DB, script, forms
   doc = revit.doc
   output = script.get_output()
   ```
3. **Collect elements.**
   ```python
   walls = (DB.FilteredElementCollector(doc)
            .OfCategory(DB.BuiltInCategory.OST_Walls)
            .WhereElementIsNotElementType()
            .ToElements())
   ```
   Use `OfClass(DB.ViewSheet)` for classes. Filter in the collector before Python loops for speed.
4. **Read parameters.** `el.LookupParameter("Comments")` for names, `el.get_Parameter(DB.BuiltInParameter.ALL_MODEL_MARK)` for built-ins. Read with `AsString()`, `AsDouble()`, `AsInteger()`, `AsElementId()` or `AsValueString()` according to `StorageType`. For type parameters, get the type first: `doc.GetElement(el.GetTypeId())`.
5. **Convert units.** Lengths are stored in decimal feet. In Revit 2021 and later:
   ```python
   mm = DB.UnitUtils.ConvertFromInternalUnits(p.AsDouble(), DB.UnitTypeId.Millimeters)
   ```
   Older versions use `DisplayUnitType`; check the version.
6. **Write inside a transaction.**
   ```python
   with revit.Transaction("Set marks"):
       for i, w in enumerate(walls, 1):
           p = w.LookupParameter("Mark")
           if p and not p.IsReadOnly:
               p.Set("W-{:03d}".format(i))
   ```
   Every model change must be inside a transaction. Element ownership in workshared models can block edits; report elements that failed.
7. **Sheets and views.**
   ```python
   tb = DB.FilteredElementCollector(doc).OfCategory(DB.BuiltInCategory.OST_TitleBlocks)\
          .WhereElementIsElementType().FirstElementId()
   with revit.Transaction("Create sheet"):
       sheet = DB.ViewSheet.Create(doc, tb)
       sheet.SheetNumber = "A101"
       sheet.Name = "Ground Floor Plan"
       if DB.Viewport.CanAddViewToSheet(doc, sheet.Id, view.Id):
           DB.Viewport.Create(doc, sheet.Id, view.Id, DB.XYZ(1, 1, 0))
   ```
   A view can sit on only one sheet; legends can repeat. Schedules go on sheets with `DB.ScheduleSheetInstance.Create`, not `Viewport.Create`.
8. **Schedules.** Create with `DB.ViewSchedule.CreateSchedule(doc, DB.ElementId(DB.BuiltInCategory.OST_Doors))`, add fields from `schedule.Definition.GetSchedulableFields()` with `AddField`. Export to text:
   ```python
   opts = DB.ViewScheduleExportOptions()
   schedule.Export(r"C:\Exports", "doors.csv", opts)
   ```
   Export does not need a transaction.
9. **Batch exports.**
   - DWG: `doc.Export(folder, name, List[DB.ElementId](view_ids), DB.DWGExportOptions())` with `from System.Collections.Generic import List`.
   - PDF: Revit 2022 and later have native export, `doc.Export(folder, List[DB.ElementId](sheet_ids), DB.PDFExportOptions())`. Set `FileName` or naming rules and `Combine` on the options. Older versions need a PDF printer.
   - Wrap each export in try/except and log failures with the sheet number.
10. **Batch across many models.** pyRevit has a command line runner (`pyrevit run`) for scripts against model files; check `pyrevit run --help` and the pyRevit docs for current options. Open detached from central for workshared models unless edits must sync.
11. **Report.** Use `output.print_md()` and `output.linkify(el.Id)` so users can click to the element.

## Checks / Common mistakes

- Forgetting the transaction: raises "Modification of the document is forbidden".
- Instance vs type parameter confusion.
- Writing a string to a double parameter, or feet treated as millimeters.
- Parameter names differ by language and template; prefer BuiltInParameter or shared parameter GUIDs where possible.
- Collector not filtered to instances returns element types too.
- Hard-coded paths; ask the user or use `forms.pick_folder()`.
- Test on a copy and check the result in the model before running on the real file.

## Output

- The script (and folder layout if it is a button), with the Revit and pyRevit versions it targets.
- How to run it and what it changes.
- A log of elements changed, skipped and failed.
