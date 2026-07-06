# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

This is a **UiPath Studio RPA project** (not a traditional software codebase). It is an attended automation ("Process") called `entryNewUsersToCRM_Enterprise` that:

1. Reads a daily list of customer leads from an Excel file.
2. Validates each lead's email address format.
3. Logs into a CRM system and enters every valid lead.
4. Reports back progress and writes error/status info for failed rows back to Excel.

Business description (from `project.json`): *"Business gets daily emails with list of customers. Robot checks email addresses, enters all new customers to CRM and send any error reports."*

There is no compiled application code, package manager, or test runner — the "source" is a set of `.xaml` workflow files edited visually in **UiPath Studio** (Windows-only). Treat `.xaml` files as structured XML/Windows Workflow Foundation definitions, not as files meant to be hand-written from scratch.

## Repository layout

- `Main.xaml` / `Main.xaml.json` — entry point workflow ("Main Sequence"). Orchestrates the whole process and exposes a single `ProgressMessage` (String) output argument.
- `Workflows/` — reusable sub-workflows invoked by `Main.xaml`:
  - `UserChoosesAnInputExcelfile.xaml` — shows a file picker, outputs `PathToFile`.
  - `GettingExcelFirstSheetName.xaml` — reads a sheet name from an Excel file (`pathtofile` in, `SheetName` out).
  - `Login.xaml` — logs into the CRM (`CrmUrl` in), sets credentials via `CrmUsername` / `CrmPassword` (SecureString).
  - `EnterOneLeadToCrm.xaml` — enters a single lead (`CurrentRow` DataRow, `RowsToProcessCount`, `ProgressIndex` in), returns a `ProgressMessage`.
  - `RetryBlock.xaml` — generic retry wrapper; invokes another workflow file dynamically by path (`ActionWorkflowPath`) with a `WorkflowArguments` dictionary and `MaxRetryNumber`. `Main.xaml` uses it to wrap both "Try to Login" and "Try to enter one lead to CRM" so failures get retried.
  - `Dummy.xaml` — placeholder/test workflow.
- `Input/` — sample Excel input data (`leads.xlsx`, `leads - Copy.xlsx`) used for local runs/testing in Studio.
- `project.json` — UiPath project manifest: name, dependencies (package versions), entry points, runtime options (attended, requires user interaction, persistable, VB expression language).
- `entry-points.json` — Cloud/Orchestrator-facing entry point schema (declares the `ProgressMessage` output).
- `project.uiproj` — legacy Studio project pointer file (name, type, main file).
- `.project/` — Studio-managed metadata: `design.json`, `bookmarks.json`, `PackageBindingsMetadata.json` (activity package binding cache).
- `.settings/{Debug,Design,Release}/` — per-profile default settings for installed UiPath activity packages (Excel, UI Automation, OCR, System, GSuite, CV, Testing, etc.). These are Studio-generated defaults, not hand-tuned business config — leave them alone unless a task specifically requires changing an activity's default behavior.
- `.screenshots/` — captured UI Automation target screenshots referenced by selectors in the workflows (mainly used by `Login.xaml` and CRM-entry activities).
- `.storage/`, `.tmh/`, `.local` (gitignored) — Studio runtime/cache artifacts; not source.

## Key dependencies (from `project.json`)

- `UiPath.Excel.Activities` — reading/writing the leads spreadsheet.
- `UiPath.System.Activities` — data table manipulation, retry scope, logging, dialogs.
- `UiPath.UIAutomation.Activities` — CRM UI automation (login, data entry).
- `UiPathTeam.AttendedRobotStatus.Activities` — reports attended-robot status/progress to the user during a run.
- Expression language: **VB.NET** (`expressionLanguage: "VisualBasic"`) — all inline expressions in the XAML are VB, not C#.
- Target framework: **Windows** (`targetFramework: "Windows"`), attended, requires user interaction, supports persistence (pausable).

## Working with this repository

There is no build/lint/test CLI for this project — everything is authored and run through **UiPath Studio** (Windows) or executed by a **UiPath Robot**. When making changes:

- Edit `.xaml` files as XML; each activity node carries a human-readable `DisplayName` and sometimes a `sap2010:Annotation.AnnotationText` comment — preserve/update these when changing logic, since they are the primary in-workflow documentation reviewers rely on in Studio.
- Keep argument contracts intact: workflows are invoked from `Main.xaml` via `InvokeWorkflowFile` with named `InArgument`/`OutArgument` bindings (see per-workflow argument lists above). Renaming an argument in a `Workflows/*.xaml` file requires updating every caller's argument bindings in `Main.xaml`.
- `RetryBlock.xaml` is a generic invoker: it takes a workflow file path as data (`ActionWorkflowPath`) plus a `WorkflowArguments` dictionary, and calls that workflow dynamically. When adding a new retryable step, wrap it the same way rather than duplicating retry logic.
- Excel column contracts: `OriginalLeads` gains `Status` and `Comment` columns appended during the run; downstream logic (email validation, CRM entry) reads/writes these columns by name — don't reorder/rename them without checking every consumer.
- There is no automated test suite. Validate changes by opening/running the project in UiPath Studio (or via UiPath Assistant/Robot) against the sample files in `Input/`.
- Do not hand-edit the Studio-generated cache/metadata under `.project/`, `.settings/`, `.storage/`, `.tmh/` unless the task specifically requires changing default activity settings or package bindings — these are normally maintained by Studio itself.
