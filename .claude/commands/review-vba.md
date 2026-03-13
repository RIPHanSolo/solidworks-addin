# VBA Code Review

Review the VBA code that was just generated or provided. Perform the following checks in order and report findings clearly.

## 1. Syntax Check

Scan the code for common VBA syntax errors:
- Missing `End If`, `End Sub`, `End Function`, `End With`, `Next`, `Loop`, `Wend`
- Unmatched `(` or `)`
- Incorrect use of `:=` (named arguments) vs `=` (assignment)
- Variables used before declaration (if `Option Explicit` is present)
- Invalid use of `GoTo` or undefined labels
- Improper `Select Case` / `End Select` blocks
- String literals missing closing `"`

## 2. Function & Method Validation

For every function or method call found in the code:
- Confirm the function exists in the VBA standard library **or** in the SolidWorks API (SldWorks, ModelDoc2, DrawingDoc, PartDoc, AssemblyDoc, etc.)
- Flag any function that looks misspelled or does not exist
- Check that the correct number and types of arguments are passed
- Verify that return values are used correctly (e.g., not calling a `Function` as a `Sub`)

## 3. Variable & Type Check

- Look for variables used without being declared when `Option Explicit` is active
- Check that `Dim` statements use valid VBA or COM types (`String`, `Long`, `Double`, `Boolean`, `Object`, `Variant`, etc.)
- Warn about implicit `Variant` usage that could hide type errors
- Check that `Set` is used when assigning object references and is **not** used for value types

## 4. SolidWorks API Specifics

When SolidWorks objects are present (SwApp, swModel, swDraw, swPart, swAssy, etc.):
- Verify that the API calls follow the correct object hierarchy
- Check that return values from API calls are validated (e.g., `Is Nothing` checks after `GetComponent`)
- Flag deprecated or renamed API methods if known
- Ensure `swApp.ActiveDoc` casts are appropriate for the document type in use

## 5. Best Practices

- Warn if `Option Explicit` is missing at the top of the module
- Warn about use of `On Error Resume Next` without a subsequent `On Error GoTo 0`
- Flag magic numbers or hard-coded paths that should be constants or parameters
- Note any infinite loop risks (e.g., `Do While True` without a clear exit)

## Output Format

Provide your review in this structure:

```
### VBA Code Review Summary

**Syntax:** ✅ No issues / ⚠️ Issues found
**Functions:** ✅ All valid / ⚠️ Issues found
**Variables/Types:** ✅ OK / ⚠️ Issues found
**SolidWorks API:** ✅ OK / ⚠️ Issues found / ➖ Not applicable
**Best Practices:** ✅ OK / ⚠️ Recommendations

---
#### Issues & Recommendations
[List each issue with line reference if possible, explanation, and suggested fix]

#### Corrected Code (if changes are needed)
[Provide the full corrected code block]
```

If no issues are found in a category, state that explicitly. Be concise but thorough.
