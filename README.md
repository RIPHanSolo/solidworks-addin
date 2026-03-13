# Fraenkische SolidWorks Add-in

A COM-based SolidWorks add-in (AutoKONSTRUKTÉR / Smart Designer) that extends SolidWorks with 9 specialized commands to automate design workflows for the Fraenkische design team. Features include batch BOM export, T-number management, Excel integration, STEP export, and automated drawing generation.

---

## Features

| # | Command | Description |
|---|---------|-------------|
| 1 | **Batch BOM to Excel Export** | Batch-exports Bills of Materials from multiple SolidWorks drawings to Excel files |
| 2 | **Export Bodies to STEP** | Exports individual solid bodies from assemblies as separate STEP (.stp) files |
| 3 | **Load Price from Robot** | Fetches pricing data from an external system and writes it to part custom properties |
| 4 | **Load T-Numbers from Robot** | Retrieves T-number identifiers from an external source with Excel read/write and email notification support |
| 5 | **Merge Excel Files in Folder** | Merges multiple Excel files in a directory into a single combined workbook |
| 6 | **Copy Excels to Desktop** | Copies relevant Excel files to the desktop for quick access |
| 7 | **Update T-Number in Part** | Updates the T-number custom property on SolidWorks parts |
| 8 | **Create Gauge Drawing** | Generates gauge drawings from predefined SolidWorks templates |
| 9 | **Generate Infill** | Generates infill geometry structures via a dedicated GUI dialog |

---

## Architecture

The add-in follows a **Command Pattern** architecture with clear separation of concerns:

```
SWAddinClass (COM entry point)
    └── CommandManagerService   ← Registers toolbar/menu buttons, routes callbacks
    └── FeatureManager          ← Service locator / command registry
            └── ICommand implementations (CMD_1 … CMD_9)
                    └── Services (TNumberAssigner, TNumberExcelReader, CustomPropertyEditor, …)

TaskpaneHostUI (Windows Forms taskpane)
    └── Button click events → FeatureManager.Get<T>().Execute()
```

Key components:

- **`swAddinClass.cs`** — Main COM class (implements `SwAddin`). Handles SolidWorks connect/disconnect lifecycle and bootstraps all services.
- **`FeatureManager.cs`** — Registers all command objects and provides typed lookup.
- **`CommandManagerService.cs`** — Creates SolidWorks command groups with icon strips, wires up callbacks.
- **`Core/ICommand.cs`** — Minimal interface (`Register()` / `Execute()`) implemented by every command.
- **`UI/TaskpaneHostUI.cs`** — Windows Forms `UserControl` docked in the SolidWorks taskpane with tabbed layout.
- **`Services/`** — Shared business logic: T-number assignment, Excel I/O, custom property editing, progress UI.

---

## Project Structure

```
solidworks-addin/
├── fraenkische-SW-addin.sln          # Visual Studio solution
├── fraenkischeAddin/
│   ├── Commands/                     # 9 ICommand implementations
│   ├── Core/                         # ICommand interface, status-bar utility
│   ├── Services/                     # Shared services (T-numbers, Excel, progress)
│   ├── UI/                           # Taskpane and dialog forms
│   ├── Properties/                   # Assembly metadata & embedded resources
│   ├── Resources/
│   │   ├── Icons/                    # Toolbar icon bitmaps
│   │   ├── Manuals/                  # User-facing PDF/DOCX documentation
│   │   └── SWTemplates/              # SolidWorks part/drawing templates
│   ├── swAddinClass.cs               # Add-in entry point
│   ├── FeatureManager.cs
│   ├── app.config                    # Assembly binding redirects
│   └── packages.config               # NuGet manifest
├── VBA_modules/                      # Legacy VBA macros (being migrated)
└── ProgrammingManuals/               # Developer guides & screenshots
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | C# 8.0 / .NET Framework 4.7.2 |
| CAD API | SolidWorks 2021 COM Interop (sldworks, swconst, swcommands, swpublished) |
| UI | Windows Forms + WPF integration components |
| Office | Microsoft Office Interop Excel & Outlook (COM) |
| Build | MSBuild / Visual Studio 2017+ |
| Packages | NuGet (`Microsoft.Office.Interop.Excel`, `System.Drawing.Common`) |

---

## Building

1. Open `fraenkische-SW-addin.sln` in Visual Studio (2017 or later).
2. Restore NuGet packages.
3. Ensure the SolidWorks 2021 interop DLLs are available (referenced from the SolidWorks installation directory).
4. Build the solution — output is `fraenkische-solidworks-addin.dll`.

> **Note:** SolidWorks must be installed on the build machine to resolve the COM interop references.

---

## Documentation

User manuals are embedded in the compiled DLL and are also available in `fraenkischeAddin/Resources/Manuals/`:

- `AUTOKoch - USER MANUAL.pdf` — Full feature walkthrough
- `BOM Export - MANUAL.pdf` — BOM export guide
- `ExportBodiesToSTEP.pdf` — STEP export guide

---

## Changelog

**23.6.2025**
- Added T-Number Manager feature
- Fixed callback organisation
- Established naming convention: `Command_UpdateTNumbers`

**19.6.2025**
- Base project structure created
- `ICommand` interface introduced for extensible command pattern

---

## TODO

- Define indexes on IconStrip and match to all features
- Convert remaining VBA macros to C# `ICommand` implementations
