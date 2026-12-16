# Changelog

Version = tag.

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
