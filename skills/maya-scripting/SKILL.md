---
name: maya-scripting
description: Writes and runs Python scripts for Autodesk Maya with maya.cmds, maya.mel and PyMEL, for batch scene edits, renaming, simple rigging, and FBX or Alembic export, with every change wrapped in a single undo chunk. Use when the user asks for a Maya script, a Script Editor snippet, a shelf tool, a mayapy batch job, userSetup.py, or to automate selection, attributes, joints, skinning, references or exports in .ma or .mb files.
---

# Maya scripting

Write Maya Python that is safe to run on a user's scene: one undo step per action, full DAG paths, and batch jobs that run headless in mayapy.

## When to use

- Script Editor snippets, shelf buttons and small tools in maya.cmds or PyMEL.
- Batch jobs over many .ma or .mb files with mayapy.
- Exports to FBX, Alembic or OBJ from a script.

## When not to use

- C++ or Python API 2.0 plugins (maya.api.OpenMaya) that define new nodes. Point the user to the Maya Developer Help for the API.
- Render farm setup or licensing questions.

## Before you start

- Ask for the Maya version. Maya 2022 and later run Python 3. PyMEL is not always installed with newer versions; check with `import pymel.core` before you depend on it, and prefer maya.cmds when in doubt.
- Ask whether the script runs in the GUI (Script Editor, shelf) or headless (mayapy). Commands that touch UI (`cmds.window`, viewport calls) fail in mayapy.
- Ask for a sample scene or the node names and hierarchy you will act on.

## Workflow

1. Start every GUI tool with an undo chunk and close it in `finally`, so one Ctrl+Z reverts the whole action even if the script fails:

```python
import maya.cmds as cmds

def run():
    cmds.undoInfo(openChunk=True, chunkName="rename_meshes")
    try:
        for shape in cmds.ls(type="mesh", long=True, noIntermediate=True) or []:
            xform = cmds.listRelatives(shape, parent=True, fullPath=True)[0]
            short = xform.split("|")[-1]
            if not short.endswith("_GEO"):
                cmds.rename(xform, short + "_GEO")
    finally:
        cmds.undoInfo(closeChunk=True)
```

2. Use long names (`long=True`, `fullPath=True`) everywhere. Short names break as soon as two nodes share a name. After `cmds.rename`, earlier paths below that node are stale; re-query them.
3. Guard empty results: `cmds.ls` and `cmds.listRelatives` return `None`, not an empty list, when nothing matches. Use `or []`.
4. For simple rigs, build joints and bind in order:

```python
cmds.select(clear=True)
root = cmds.joint(name="root_JNT", position=(0, 0, 0))
tip = cmds.joint(name="tip_JNT", position=(0, 5, 0))
cmds.skinCluster(root, "body_GEO", toSelectedBones=False, maximumInfluences=4, name="body_SKIN")
cmds.parentConstraint("ctrl_CTL", root, maintainOffset=True)
```

5. For FBX export, load the plugin and drive it through MEL, since the FBX commands are MEL only:

```python
import maya.mel as mel
cmds.loadPlugin("fbxmaya", quiet=True)
cmds.select("export_GRP", replace=True)
mel.eval("FBXResetExport")
mel.eval("FBXExportBakeComplexAnimation -v true")
mel.eval('FBXExport -f "{}" -s'.format(path.replace("\\", "/")))
```

   `-s` exports the selection only. Check other FBX option names in the Maya FBX plugin documentation for the user's version before adding them.
6. For Alembic, load `AbcExport` and pass a job string, for example `cmds.AbcExport(j="-frameRange 1 120 -uvWrite -worldSpace -root |export_GRP -file /out/shot.abc")`.
7. For batch work, run headless with mayapy:

```python
import maya.standalone
maya.standalone.initialize(name="python")
import maya.cmds as cmds

for path in scene_paths:
    cmds.file(path, open=True, force=True, prompt=False)
    # ... edits ...
    cmds.file(save=True, type="mayaAscii", force=True)

maya.standalone.uninitialize()
```

   Run it with `mayapy batch.py`. Write to a copy or a new folder first so the user can compare.
8. For PyMEL, the same logic reads `import pymel.core as pm; for t in pm.ls(type="transform"): t.rename(...)`. PyMEL objects track renames, but import time is slow in batch jobs.
9. For tools that load at startup, put code in `userSetup.py` in the user's scripts folder and defer UI work with `cmds.evalDeferred`.

## Checks / Common mistakes

- Run once on a copy of the scene and diff the result (`.ma` files are text) before running on the real files.
- Forward slashes in file paths inside MEL strings; backslashes get eaten.
- References: nodes from referenced files are read only in parts. Check `cmds.referenceQuery(node, isNodeReferenced=True)` before editing.
- Namespaces: `cmds.ls("*:body_GEO")` to match across namespaces.
- Freeze or reset transforms only when the user asked; it changes animation and rig behavior.
- Do not leave an undo chunk open. An open chunk merges all later user actions into one undo step.
- In very large headless batch jobs you may turn undo off with `cmds.undoInfo(state=False)` to save memory. Turn it back on in `finally`, and never do this in a GUI tool.
- Plugin names and option flags change between versions. Check the Maya command reference for the user's version when unsure.

## Output

- The script, with a short note on where to run it (Script Editor Python tab, shelf, or `mayapy`).
- What it changes, what it skips, and how to undo it.
- For batch jobs, the list of files written and any that failed, with the error.
