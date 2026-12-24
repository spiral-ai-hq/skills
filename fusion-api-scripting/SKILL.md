---
name: fusion-api-scripting
description: Writes Python scripts and add-ins for Autodesk Fusion using the adsk.core and adsk.fusion API, covering parametric sketches and features, user parameters driven from code or a table, and batch export to STL, STEP, IGES, 3MF or .f3d archives. Use when the user asks for a Fusion 360 or Fusion script, an add-in with commands and toolbar buttons, a design table or configuration sweep, automating user parameters, or exporting many bodies or variants from a design.
---

# Fusion API scripting

Write Fusion Python scripts and add-ins that build parametric geometry, drive user parameters and export files.

## When to use

- One-off scripts run from the Scripts and Add-Ins dialog (Shift+S).
- Add-ins that add commands to the toolbar and run at startup.
- Sweeping user parameter values and exporting each variant.

## When not to use

- CAM toolpaths and post processing beyond simple calls. Check the Fusion API CAM docs first.
- Engineering sign off. Generated parts used in load bearing or safety uses need review by a qualified engineer.

## Before you start

- Ask whether the design is parametric (timeline on) or direct. User parameters and features need a parametric design.
- Ask for the parameter names, units and value ranges, and the export formats and target folder.
- Check the "Fusion API Reference Manual" for any class or method you are not sure about; new export options and objects are added over time.

## Workflow

1. Create the script from Scripts and Add-Ins > Create > Script or Add-In, Python. That gives the folder, manifest and `run(context)` entry point. Edit it in VS Code from the same dialog.
2. Basic script shape:

```python
import adsk.core, adsk.fusion, traceback

def run(context):
    ui = None
    try:
        app = adsk.core.Application.get()
        ui = app.userInterface
        design = adsk.fusion.Design.cast(app.activeProduct)
        if not design:
            ui.messageBox("Open a design first.")
            return
        root = design.rootComponent
        # ... work ...
    except:
        if ui:
            ui.messageBox("Failed:\n{}".format(traceback.format_exc()))
```

3. Units: the API works in centimeters internally. `Point3D.create(1, 0, 0)` is 1 cm. Use `ValueInput.createByString("10 mm")` when you want the user's units, or convert with `design.unitsManager`.
4. Sketch and extrude:

```python
sketch = root.sketches.add(root.xYConstructionPlane)
lines = sketch.sketchCurves.sketchLines
lines.addTwoPointRectangle(adsk.core.Point3D.create(0, 0, 0),
                           adsk.core.Point3D.create(5, 3, 0))
prof = sketch.profiles.item(0)
ext = root.features.extrudeFeatures.addSimple(
    prof, adsk.core.ValueInput.createByString("width / 2"),
    adsk.fusion.FeatureOperations.NewBodyFeatureOperation)
```

   Passing an expression that names a user parameter keeps the feature driven by it.
5. User parameters:

```python
params = design.userParameters
p = params.itemByName("width")
if p is None:
    p = params.add("width", adsk.core.ValueInput.createByString("40 mm"), "mm", "Overall width")
p.expression = "60 mm"
```

6. Batch export across variants:

```python
em = design.exportManager
for w in ["40 mm", "60 mm", "80 mm"]:
    design.userParameters.itemByName("width").expression = w
    adsk.doEvents()
    tag = w.replace(" ", "")
    for body in root.bRepBodies:
        opts = em.createSTLExportOptions(body, f"{out_dir}/{body.name}_{tag}.stl")
        em.execute(opts)
    em.execute(em.createSTEPExportOptions(f"{out_dir}/part_{tag}.step", root))
```

   Other option factories include `createIGESExportOptions`, `createFusionArchiveExportOptions` and, in newer versions, `createC3MFExportOptions`. Confirm the name in the reference for the user's version.
7. Add-ins: define `run` and `stop`, create a `CommandDefinition` in `ui.commandDefinitions`, add it to a panel, and attach `CommandCreatedEventHandler` subclasses. Keep every handler object in a module level list, or Python garbage collects it and the command does nothing. Remove the button and definition in `stop`.
8. Read the parameter table from a CSV next to the script with the `csv` module rather than hard coding values.

## Checks / Common mistakes

- Wrong units: values passed as floats are centimeters, not millimeters.
- An expression that fails to parse throws; validate strings or catch and report which row failed.
- Features can fail to recompute for some parameter values. Check `design.timeline` for errors, or check each export file exists and is not empty.
- Long loops freeze the UI. Call `adsk.doEvents()` inside them.
- Restore the original parameter values at the end so the user's design is unchanged.
- Do not save over the user's design from a script unless asked.

## Output

- The script or add-in folder contents, and how to run it from Scripts and Add-Ins.
- The parameter values used and the exported file list, with any variant that failed and why.
