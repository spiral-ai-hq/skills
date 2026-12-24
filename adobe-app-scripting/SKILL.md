---
name: adobe-app-scripting
description: Automates Adobe After Effects, Premiere Pro, Illustrator and InDesign with ExtendScript (.jsx) and UXP scripts, and writes After Effects expressions, covering batch edits with a single undo step, render queue and aerender batch renders, Illustrator and InDesign exports to PDF, PNG and SVG, and debugging with the VS Code ExtendScript Debugger. Use when the user asks for an After Effects script or expression, a Premiere Pro automation, an Illustrator or InDesign .jsx or .idjs script, batch export of artboards or documents, wiggle or loopOut expressions, or porting a CEP or ExtendScript tool to UXP.
---

# Adobe app scripting

Write scripts and expressions for After Effects, Premiere Pro, Illustrator and InDesign that run cleanly and undo in one step.

## When to use

- Batch edits, renames and exports inside one of these apps.
- After Effects expressions for animation.
- Choosing between ExtendScript and UXP for a new tool.

## When not to use

- Photoshop only work, unless the user asks; it has its own UXP and ExtendScript APIs.
- Full CEP or UXP panel UIs with packaging and distribution; point to the Adobe developer docs.

## Before you start

- Ask for the app and version. Scripting support differs:
  - Illustrator and After Effects: ExtendScript (.jsx).
  - InDesign: ExtendScript, and UXP scripts (.idjs) in recent versions.
  - Premiere Pro: ExtendScript, with a UXP API arriving in recent versions.
  Check the Adobe developer site for the app ("UXP for InDesign", "Premiere Pro UXP", "After Effects Scripting Guide") before choosing UXP, since support is changing.
- ExtendScript is ES3: no `let`, `const`, arrow functions, template literals, `Array.prototype.forEach` or JSON object (include a JSON polyfill if needed). UXP uses modern JavaScript.
- Ask for a sample file to test on, and work on a copy.

## Workflow

1. Set up debugging: install the "ExtendScript Debugger" extension in VS Code (the old ExtendScript Toolkit is retired), pick the target app and run. Start .jsx files with `#target aftereffects` (or `illustrator`, `indesign`, `premierepro`) when run outside the app.
2. After Effects, one undo group per action:

```javascript
app.beginUndoGroup("Rename layers");
try {
    var comp = app.project.activeItem;
    if (!(comp instanceof CompItem)) { throw new Error("Select a composition."); }
    for (var i = 1; i <= comp.numLayers; i++) {        // AE collections are 1 based
        var layer = comp.layer(i);
        if (layer.name.indexOf("BG_") !== 0) { layer.name = "BG_" + layer.name; }
    }
} catch (e) {
    alert(e.message);
} finally {
    app.endUndoGroup();
}
```

3. After Effects rendering: add comps with `app.project.renderQueue.items.add(comp)`, set the output module file, then `app.project.renderQueue.render()`. For headless batch renders, use the `aerender` command line tool that ships with After Effects, for example `aerender -project "/path/project.aep" -comp "Main" -output "/out/main.mov"`. Check `aerender -help` for the version's flags.
4. File writing in After Effects requires Preferences > Scripting and Expressions > "Allow Scripts to Write Files and Access Network".
5. After Effects expressions (on a property, not a script):
   - `wiggle(2, 30)` moves twice per second by up to 30 units.
   - `loopOut("cycle")` repeats keyframes.
   - `thisComp.layer("Control").effect("Slider Control")("Slider")` links to a slider.
   - `value + [0, Math.sin(time * 2) * 20]` adds motion to the keyed value.
   New projects use the JavaScript expression engine; older projects may use Legacy ExtendScript, which changes some syntax. Check File > Project Settings > Expressions.
6. Illustrator export per artboard:

```javascript
var doc = app.activeDocument;
var opts = new ExportOptionsPNG24();
opts.artBoardClipping = true;
for (var i = 0; i < doc.artboards.length; i++) {      // Illustrator collections are 0 based
    doc.artboards.setActiveArtboardIndex(i);
    var f = new File(doc.path + "/" + doc.artboards[i].name + ".png");
    doc.exportFile(f, ExportType.PNG24, opts);
}
```

7. InDesign: run the whole script as one undo step with `app.doScript(main, ScriptLanguage.JAVASCRIPT, undefined, UndoModes.ENTIRE_SCRIPT, "Fix styles");`. Export a PDF with `doc.exportFile(ExportFormat.PDF_TYPE, new File(path), false, app.pdfExportPresets.itemByName("[High Quality Print]"));`. Turn off dialogs during batch runs with `app.scriptPreferences.userInteractionLevel = UserInteractionLevels.NEVER_INTERACT` and restore it after.
8. Premiere Pro ExtendScript: walk `app.project.rootItem.children`, edit `app.project.activeSequence`, and queue exports to Adobe Media Encoder with `app.encoder.encodeSequence(...)` and an .epr preset. Avoid the undocumented `qe` DOM in tools others will rely on.

## Checks / Common mistakes

- Index base differs: After Effects layers and items start at 1; Illustrator and InDesign collections start at 0.
- Missing `endUndoGroup` leaves After Effects in a broken undo state.
- ES6 syntax in .jsx fails with unclear errors.
- Paths: use `File` and `Folder` objects and forward slashes; check `exists` before reading.
- Fonts or links missing in InDesign export; check `doc.links` status first.
- Test on a copy and open the outputs before reporting success.

## Output

- The script or expression, the app and version it was tested for, where to put it (the app's Scripts folder or menu), and what it changes.
- For batch runs, the files written and any failures.
