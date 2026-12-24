---
name: chart-house-style
description: Applies a company's chart house style to Excel and PowerPoint charts, including theme colors, fonts, data labels, axis formatting and chart sizes, using chart templates (.crtx), Office themes (.thmx) or python-pptx and openpyxl scripts. Use when a user asks to make charts match the brand, apply a chart template, restyle charts in a deck or workbook, fix inconsistent chart colors or fonts, create a .crtx file, or batch-format charts in .xlsx or .pptx files.
---

# Chart House Style

Makes every chart in a workbook or deck follow one written house style: same palette, fonts, label rules and sizes.

## When to use

- A user has a brand guide or a "golden" chart and wants other charts to match it.
- A deck or workbook mixes default Office colors, odd fonts and inconsistent label formats.
- A team wants a reusable chart template (.crtx) or theme (.thmx) for future work.

## When not to use

- Designing a new brand palette from scratch (that is a design task; ask for the brand guide).
- Charts made in BI tools (Power BI, Tableau) or code libraries; those have their own theme files.

## Before you start

Ask for or confirm:

1. The style source: a brand guide, an existing .crtx or .thmx, or one chart that is already correct.
2. The palette as hex values, in series order, plus the colors for text, gridlines and highlights.
3. Fonts for titles, axis labels and data labels, with sizes. Check the font is installed on the machines that will open the file; otherwise Office substitutes it.
4. Number formats (thousands separator, decimals, units such as "$m" or "%"), and where labels go.
5. Target sizes: chart width and height in inches or cm, per slide layout or sheet.
6. Office platform and version (Windows, Mac, Microsoft 365 web). Some template features differ by platform.

## Workflow

### 1. Write the style down as a spec

Turn the guide into a short table before touching files:

| Element | Rule |
|---|---|
| Series colors | 1: #1F4E79, 2: #2E75B6, 3: #9DC3E6, highlight: #C00000 |
| Title | Font, size, bold, left-aligned or none |
| Axis labels | Font, size, color; no axis line or light gray |
| Gridlines | Major horizontal only, light gray, 0.5 pt |
| Data labels | On or off; number format; position |
| Legend | Position or removed in favor of direct labels |
| Size | e.g. 8 in x 4.5 in on a 16:9 slide |

Use the user's values, not the example ones.

### 2. Put the palette in the theme

Charts take "automatic" colors from the theme's Accent 1 to Accent 6. Setting the theme fixes every chart that uses automatic colors at once.

- PowerPoint: Design > Variants > Colors > Customize Colors. Set Accent 1 to 6, then save. Save the theme with Design > Themes > Save Current Theme (.thmx).
- Excel: Page Layout > Themes > Colors > Customize Colors; Page Layout > Themes > Fonts for heading and body fonts.
- Apply the same .thmx in both apps so pasted charts keep their colors.

### 3. Build and save a chart template (.crtx)

1. Format one chart fully to the spec (fills, fonts, gridlines, labels, legend, size).
2. Right-click the chart area > Save as Template. Office saves a .crtx file in the user's Charts templates folder.
3. To apply it: select a chart > Chart Design > Change Chart Type > Templates > pick the template.
4. Make one template per chart type (clustered bar, line, stacked column). A template stores the chart type with the format.

### 4. Batch-apply with code (many files or charts)

python-pptx can restyle charts in a .pptx:

```python
from pptx import Presentation
from pptx.util import Pt
from pptx.dml.color import RGBColor

PALETTE = ["1F4E79", "2E75B6", "9DC3E6", "C00000"]
prs = Presentation("deck.pptx")
for slide in prs.slides:
    for shape in slide.shapes:
        if not shape.has_chart:
            continue
        chart = shape.chart
        chart.font.name = "Arial"
        chart.font.size = Pt(10)
        for i, series in enumerate(chart.plots[0].series):
            fill = series.format.fill
            fill.solid()
            fill.fore_color.rgb = RGBColor.from_string(PALETTE[i % len(PALETTE)])
prs.save("deck_styled.pptx")
```

- Line series use `series.format.line.color.rgb` instead of a fill.
- Check `chart.has_title`, `chart.has_legend` and `chart.value_axis.has_major_gridlines` and set them to the spec.
- For .xlsx, openpyxl can set series colors on charts it creates, but it does not reliably preserve charts it reads from an existing workbook. For existing Excel charts, use the .crtx route, or VBA in Excel (loop `ActiveSheet.ChartObjects` and call `.Chart.ApplyChartTemplate "path.crtx"`).
- Always write to a new file name and keep the original.

### 5. Sizes and placement

- PowerPoint: set `shape.width` and `shape.height` (EMU; use `pptx.util.Inches`) and align to the layout's content placeholder.
- Excel: Format Chart Area > Size, or set `ChartObject.Width` and `.Height` in points in VBA.

## Checks

- Open every changed file and look at each chart. Check series order maps to the right colors, especially when a highlight color is reserved for one series.
- Charts with "vary colors by point" (pie, single-series bar) use point colors, not series colors; style the points.
- Linked charts (Excel data pasted as linked into PowerPoint) may reset formatting on refresh. Note which charts are linked.
- Check fonts render on the user's platform; a missing font silently falls back.
- Check contrast: text and thin lines on light gray often fail. Do not rely on color alone to separate series; add labels or markers where needed.
- Number formats in data labels come from the source cells unless "Linked to source" is turned off.

## Common mistakes

- Hard-coding colors per chart instead of setting the theme, so the next new chart is off-brand again.
- Applying a bar-chart template to a line chart; it changes the chart type.
- Overwriting the user's original file.

## Output

- The styled files saved under new names.
- The .thmx and .crtx files, if created, with where they were saved.
- The style spec table, and a list of charts that could not be changed automatically and why.
