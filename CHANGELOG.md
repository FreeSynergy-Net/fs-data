# Changelog

Version = tag.

## 0.0.7

Working version, not tried, may change.

- "Table, Change row" and the row menu (change, delete with a question) use the module commands `table.record.edit` and `table.record.delete`; needs fs-starter 0.14.0.
- Written with the help of Claude Sonnet 5.5 (Anthropic).

## 0.0.6

Working version, not tried, may change.

- "Table, New row" adds a record, one input per column (needs fs-starter 0.13.0).
- Written with the help of Claude Sonnet 5.5 (Anthropic).

## 0.0.5

Working version, only lightly tested, may change.

- The window lists the records of the sample kind "Books" again: the form asks for the table contract 0.1 (the installed module table) and names the kind "Books" as its scope (it asked for contract 0.0 and the placeholder `kind`, so it showed no records).
- The column head is a text object ("Book") instead of the host default "Person". The window shows the title column only; pages and weight are not shown yet.
- The "New row" menu and the empty-list hint are removed and the description says read only: adding and editing do not work yet.
- Written with the help of Claude Sonnet 5.5 (Anthropic).

## 0.0.4

Working version, only lightly tested, may change.

- Release prep: `[ci].release` and the callers use the tool main fad781c4; the generated files (`.gitattributes`, check and windows callers) are regenerated and the `packaging/` files (desktop entry, frontend metainfo, layout) are added by the blueprint. No change of behaviour. Checked only with sample data on the released fs-starter 0.7.0; not yet run against the installed module table. Written with the help of Claude Sonnet 5.5 (Anthropic).

## 0.0.3

Working version, only lightly tested, may change.

- Release fix: the callers and `[ci].release` use the tool sha 9ce464ed (all inner references of the release workflow now point to the catalog that knows the capability `tables` and the modules `survey` and `decision`); v0.0.2 produced no assets and is not used. No change of behaviour.

## 0.0.2

Working version, only lightly tested, may change. Needs fs-starter 0.7.0 or newer (forms 0.10.0).

- Checked with sample data on the released starter 0.7.0, not against the installed table module.
- The sample data of the window is the fixed source `table.books` (the ten Books of the module table), so the table shows real books with title, pages and weight.
- The window opens against the starter main (0.7.0, forms 0.9.0): the table is the read-only block `grid`; the two edit actions are left out until the block `table-edit` exists; the `[sample]` wish no longer names a `kind` (the host refuses the word). Written with the help of Claude (Anthropic).

## 0.0.1

- Slice T1: data package with one forms description (editable table of one kind), texts en/de; not tagged. Written with the help of Claude (Anthropic).
