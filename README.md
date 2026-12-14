# FreeSynergy Data - data package

fs-data is a **data package**: it holds no program code. The records of a kind a person defines are served by the module `table` (repo `fs-module-table`); the editable table cell is the component `table_edit` of `fs-components-fields`. The program is the description of how to show them.

- `scaffold.toml` - the blueprint: program `data`, capability `tables`, module `table`, component `table-edit`, type `Record`, one frontend.
- `forms/` - T-F1: the records of one kind as a table; a cell edit saves one value, "New row" adds a record.
- `texts/` - words (en, de) as text objects.
- Opens as `fs-data`. Sample data: the module `table` ships the kind "Books" (not copied here).

Part of [FreeSynergy](https://github.com/FreeSynergy-Net). Place in the model: [ADR 0076](https://github.com/FreeSynergy-Net/fs-documentation/blob/main/conventions/decisions/0076-grundmodell.md).

Dual licensed `MIT OR Apache-2.0`. Written with the help of an AI assistant (Claude).

## State

Slice T1: descriptions and texts only; not run against the host yet, not released (no tag). Open items: `CHECKLIST.md`. Design: [DESIGN.md](DESIGN.md).
