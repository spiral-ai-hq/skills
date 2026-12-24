---
name: vba-macros
description: Writes, reviews and speeds up Excel VBA macros - Option Explicit, structured error handling with cleanup, fast range work through arrays instead of cell-by-cell loops, turning off screen updating and calculation safely, avoiding Select and ActiveSheet, macro security and trusted locations, and moving macros to Office Scripts (TypeScript) for Excel on the web and Power Automate. Use when the user mentions VBA, Excel macros, .xlsm files, a slow or crashing macro, the VBA editor, Workbook_Open, or converting VBA to Office Scripts.
---

# Excel VBA Macros

Write VBA that is correct, fast, safe to run on other people's workbooks, and know when to move it to Office Scripts.

## When to use

- New macros, or cleaning up recorded ones.
- Macros that are slow, fail halfway, or leave Excel in a broken state.
- Reviewing a macro before running it on real files.
- Porting a macro to Office Scripts.

## When not to use

- Data reshaping that Power Query does better (imports, merges, unpivots).
- Running macros from an unknown source: review the code first, and never enable macros in files from untrusted senders.

## Before you start

- Excel version and platform: VBA runs in desktop Excel (Windows fullest, Mac partial). Excel for the web runs Office Scripts, not VBA.
- A copy of the workbook to test on. Macros cannot be undone with Ctrl+Z.
- Sample data that includes edge cases: blanks, text in number columns, merged cells, hidden rows.
- Files with macros must be saved as `.xlsm` (or `.xlsb`). Files downloaded from the internet may have macros blocked by Windows "Mark of the Web"; check Microsoft's guidance on blocked macros instead of telling users to lower security settings.

## Workflow

1. **Start every module with `Option Explicit`** and declare types.
2. **Use a standard procedure skeleton** that always restores Excel's state:
   ```vb
   Option Explicit

   Public Sub CleanSales()
       Dim calcMode As XlCalculation
       calcMode = Application.Calculation
       On Error GoTo Fail

       Application.ScreenUpdating = False
       Application.EnableEvents = False
       Application.Calculation = xlCalculationManual

       Dim ws As Worksheet
       Set ws = ThisWorkbook.Worksheets("Sales")

       Dim lastRow As Long
       lastRow = ws.Cells(ws.Rows.Count, "A").End(xlUp).Row
       If lastRow < 2 Then GoTo Done

       Dim data As Variant
       data = ws.Range("A2:C" & lastRow).Value      ' read once into an array

       Dim i As Long
       For i = 1 To UBound(data, 1)
           data(i, 2) = Trim$(CStr(data(i, 2)))
           If IsNumeric(data(i, 3)) Then data(i, 3) = CDbl(data(i, 3)) Else data(i, 3) = Empty
       Next i

       ws.Range("A2:C" & lastRow).Value = data       ' write once
   Done:
       Application.Calculation = calcMode
       Application.EnableEvents = True
       Application.ScreenUpdating = True
       Exit Sub
   Fail:
       MsgBox "CleanSales failed: " & Err.Description & " (" & Err.Number & ")", vbExclamation
       Resume Done
   End Sub
   ```
   `If lastRow < 2` matters: a one-cell range returns a single value, not an array.
3. **Avoid `Select`, `Activate`, `ActiveSheet` and `ActiveCell`.** Reference sheets by name or code name and ranges explicitly. Use `ThisWorkbook` (the file containing the code) rather than `ActiveWorkbook` unless the macro is meant to act on whatever is open.
4. **Speed:** arrays instead of cell loops; `Range.Find`, `AutoFilter` or `Application.Match` instead of scanning; `Scripting.Dictionary` for lookups; delete rows bottom-up or with a filtered range in one call.
5. **Errors:** handle expected errors close to where they happen (`On Error Resume Next` for one line, then check `Err.Number` and reset with `On Error GoTo 0`). Never leave `On Error Resume Next` active for a whole procedure.
6. **Safety review before running someone else's macro:** look for `Kill`, `FileCopy`, `Shell`, `CreateObject("WScript.Shell")`, network calls, `SaveAs` overwriting files, `Workbook_Open` and `Auto_Open` code, and hidden sheets being changed.
7. **Distribute:** sign macros with a code-signing certificate, or put trusted files in a trusted location managed by IT. Do not tell users to enable all macros.

## Moving to Office Scripts

Office Scripts use TypeScript and run in Excel for the web (and in recent desktop versions where enabled), and can be called from Power Automate.
```typescript
function main(workbook: ExcelScript.Workbook) {
  const ws = workbook.getWorksheet("Sales");
  const range = ws.getUsedRange();
  const values = range.getValues();          // read once
  for (let i = 1; i < values.length; i++) {  // skip header row
    values[i][1] = String(values[i][1]).trim();
  }
  range.setValues(values);                   // write once
}
```
Differences to plan for: no UserForms, no workbook events like `Workbook_Open`, no local file system or COM access, limits on run time and payload size. Check the Office Scripts documentation on Microsoft Learn for current limits and the API reference. Some VBA macros need Power Automate flows or a redesign instead of a line-by-line port.

## Checks / Common mistakes

- Application settings left off after an error: always restore in the exit block.
- Hard-coded ranges (`A2:C500`) that miss new rows.
- Implicit `ActiveSheet` in `Range("A1")` inside code that switches sheets.
- Dates read as text or US format; use `CDate` carefully and test with the user's locale.
- Recorded-macro noise: `Selection`, `ActiveWindow.ScrollRow`, repeated formatting calls.
- Run on a copy first; compare totals before and after.

## Output

The VBA module (or Office Script), where to put it (module, sheet, or ThisWorkbook), how to run it, what it changes, and the test results on a copy of the workbook.
