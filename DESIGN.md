# FreeSynergy Data - design

Status: slice T1 is a description-only data package (no program code, by design: rule 12). What is not built says so.

## Place in the model (ADR 0076)
Information resources of the kind 'table / structured data'. Formulas are read from open engines (IronCalc was evaluated).

## Standards
OpenDocument Spreadsheet (`.ods`, ISO/IEC 26300); CSV/JSON import and export.

## Slice T1
One window: the records of one kind as an editable table (forms description `forms/T-F1-table.toml`). The module `table` owns kinds and records (commands `record.list`, `record.add`, `record.edit`); the cell is the component `table_edit` (events `CellEdited`, `RowAddRequested`). A refusal is shown on the cell. Sample data is the module's kind "Books". Not yet: kind editor (T2), measure column, spreadsheets.

## Rules that apply to every FreeSynergy program
- One program, one interface (ADR 0050); commands with `supported` (ADR 0066); capabilities (ADR 0068).
- One manifest (actions, objects, attributes) produces menus, workflow building blocks, REST (OpenAPI), MCP tools and the
  catalog entry (ADR 0076 section 2).
- Layers are separate (ADR 0074): the program delivers functions and data, a frontend arranges, a style styles; motion and
  sound are their own layers. No colors, spacing or fonts in the program.
- Every program ships a default frontend and has at least two frontends in the end.
- Own data stays in the person's own data folder; sync and storage follow fs-objects and fs-files.

## Related decisions
ADR 0076; ADR 0073 (collaboration). All decisions: [fs-documentation](https://github.com/FreeSynergy/fs-documentation).

## Open
See `CHECKLIST.md`.
