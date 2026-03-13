# Claude Code Instructions for solidworks-addin

## Automatic VBA Code Review

**Whenever you generate or modify VBA code in this repository, you MUST immediately run `/review-vba` on it before presenting the final result to the user.**

This applies to:
- New VBA macros or modules
- Edits to existing VBA code
- Code snippets provided as examples or suggestions

The review checks syntax correctness, validates all function/method calls against the VBA standard library and SolidWorks API, and flags best-practice issues. Fix any issues found before showing the code to the user.

## Project Context

This is a SolidWorks C# add-in project (`fraenkischeAddin`) targeting .NET Framework 4.7.2.
Legacy VBA macros live in `VBA_modules/`.

### Key Technologies
- **SolidWorks Interop:** SldWorks, ModelDoc2, DrawingDoc, PartDoc, AssemblyDoc
- **Excel Interop:** Microsoft.Office.Interop.Excel
- **Pattern:** ICommand interface — each feature is a separate command class in `Commands/`
