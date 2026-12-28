# Project checkpoint

Date: 2026-12-28
Branch: `feature/multilingual-ui-p4-p10`
Base commit: `15e71c2` (Calc validation/pivot limits, project docs)

## Finished in this round

1. **CSV import and export for Calc** (roadmap P2 item 1):
   - New core module `crates/strudel-core/src/csv.rs` (registered in `lib.rs`):
     - Import reads `.csv`/`.tsv`, decodes UTF-8 (with BOM), UTF-16 (with
       BOM) and falls back to Windows-1252; detects `;`, `,`, tab or `|`
       as delimiter with quotes tracked across records; RFC 4180 quoting
       (escaped quotes, line breaks in fields); dates/times get the matching
       number format; cells starting with `=` stay formulas.
     - Limits: 50,000 rows, 256 columns, 50,000 filled cells, 32,767
       characters per cell; every cut is named in the import note.
     - Export writes the active sheet with displayed values (no formulas),
       delimiter from the interface language (DE/RU `;`, EN `,`), CRLF line
       ends and UTF-8 BOM; empty sheet gives an empty file.
   - Web UI:
     - `crates/strudel-web/src/lib.rs`: `on_file_bytes` imports `.csv`/`.tsv`
       into Calc (open dialog has a CSV filter and the auto filter lists
       CSV); a ZIP file with `.csv` name still goes through Office import.
     - `crates/strudel-web/src/calc_ui.rs`: Save As offers "CSV-Tabelle
       (.csv)" (active sheet, values instead of formulas); Ctrl+O and the
       open action also accept `.csv`/`.tsv` files; toast names the file.
   - Localization: 10 new exact keys and 1 pattern in EN and RU; three
     existing keys updated (open-dialog message, save-as message, format
     list). Tables stay sorted.
2. **Tests**:
   - `csv.rs`: 6 core tests (parsing/delimiter, import with dates/formulas/
     Latin-1/UTF-16, export and round trip, English conventions, limits and
     notes, empty/binary/name checks).
   - `tests/browser/test_csv.py`: 29 checks (DE import with umlauts, decimal
     comma, formula, date; save-as CSV and download content; round trip;
     EN import/export/labels; bad CSV error).
3. **Documentation sync for this feature**: `docs/STRUDELSHEETS.md`,
   `docs/STRUDELOFFICE.md`, `docs/ROADMAP.md` (P2 item 1 done),
   `docs/ANALYSE.md`, `README.md` (Calc row, test count 227),
   `tests/browser/README.md`, this checkpoint.

## Verification

- `cargo test -p strudel-core` — PASS (227 tests, exit 0).
- `./scripts/build.sh` — PASS (exit 0); `web/pkg/strudel_web_bg.wasm` =
  3,657,613 bytes, `strudel_web.js` = 55,489 bytes, `build-info.js`
  updated (wasmBytes 3657613, jsBytes 55489, cssBytes 112665).
- Preview on `http://127.0.0.1:3000/` serves the new `build-info.js`.
- Browser tests against the local preview:
  - `test_csv.py`: 29 passed, 0 failed
  - `test_print_import_export.py`: 379 passed, 0 failed (re-run after the
    CSV change: save-as modal, xlsx round trips, localized dialogs)
- Not run this round: `test_security.py`, `test_calc_functions.py`,
  `test_regressions.py`, `test_i18n.py`, `test_i18n_v2.py`,
  `test_language_storage.py`, `test_collab.py`, `test_sheet_names.py`,
  `test_user_data.py` (the catalog sort test and the two suites above cover
  the changed code paths).
- Not verified: CSV files in Excel/LibreOffice/Google Sheets; no new
  performance measurements.

## Remaining tasks and exact next steps

1. Commit the changed files (not `target/`) and push; check PR #5.
2. P1 documentation sync: update the `README.md` limits table and
   `docs/OPTIK.md` statuses (stale list in `docs/ANALYSE.md` section 5).
3. P2 next: ODS import/export for Calc (ZIP + `content.xml`), then ODT, ODP.
4. P0 follow-up: hostile-archive fuzz pass for DOCX/XLSX/PPTX import; add
   caps for remaining unbounded collections if found.
5. P6: recent documents list and light/dark theme (without a language
   picker).
6. P7: product decision on Italian.

## Known issues

- README limits table is out of date (says footnotes/columns/text boxes/
  table tab are missing; code and UI have them).
- No ODS/ODT/ODP support; no PDF writer in Rust.
- CSV: one sheet only, no formatting/column widths/merged cells; export
  writes values, not formulas; English dates (`MM/DD/YYYY`) are exported as
  displayed text and are not recognized as dates on import (German
  `TT.MM.JJJJ` and ISO dates are).
- Writer pagination is estimated, not a real layout engine.
- Autofilter is display-only; no sheet images; no slide grouping/tables.
- No dark theme; no recent-files list; no Settings dialog by design.
- Italian is not implemented; UI languages are DE/EN/RU.
- Windows/Linux/macOS native builds do not exist (browser app).
- `target/` is tracked in this clone and shows as dirty after builds; never
  stage it.
