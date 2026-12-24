---
name: excel-power-query
description: Writes and fixes Power Query (M language) queries inside Excel workbooks - imports from CSV, folders of files, other workbooks and tables, type setting, merges (joins) and appends, unpivoting wide tables, parameters read from a worksheet table, custom functions, and refresh errors such as Formula.Firewall and changed column names. Use when the user mentions Power Query, Get and Transform, Get Data, the M language, Advanced Editor, combining files from a folder, unpivot in Excel, or a query that breaks on refresh.
---

# Excel Power Query (M)

Build Excel queries that load and reshape data the same way on every refresh, and survive new files and small source changes.

## When to use

- Repeated monthly or weekly imports that people now clean by hand.
- Combining many CSV or Excel files from a folder.
- Turning wide reports (one column per month) into long tables for pivots.
- Fixing a query that fails on refresh.

## When not to use

- One-off cleanup of a small table: ordinary formulas may be faster.
- Power BI datasets: the M language is the same, but sharing, refresh and gateway setup differ.

## Before you start

- Excel version and platform (Excel for Windows has the fullest Power Query; Mac and web support fewer connectors). Check Microsoft's "Power Query in Excel" availability docs.
- Sample source files, including a messy one, and where they will live (local folder, SharePoint, OneDrive).
- The output shape the user wants: one row per what, which columns, which types.
- Keep source data local; do not paste personal or confidential rows into chat tools or online converters.

## Workflow

1. **Load sources as Excel tables or connectors.** Data > Get Data > From File / From Table/Range. Name every query clearly (`Sales_Raw`, `Sales_Clean`).
2. **Write steps in the Advanced Editor.** A typical clean query:
   ```m
   let
       Source   = Csv.Document(File.Contents(FilePath), [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
       Promoted = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
       Typed    = Table.TransformColumnTypes(Promoted, {
                    {"Date", type date}, {"Region", type text}, {"Amount", type number}}, "en-US"),
       NoBlank  = Table.SelectRows(Typed, each [Amount] <> null),
       Trimmed  = Table.TransformColumns(NoBlank, {{"Region", Text.Trim, type text}})
   in
       Trimmed
   ```
   Pass the culture (`"en-US"`) when converting dates and numbers so a different locale does not break parsing.
3. **Parameters from a worksheet.** Create a one-row table named `Params` with columns like `FilePath`, then:
   ```m
   FilePath = Excel.CurrentWorkbook(){[Name = "Params"]}[Content]{0}[FilePath]
   ```
   Or use Home > Manage Parameters for values set inside Power Query.
4. **Combine a folder of files.**
   ```m
   let
       Files    = Folder.Files(FolderPath),
       CsvOnly  = Table.SelectRows(Files, each Text.Lower([Extension]) = ".csv"
                                             and not Text.StartsWith([Name], "~$")),
       Parsed   = Table.AddColumn(CsvOnly, "Data", each Table.PromoteHeaders(
                     Csv.Document([Content], [Delimiter = ",", Encoding = 65001]),
                     [PromoteAllScalars = true])),
       Keep     = Table.SelectColumns(Parsed, {"Name", "Data"}),
       Expanded = Table.ExpandTableColumn(Keep, "Data", {"Date", "Region", "Amount"})
   in
       Expanded
   ```
   Listing the column names in `ExpandTableColumn` makes the query ignore extra columns instead of failing.
5. **Merge (join) and append.**
   ```m
   Joined   = Table.NestedJoin(Sales, {"CustomerID"}, Customers, {"CustomerID"}, "Cust", JoinKind.LeftOuter),
   WithName = Table.ExpandTableColumn(Joined, "Cust", {"CustomerName"}),
   AllYears = Table.Combine({Sales2025, Sales2026})
   ```
   Check row counts after a merge: duplicate keys on the right side multiply rows.
6. **Unpivot wide reports.**
   ```m
   Long = Table.UnpivotOtherColumns(Wide, {"Product", "Region"}, "Month", "Value")
   ```
   Use "unpivot other columns" so new month columns are picked up automatically.
7. **Custom functions** for repeated logic: `(x as text) as text => Text.Upper(Text.Trim(x))`, saved as its own query and called with `Table.TransformColumns`.
8. **Load** to a table or only to the Data Model (Close & Load To). Staging queries: set to "Only Create Connection".
9. **Refresh** with Data > Refresh All and check the Queries & Connections pane for errors and row counts.

## Common refresh errors

- **Formula.Firewall:** a query combines sources with different privacy levels. Set privacy levels per source (Data > Get Data > Data Source Settings), or restructure so a query reading a parameter does not also read another source in one step. Do not turn privacy checks off for sensitive data without the owner's agreement.
- **"The column 'X' of the table wasn't found":** a step references a renamed column. Avoid steps generated with every column hard-coded (the automatic "Changed Type" after headers), or select columns by name explicitly first.
- **DataFormat.Error converting to number or date:** locale mismatch or stray text; use the culture argument and `try ... otherwise null` with a count of failed rows.
- **Path not found after sharing:** absolute local paths; use a parameter table or a SharePoint connector.

## Checks / Common mistakes

- Compare row counts and totals at each major step against the source.
- Remove the auto-generated "Changed Type" steps that hard-code every column, and type columns once, deliberately.
- Keep step names meaningful; future readers maintain it in the Applied Steps list.
- Large sources: filter and remove columns early.

## Output

The M code for each query (with names), where parameters live, how to refresh, and the check results (row counts and totals compared to source).
