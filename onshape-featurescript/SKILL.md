---
name: onshape-featurescript
description: Writes and debugs Onshape FeatureScript custom features in a Feature Studio, with typed parameters, preconditions, std library operations and queries, and calls the Onshape REST API to export parts to STEP, STL or other formats or to evaluate FeatureScript from outside Onshape. Use when the user asks for an Onshape custom feature, a FeatureScript error fix, a parametric feature with user inputs, a regenError, or a script that exports Onshape parts through the API with API keys.
---

# Onshape FeatureScript and REST exports

Write custom features that regenerate cleanly in Onshape, and script exports through the Onshape REST API.

## When to use

- A new custom feature in a Feature Studio, or a fix for one that fails to regenerate.
- Exporting part studios or parts to STEP, STL or other formats from a script.
- Reading values from a part studio by evaluating FeatureScript through the API.

## When not to use

- Questions about Onshape plans or account administration.
- Engineering sign off: generated geometry for load bearing or safety parts needs review by a qualified engineer.

## Before you start

- Ask for a link to the document (or the document, workspace and element IDs) and whether the user can edit it.
- When you insert a Feature Studio, Onshape writes the current language version in the first line and in the std imports. Keep that version; do not invent a version number.
- For the API, ask the user to create API keys in the Onshape Developer Portal and keep them in environment variables. Never paste keys into the chat or code you hand back.
- Check the FeatureScript documentation (cad.onshape.com/FsDoc) and the API Explorer (Glassworks) for exact function and endpoint shapes.

## Workflow

### Custom feature

1. Start from the Feature Studio template Onshape generates, which looks like this:

```
FeatureScript <version Onshape inserted>;
import(path : "onshape/std/common.fs", version : "<same version>");

annotation { "Feature Type Name" : "Simple block" }
export const simpleBlock = defineFeature(function(context is Context, id is Id, definition is map)
    precondition
    {
        annotation { "Name" : "Width" }
        isLength(definition.width, LENGTH_BOUNDS);

        annotation { "Name" : "Add hole" }
        definition.addHole is boolean;
    }
    {
        fCuboid(context, id + "block", {
                "corner1" : vector(0, 0, 0) * inch,
                "corner2" : vector(definition.width, definition.width, 1 * inch)
        });
        if (definition.addHole)
        {
            // more operations, each with its own sub id
        }
    });
```

2. Give every operation a unique sub id (`id + "name"`). Reusing an id is a common regeneration error.
3. Select geometry with queries: `qCreatedBy(id + "block", EntityType.FACE)`, `qEverything(EntityType.BODY)`, then narrow with filters such as `qGeometry(q, GeometryType.PLANE)`. Evaluate with `evaluateQuery(context, q)` only when you need the list.
4. Use std operations (`opExtrude`, `opFillet`, `opBoolean`, `opPlane`, `opTransform`) for geometry. Check each operation's parameter map in FsDoc.
5. Validate inputs and fail clearly: `throw regenError("Width must be larger than the hole", ["width"]);` highlights the field.
6. Debug with `println(value);` (output appears in the FeatureScript notices panel) and `debug(context, query);` which highlights entities in the graphics area.
7. Units: lengths carry units (`5 * millimeter`). Mixing unitless numbers with lengths is a type error.
8. Add the feature to the Part Studio toolbar through the custom features button, and test it with edge values (zero, very large, missing selections).

### REST API exports

1. Base URL `https://cad.onshape.com/api/`. With API keys, the simplest auth is HTTP Basic with the access key as user and the secret key as password; request signing and OAuth are the alternatives. Check the Onshape API guide for the current options.
2. Start a translation of a part studio:

```bash
curl -u "$ONSHAPE_ACCESS_KEY:$ONSHAPE_SECRET_KEY" \
  -H "Content-Type: application/json" -H "Accept: application/json" \
  -X POST "https://cad.onshape.com/api/partstudios/d/$DID/w/$WID/e/$EID/translations" \
  -d '{"formatName": "STEP", "storeInDocument": false}'
```

3. Poll `GET /api/translations/{id}` until `requestState` is `DONE` (or `FAILED`), then download each ID in `resultExternalDataIds` with `GET /api/documents/d/{did}/externaldata/{fid}`.
4. Newer API versions also offer direct export endpoints. Check the API Explorer before choosing; use whichever the user's account shows.
5. To read values, POST a lambda to `/api/partstudios/d/{did}/w/{wid}/e/{eid}/featurescript` with a body like `{"script": "function(context is Context, queries) { return 1; }"}`.

## Checks / Common mistakes

- Version header mismatch between the file and its imports.
- Duplicate operation ids, or ids built inside loops without the loop index.
- Queries that resolve to nothing; check with `debug` before building on them.
- API calls against a version (`/v/`) are read only; write calls need a workspace (`/w/`).
- Rate limits and translation time: poll with a delay, not in a tight loop.

## Output

- The Feature Studio code, with what each parameter does.
- For exports, the script, where it reads keys from, and the files downloaded.
