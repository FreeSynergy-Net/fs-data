# Checklist fs-data

- [ ] Check T-F1 against the real block catalog (block `table-edit`, forms `rows@1.0.0` scope kind, `single-record@1.2.0`) and run `fs-starter --sample-data --picture` (owner: forms)
- [ ] Block `table-edit` (fs-components-fields `table_edit`, rev 677902b6, branch components-070-r5) registered in the block catalog; triggers `cell-edited` and `row-add-requested` mapped to `table.record.edit` / `record.add` (owner: components, forms)
- [ ] Host: a cell edit carries `expect` (revision) to `table.record.edit`; a stale revision is refused and shown on the cell (owner: contracts)
- [ ] Refusal sentences for the text keys `table.refusal.<problem>` have one owner (the module table texts, defined once); today no file holds them (owner: contracts)
- [ ] Single-record form `single-record@1.2.0` window for one record (needs `table.record.get`); not in T1-F1 yet
- [ ] Capability `tables` in fs-kernel-interfaces `schema/capabilities.txt`; then check the key in scaffold.toml (owner: contracts)
- [ ] Add `[contract]` and `[ci]` blocks of scaffold.toml once fs-module-table has its contract id and the CI pin is chosen
- [ ] The program opens as the command `fs-data`: the starter must start `fs-forms-run` with this blueprint (owner: forms)
- [ ] Windows: the release caller builds the x86_64 MSI (data kind, `windows-targets: "x86_64"` set); confirm the smoke test starts it there (needs a tag run)
- [x] 16.12. Sample data: the window points to the fixed source `table.books` (the ten Books of the module table, forms 0.10.0); needs starter 0.7.0
- [ ] T2 (later): kind editor form (`table.kind.create`, `table.kind.field.add`); measure column after UN-2 is tagged
- [ ] T2: a kind chooser replaces the fixed scope "Books" in forms/T-F1-table.toml (the window shows only the sample kind) (16.12.2026)
- [ ] Edit window: the block `table-edit` (events CellEdited, RowAddRequested) and the action trigger words `cell-edited`, `row-add-requested` are not in the host contract (starter main 0.7.0, forms 0.9.0); until they are, the window is a read-only `grid` (16.12.2026). Put the two `[[action]]` blocks and `block = "table-edit"` back when C2 lands them (owner: forms, asked of C2)
- [ ] The `[[message]]` rows at the end of forms/T-F1-table.toml copy texts/*.mf2 so the window shows words, not keys (16.12.2026); delete them when the host reads the text objects of `texts/` (fs-tasks card, CUT-text-objects TX-reader; owner: forms). Heads done (2026-12-16): `channel-label` (Book), `field-title`, `field-pages`, `field-weight` are text objects with `[[message]]` rows, so the host default "Person" no longer shows. Still open (owner: components/forms): the grid repeats the title as first column AND as field column; the weight shows the raw unit `ucum:g` (a Shows/Measure card, C3)
- [ ] The empty table offers "new row" as an action, and the menu line "New row" works: table.record.add declares `value.<field>`, which the forms host does not expand into one field per field of the kind, so the dialog cannot ask for a title (owner: forms and module table). 16.12.2026: the menu entry "New row" (with the Table menu), its texts and the empty-state sentence are removed until this works; bring them back then.
