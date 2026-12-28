# Project checkpoint

Date: 2026-12-28
Branch: `feature/multilingual-ui-p4-p10`
Base commit: `e9be1c4` (language saving in localStorage/cookie, Settings dialog removed)

## Finished in this round

1. **Assessment and documentation** (new files):
   - `docs/STRUDELOFFICE.md` — central architecture and shared features
   - `docs/ANALYSE.md` — full project assessment, gaps, debt, decisions
   - `docs/ROADMAP.md` — prioritized backlog with milestones
   - `docs/STRUDELTEXT.md`, `docs/STRUDELSHEETS.md`, `docs/STRUDELSLIDES.md`
   - `docs/CHECKPOINT.md` — this file
2. **Calc security hardening** (open findings from the earlier review):
   - `crates/strudel-core/src/calc.rs`:
     - validation caps: `MAX_VALIDATIONS_PER_SHEET = 256`,
       `MAX_VALIDATION_FORMULA_BYTES = 4096`, `MAX_VALIDATION_TEXT_BYTES = 256`,
       `MAX_DV_LIST_SCAN_CELLS = 10_000`;
     - `sanitize_loaded` now clamps ranges, drops unknown kinds, normalizes
       operator/error style, trims and size-checks formulas, truncates texts;
     - `dv_list_values` stops after 10,000 scanned cells and caps output at 500;
     - pivot limits: `PIVOT_MAX_ROWS = 20_000`, `PIVOT_MAX_RANGE_CELLS = 200_000`,
       `PIVOT_MAX_ROW_LABELS = 5_000`, `PIVOT_MAX_COL_LABELS = 256`,
       `PIVOT_MAX_OUTPUT_CELLS = 50_000`; `pivot_compute` refuses oversized
       ranges/results; label lookup uses hash maps instead of linear scans.
   - `crates/strudel-core/src/xlsx.rs`: import stops at 256 validations, skips
     validations with formulas longer than 4096 bytes, adds notes.
   - `crates/strudel-core/src/i18n_data.rs`: 4 new keys in EN and RU
     (pivot range/result too large, validation import notes), sorted.
   - Tests added: `calc::tests_p7::pivot_compute_refuses_huge_ranges_and_too_many_labels`,
     `calc::tests_p7::json_limits_validation_rules_formula_size_and_list_scan`.

## Verification

- `cargo test -p strudel-core` — PASS (221 tests, exit 0).
- `./scripts/build.sh` — PASS (exit 0, final build after one small
  compatibility tweak: empty validation kind maps to `list`);
  `web/pkg/strudel_web_bg.wasm` = 3,638,556 bytes, `strudel_web.js` =
  55,489 bytes, `build-info.js` updated.
- Preview on `http://127.0.0.1:3000/` serves the new `build-info.js`.
- Browser tests against the local preview (one at a time):
  - `test_print_import_export.py`: 379 passed, 0 failed
  - `test_security.py`: 13 passed, 0 failed (also re-run on the final build)
  - `test_calc_functions.py`: 65 passed, 0 failed
  - `test_regressions.py`: 58 passed, 0 failed
- Not run this round: `test_i18n.py`, `test_i18n_v2.py`,
  `test_language_storage.py`, `test_collab.py`, `test_sheet_names.py`,
  `test_user_data.py` (no UI text or language code changed; the catalog test
  and the four suites above cover the changed code).
- Not verified: exports in Word/LibreOffice/Google Docs; no new performance
  measurements.

## Remaining tasks and exact next steps

1. Commit the changed files (not `target/`) and rebuild/verify the preview.
2. P1 documentation sync: update the `README.md` limits table and
   `docs/OPTIK.md` statuses (stale list in `docs/ANALYSE.md` section 5).
3. P2: implement CSV import/export for Calc (core + UI + test), then ODS.
4. P0 follow-up: hostile-archive fuzz pass for DOCX/XLSX/PPTX import; add
   caps for remaining unbounded collections if found.
5. P6: recent documents list and light/dark theme (without a language picker).
6. P7: product decision on Italian.

## Known issues

- README limits table is out of date (says footnotes/columns/text boxes/
  table tab are missing; code and UI have them).
- No CSV/ODS/ODT/ODP support; no PDF writer in Rust.
- Writer pagination is estimated, not a real layout engine.
- Autofilter is display-only; no sheet images; no slide grouping/tables.
- No dark theme; no recent-files list; no Settings dialog by design.
- Italian is not implemented; UI languages are DE/EN/RU.
- Windows/Linux/macOS native builds do not exist (browser app).
- `target/` is tracked in this clone and shows as dirty after builds; never
  stage it.
