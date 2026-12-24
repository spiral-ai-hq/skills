---
name: cinema4d-scripting
description: Writes Python scripts, Python tags and small plugins for Maxon Cinema 4D, covering scene edits with proper undo, MoGraph Cloner and effector setup, Render Queue and command line batch renders, and exporting to FBX or other formats with c4d.documents. Use when the user asks for a C4D script, Script Manager code, a Python tag or Python effector, c4dpy batch processing, MoGraph automation, or batch rendering and export of .c4d files.
---

# Cinema 4D scripting

Write Cinema 4D Python that edits scenes safely, sets up MoGraph, and batch renders or exports files.

## When to use

- Script Manager scripts (Extensions > Script Manager) that edit the open document.
- Python tags and Python effectors that run on every scene evaluation.
- Headless jobs over many .c4d files with `c4dpy`, and batch renders.

## When not to use

- Full C++ plugins. Point the user to the Maxon C++ SDK docs.
- Redshift or third party renderer settings you cannot see. Ask for the parameter IDs instead of guessing.

## Before you start

- Ask for the Cinema 4D version. R23 and later use Python 3; older versions use Python 2.7 and some calls differ.
- Ask for a sample scene or the object names you will act on.
- Parameter IDs: in Cinema 4D, drag a parameter from the Attribute Manager into the Console or the Script Manager to get its exact symbol or ID. Use that rather than guessing IDs.
- Check symbols and signatures in the Maxon Cinema 4D Python SDK documentation for the user's version.

## Workflow

1. Script Manager scripts get `doc` (the active document) and `op` (the active object) as globals. Wrap every change in one undo group and call `c4d.EventAdd()` at the end:

```python
import c4d

def main():
    doc.StartUndo()
    try:
        null = c4d.BaseObject(c4d.Onull)
        null.SetName("Group")
        doc.InsertObject(null)
        doc.AddUndo(c4d.UNDOTYPE_NEWOBJ, null)        # after inserting

        for obj in doc.GetActiveObjects(c4d.GETACTIVEOBJECTFLAGS_NONE):
            doc.AddUndo(c4d.UNDOTYPE_CHANGE, obj)     # before changing
            obj.SetName(obj.GetName() + "_geo")
    finally:
        doc.EndUndo()
    c4d.EventAdd()

if __name__ == "__main__":
    main()
```

2. Walk the hierarchy with `GetDown()` and `GetNext()`; there is no flat list of all objects:

```python
def walk(obj):
    while obj:
        yield obj
        for child in walk(obj.GetDown()):
            yield child
        obj = obj.GetNext()

for o in walk(doc.GetFirstObject()):
    ...
```

3. MoGraph setup: create a Cloner with `c4d.BaseObject(c4d.Omgcloner)`, insert the clone source under it with `child.InsertUnder(cloner)`, and set its mode and count through parameter IDs you got by dragging them into the Console. Read per clone data inside a Python effector with `c4d.modules.mograph.GeGetMoData(op)` and `md.GetArray(c4d.MODATA_MATRIX)`, and write it back with `md.SetArray(...)`.
4. Python tags run `main()` on every evaluation, with `op` as the tag and `op.GetObject()` as its host. Only read the scene and set parameters on the host. Do not insert or delete objects, or call `EventAdd()`, inside a tag: evaluation can run on a thread and the scene can break.
5. Batch open, edit and save with c4d.documents:

```python
import c4d
from c4d import documents

flags = c4d.SCENEFILTER_OBJECTS | c4d.SCENEFILTER_MATERIALS
d = documents.LoadDocument(path, flags)
# ... edits on d ...
documents.SaveDocument(d, out_path, c4d.SAVEDOCUMENTFLAGS_NONE, c4d.FORMAT_C4DEXPORT)
documents.KillDocument(d)
```

   For export, pass the exporter's format ID (for example `c4d.FORMAT_FBX_EXPORT`) instead of `FORMAT_C4DEXPORT`. Exporter options live on the exporter plugin; look up its settings in the SDK docs for the version.
6. Run headless with `c4dpy script.py`. The first launch can ask for a license sign in; have the user run it once by hand.
7. Batch render: either add files to the Render Queue with `documents.GetBatchRender()`, `br.AddFile(path, br.GetElementCount())` and `br.SetRendering(c4d.BR_START)`, or use the Commandline executable that ships with Cinema 4D. Check the Maxon help page "Command Line Render" for the current flags (such as `-render`, `-frame` and `-oimage`) before you hand over a command.
8. For a single render in a script, use `documents.RenderDocument(doc, rd.GetDataInstance(), bmp, c4d.RENDERFLAGS_EXTERNAL)` with a `c4d.bitmaps.BaseBitmap` initialized to the render size, then save the bitmap.

## Checks / Common mistakes

- Missing `AddUndo` order: `UNDOTYPE_NEWOBJ` goes after insert, `UNDOTYPE_CHANGE` and `UNDOTYPE_DELETEOBJ` go before the change.
- Forgetting `c4d.EventAdd()`, so the viewport does not refresh.
- Hard coded numeric IDs that differ between versions. Prefer named symbols.
- `LoadDocument` does not make the document active. Use `documents.InsertBaseDocument` and `SetActiveDocument` only when UI calls need it.
- Output paths in render settings are relative to the project file unless absolute. Set them explicitly in batch jobs.
- Test on a copy of the scene first.

## Output

- The script and where to run it (Script Manager, Python tag, Python effector, or `c4dpy`).
- The parameter IDs it relies on and how they were found.
- For batch jobs, the files written and any failures.
