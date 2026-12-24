---
name: substance-texturing
description: Automates Adobe Substance 3D Painter and Substance 3D Designer, covering texture set exports from Painter with the substance_painter Python API, export presets and output naming patterns, and cooking .sbs files to .sbsar and rendering .sbsar outputs in batch with the sbscooker and sbsrender command line tools. Use when the user asks to script Substance Painter exports, set up texture naming for a game engine, build an export preset, batch cook or render Substance materials, or troubleshoot missing or misnamed texture maps.
---

# Substance texturing automation

Script repeatable texture exports from Substance 3D Painter and batch processing of Substance 3D Designer materials.

## When to use

- Exporting all texture sets of a Painter project with one preset and consistent names.
- Batch cooking .sbs graphs to .sbsar and rendering their outputs at set sizes.
- Fixing naming, channel packing or bit depth problems in exported maps.

## When not to use

- Painting or authoring materials by hand. This skill covers automation and export only.
- Engine side import settings beyond naming and channel layout; point to the engine's docs.

## Before you start

- Ask for the Painter and Designer versions. The Painter Python API (`substance_painter` module) changes between releases; check the "Substance 3D Painter Python API" docs for the user's version.
- Ask for the target: engine or renderer, shader workflow (metallic roughness or specular glossiness), file format, bit depth, resolution, and the exact naming pattern the pipeline expects.
- For Designer batch tools, confirm the user has the command line tools (`sbscooker`, `sbsrender`) installed with Designer or the Automation Toolkit.

## Workflow

### Painter: export with a script

1. Run scripts from the Python menu or as a plugin in the user's Painter `python/plugins` folder. A plugin file defines `start_plugin()` and `close_plugin()`.
2. Build an export config and call the export function:

```python
import substance_painter.export as export
import substance_painter.project as project
import substance_painter.resource as resource
import substance_painter.textureset as textureset

assert project.is_open()

preset = resource.ResourceID(context="starter_assets",
                             name="PBR Metallic Roughness").url()

config = {
    "exportShaderParams": False,
    "exportPath": "C:/exports/hero",
    "defaultExportPreset": preset,
    "exportList": [{"rootPath": ts.name()} for ts in textureset.all_texture_sets()],
    "exportParameters": [{
        "parameters": {"fileFormat": "png", "bitDepth": "8",
                       "paddingAlgorithm": "infinite"}
    }],
}

result = export.export_project_textures(config)
if result.status != export.ExportStatus.Success:
    print(result.message)
for stack, files in result.textures.items():
    print(stack, files)
```

3. For a custom preset, either reference one the user saved in their shelf (get its URL from the Export Textures dialog or the shelf resource) or define `exportPresets` inline in the config with `maps` that map source channels to output channels. Check the export config section of the API docs for the exact keys before writing an inline preset.
4. Naming: preset output names use tokens such as `$mesh`, `$textureSet` and `$udim`. Match the pipeline's pattern exactly, for example `T_$textureSet_BaseColor`.
5. Channel packing: an ORM map puts ambient occlusion in R, roughness in G and metallic in B. Confirm the order the target shader expects.

### Designer: cook and render in batch

1. Cook a graph to a .sbsar: `sbscooker --inputs material.sbs --output-path out/`.
2. Render all outputs of a .sbsar: `sbsrender render --input out/material.sbsar --output-path textures/ --output-name "{inputGraphUrl}_{outputNodeName}" --set-value '$outputsize@11,11'`. The output size value is log2 of the pixel size, so `11,11` is 2048 by 2048.
3. Set exposed parameters with more `--set-value name@value` pairs. List a file's graphs, inputs and outputs with `sbsrender info --input file.sbsar`.
4. Run `sbscooker --help` and `sbsrender render --help` on the user's install to confirm flags, since they vary between versions.
5. For larger pipelines, the Automation Toolkit Python package (`pysbs`) can edit .sbs graphs. Check its docs and license terms before you plan on it.

## Checks / Common mistakes

- Texture set names with spaces or odd characters end up in file names. Rename sets in Painter or sanitize in the pattern.
- Normal map format: DirectX (Y down) versus OpenGL (Y up). Match the engine, or green channel lighting looks inverted.
- Color space: base color is sRGB, while roughness, metallic, normal and AO are linear. Check engine import settings match.
- Bit depth: 8 bit normal maps can band; use 16 bit where the pipeline allows.
- UDIM projects need `$udim` in the name or files overwrite each other.
- Padding: set dilation so mip maps do not bleed seams.
- Open one exported map of each type and check it before reporting success.

## Output

- The script or command lines, and where to run them.
- The export preset definition or the name of the preset used.
- The list of files produced and any texture sets or graphs that failed.
