# Regex Usage and Unification Study

This document catalogs all regular expressions across the codebase that relate to Excel references, paths, sheets, A1 addresses and ranges; illustrates their behaviors with examples; and highlights duplicates and near-duplicates to guide unification.

Contents:
- Per-file regex inventory with examples and outcomes
- Duplicate and near-duplicate patterns (who uses what)
- Recommendations for consolidation and safe abstraction

---

## core/link_analyzer.py

Key patterns:
- External indicator: `\[([^\]]+?\.(?:xlsx|xls|xlsm|xlsb))\]`
  - Purpose: Detect presence of external file tokens like `[Book.xlsx]`.
  - Examples (match → groups):
    - `="[Sales.xlsx]"` → `Sales.xlsx`
    - `=SUM('[C:\Data\\[Sales.xlsx]Q1'!A1)` → `Sales.xlsx`

- External reference (dir/file/sheet/cell or range):
  - `'?((?:[a-zA-Z]:\\)?[^']*)\[([^\]]+\.(?:xlsx|xls|xlsm|xlsb))\]([^']*)'?\s*!\s*(\$?[A-Z]{1,3}\$?\d{1,7}(?::\$?[A-Z]{1,3}\$?\d{1,7})?)`
  - Purpose: Extract dir, filename, sheet and cell/range from `='C:\dir with space\\[Book 1.xlsx]工作 表'!$A$1:$B$10`.
  - Examples:
    - `=VLOOKUP(A1,'C:\dir\\[File.xlsm]Sh 1'!$A$1:$B$10,2,FALSE)` → dir=`C:\dir\`, file=`File.xlsm`, sheet=`Sh 1`, cell=`$A$1:$B$10`
    - `='[File.xls]表一'!A1` → dir=``, file=`File.xls`, sheet=`表一`, cell=`A1`

- Local (quoted): `'([^']+)'\s*!\s*(\$?[A-Z]{1,3}\$?\d{1,7}(?::\$?[A-Z]{1,3}\$?\d{1,7})?)`
  - Example: `='中文 表'!$A$1:$B$2` → sheet=`中文 表`, cell=`$A$1:$B$2`

- Local (unquoted, CN supported): `([A-Za-z0-9_\u4e00-\u9fa5][A-Za-z0-9_\s\.\u4e00-\u9fa5]{0,30})!\s*(\$?[A-Z]{1,3}\$?\d{1,7}(?::\$?[A-Z]{1,3}\$?\d{1,7})?)`
  - Example: `中文表1!A1` / `Sheet 2.1!$B$3:$C$9`

- Current sheet range: `(?<![!'\[\]A-Za-z0-9_\u4e00-\u9fa5])(\$?[A-Z]{1,3}\$?\d{1,7}:\s*\$?[A-Z]{1,3}\$?\d{1,7})(?![A-Za-z0-9_])`
- Current sheet single: `(?<![!'\[\]A-Za-z0-9_\u4e00-\u9fa5])(\$?[A-Z]{1,3}\$?\d{1,7})(?![A-Za-z0-9_:\(])`
  - Examples:
    - `=SUM(A1:B2)` → captures `A1:B2`
    - `=A100+1` → captures `A100`

---

## utils/sanitize.py

- `_EXT_QUOTED_BANG = re.compile(r"'([^']*\[[^\]]+\][^']*)'!", re.IGNORECASE)`
  - Matches quoted external ref segment `'... [file]sheet ...'!`.

- `sanitize_external_refs_in_expr(s)` applies three cleanups:
  1) Collapse doubled quotes: `''...''!` → `'...'!`
     - Regex: `''([^']*\[[^\]]+\][^']*)''(\s*!\s*)` → `"'\\1'\\2"`
     - Example: `=1+''C:\p\[F.xlsx]S1'' !A1` → `=1+'C:\p\[F.xlsx]S1'!A1`
  2) Trim stray spaces around quote/bang: `'  [file]sheet'!` → `'[file]sheet'!`
     - Regex: `'\s*(\[[^\]]+\][^']*)\s*'\s*!` → `"'\\1'!"`
     - Example: `=SUM('  [F.xls]表' ! A1)` → `=SUM('[F.xls]表'!A1)`
  3) Collapse `\\` to `\` inside the quoted external segment (via `_EXT_QUOTED_BANG.sub` callback)
     - Example: `='C:\\dir\\sub\[F.xls]Sh'!A1` → `='C:\dir\sub\[F.xls]Sh'!A1`

- `normalize_windows_external_refs(formula)`
  - Rewrites the directory part using `os.path.normpath`, forces `\\` to `\` and ensures a trailing backslash before `[file]`.
  - Also applies (1) and (2) above afterwards.
  - Example: `='C:/a//b%20c/[F.xlsx]表1'! A1` → `='C:\a\b c\[F.xlsx]表1'!A1`

---

## utils/exploder_helpers.py

- `_EXT_RE`: `'?(?P<dir>(?:[A-Za-z]:\\)?[^']*)\[(?P<file>[^\]]+\.(?:xlsx|xls|xlsm|xlsb))\](?P<sheet>[^']*)'?\s*!\s*(?P<cell)...)`
  - Purpose: Parse external refs and emit structured references.
  - Example: `=SUM('D:\p\[Book.xlsb]中文 表'!$A$1:$A$10)` → kind external, file `Book.xlsb`, dir `D:\p\`, sheet `中文 表`, cell `A1:A10`.

- `_LOC_Q_RE` / `_LOC_U_RE` and `_REL_RE`: same semantics as in `core/link_analyzer.py`.
  - Example locals: `='Sheet A'!B2`, `SheetB!$C$3`, relatives: `=C5+D9`.

---

## utils/progress_enhanced_exploder.py

- Cleanup sequence (equivalent to utils.sanitize but inlined):
  1) `''([^']*\[[^\]]+\][^']*)''(\s*!\s*)` → `"'\\1'\\2"`
  2) `'^'\s*'([^']*\[[^\]]+\][^']*)'\s*'(\s*!\s*)'` → fixes doubled quotes with spaces
  3) `'\s*(\[[^\]]+\][^']*)\s*'\s*!` → `"'\\1'!"`

- External/local/current extractors: aligned to `core/link_analyzer.py` (see code).

- UI helper: `re.compile(r"'[^']*(\[[^\]]+\][^']*)'")` → pull `[file]sheet` for tooltips.

Examples:
- `=INDEX('C:\x\\\[B.xls]S'!A1:B2,1,2)` → cleaned to single backslashes, then parsed and replaced.
- `=SUM(A1:A10)` → range captured.

---

## ui/summary_window.py

- `external_path_pattern = r"'([^']+\\[^\]]+\.(?:xlsx|xls|xlsm|xlsb)\][^']*?)'"`
  - Example: `=SUM('C:\\A\\[F.xlsx]S'!A1)` → `C:\A\[F.xlsx]S`

- `workbook_only_pattern = r"^(.*\\\[[^\]]+\.(?:xlsx|xls|xlsm|xlsb)\])"`
  - Example: `C:\A\[F.xlsx]S` → `C:\A\[F.xlsx]`

---

## core/data_processor.py

- Same as `ui/summary_window.py` for external path aggregation.

---

## utils/excel_helpers.py

- `r"^(.*\\)?\[([^\]]+)\](.*)$"` split dir, file, sheet
  - Example: `C:\p\[Book.xls]表` → dir `C:\p\`, file `Book.xls`, sheet `表`.

---

## utils/openpyxl_resolver.py

- `re.compile(r"^xl/externalLinks/_rels/externalLink(\d+)\.xml\.rels$")`: identify rels.
- `re.compile(r"\[(\d+)\]([^!]+)(!)")` + dynamic `\[{}\]([^!]+)!`: replace `[index]Sheet!` with actual names (quoting when needed).
  - Example: `='[1]My Sheet'!A1` → replace to `='My Sheet'!A1`.

---

## utils/dependency_converter.py

- `re.findall(r"'[^']*'![A-Z]+\d+", formula)` extracts `'... '!A1` for display.
- `re.sub(r'([+\-*/,])', r'\1<br>&nbsp;&nbsp;', temp_formula)` adds HTML line breaks.
- `re.search(r'\[([^\]]+)\]', address)` pulls `[filename]`.

---

## utils/range_utils.py

- `^[A-Z]+\d+$`, `^(\d+):(\d+)$`, `^([A-Z]+):([A-Z]+)$` to categorize and expand ranges.
  - Examples:
    - `1:3` → `A1:Z3` (fallback when wb not readable)
    - `A:B` → `A1:B1048576` (or sheet max)

---

## utils/range_processor.py

- `([A-Z]+\d+):([A-Z]+\d+)`, `([A-Z]+):([A-Z]+)`, `(\d+):(\d+)` with classification by re.match
  - Example: `=SUM(A1:B2)+SUM(A:C)+SUM(2:3)` → captures three ranges.

---

## utils/range_optimizer.py

- `re.fullmatch` on row/col/cell/range + `re.match(r"([A-Z]+)(\d+)")`
  - Example: `B:A` → normalized to `A:B`; `A1:B3` → returns ('range', 'A1:B3').

---

## core/worksheet_tree.py

Representative patterns and examples:
- Split A1: `([A-Z]+)([0-9]+)`
- Normalize external ref: `'([^']*\[[^\]]+\][^']*)'!` via callback.
- External capture: `'([^']*\[[^\]]+\][^']*)'!\$?([A-Z]+)\$?(\d+)` → `'C:\p\[F.xlsb]表'!$A$1` → col `A`, row `1`.
- Local capture: `([A-Za-z0-9_\u4e00-\u9fa5][A-Za-z0-9_\s\.\u4e00-\u9fa5]{0,30})!\$?([A-Z]+)\$?(\d+)`
- Current single (context-guarded): `(?<![!'\[\]A-Za-z0-9_\u4e00-\u9fa5])(\$?[A-Z]{1,3}\$?\d{1,7})(?![A-Za-z0-9_:])`

---

## Solver modules

Shared cleanup (inline duplicates of `utils.sanitize`):
- Collapse doubled quotes: `''([^']*\[[^\]]+\][^']*)''(\s*!\s*)` → `"'\\1'\\2"`
- Trim spaces `"'\s*(\[[^\]]+\][^']*)\s*'\s*!"` → `"'\\1'!"`
- Callback on `'_SAN_EXT_BANG = re.compile(r"'([^']*\[[^\]]+\][^']*)'!", re.IGNORECASE)` to collapse backslashes.

Cross-solver external/local-like reference:
- `'?([^']*\[[^\]]+\][^']*)'?!(.+)` used in index/offset/vlookup/hlookup/xlookup.

Per-solver notes:
- index_solver.py: also `re.match(r'([A-Z]+)(\d+)')` for cell parts; quote-if-needed on sheet.
- offset_solver.py: parses OFFSET args and returns static A1/range.
- vlookup_solver.py / hlookup_solver.py: exact-match FALSE only; compute final cell.
- xlookup_solver.py: vector direction, MATCH to compute offset, build prefix (external/local/current).
- choose_solver.py: `_EXT_REF_RE`, `_LOCAL_Q_RE`, `_LOCAL_U_RE`, `_CURR_RE` unify parsing of chosen arg to reference.
- param_evaluator.py: `_NUM_RE` for numeric; same local/external patterns to read target cell via openpyxl when Excel returns a reference.

Examples across solvers:
- `=INDEX('C:\p\\[B.xlsx]S'!A1:B2,2,1)` → `S!A2`
- `=OFFSET('C:\p\\[B.xlsx]S'!A1,1,2,3,1)` → `S!C2:C4`
- `=VLOOKUP(A1,'C:\p\\[B.xlsx]S'!A1:B10,2,FALSE)` → `S!B<row>`
- `=HLOOKUP(A1,'C:\p\\[B.xlsx]S'!A1:Z3,2,FALSE)` → `S!<col>2`
- `=XLOOKUP(A1,'C:\p\\[B.xlsx]S'!A1:A100,'C:\p\\[B.xlsx]S'!B1:B100)` → `S!B<row>`
- `=CHOOSE(2, A1, Sheet!B2, 'C:\p\\[B.xls]S'!C3)` (choose `Sheet!B2`) → replaced with `Sheet!B2`.

---

# Duplicates and Near-duplicates

Exact duplicates:
- Cleanup trio (''...''! collapse, trim `'`/`!` whitespace, collapse backslashes in quoted external): present in sanitize.py and duplicated inline in all solvers.
- Reference catch-all `'?([^']*\[[^\]]+\][^']*)'?!(.+)` shared by index/offset/vlookup/hlookup/xlookup.
- A1 split `([A-Z]+)(\d+)` used pervasively.

Near-duplicates:
- Local unquoted sheet reference patterns differ slightly (allowance of range, whitespace around `!`, length and char class). Files: exploder_helpers.py, choose_solver.py, progress_enhanced_exploder.py, worksheet_tree.py, param_evaluator.py.
- Current-sheet guarded single patterns have slightly different boundary classes in different modules.
- External extraction uses named vs unnamed groups across files.

---

# Recommendations

1) Centralize external reference sanitation:
   - Replace inline solver cleanups with `utils.sanitize.sanitize_external_refs_in_expr()` and consider `normalize_windows_external_refs()` at exploder-entry.

2) Provide a shared reference pattern module (e.g., `utils/reference_patterns.py`):
   - `re_external_ref(allow_spaces=True, allow_quotes=True)`
   - `re_local_quoted(allow_range=True)`
   - `re_local_unquoted(allow_range=True, allow_spaces_around_bang=True)`
   - `re_current_single(strict_context=0|1|2)`

3) Provide A1 helpers in `utils/address.py`:
   - `parse_cell`, `parse_range`, `num_to_col`, `col_to_num`, `strip_dollars`.

4) Add tests for edge cases: Chinese names, spaces, dots, URL-encoded dir, stray spaces around `!`, doubled quotes, mixed slashes, `[index]` mapping, shorthand ranges.

---

---

## Additional Complex Examples (edge cases)

This section adds non-trivial cases such as URL-encoded paths, Chinese directories, unusual sheet names (spaces, commas, parentheses), stray spaces, doubled quotes, and mixed slashes.

### A) Sanitation (utils/sanitize.py)

Input → sanitize_external_refs_in_expr → normalize_windows_external_refs

1) URL-encoded dir + spaces around bang
- Input: `=SUM('C:/部門A/報表%20資料/[Q1-報告.xlsx]總表 (v2)' ! $A$1)`
- After sanitize_external_refs_in_expr: `=SUM('C:/部門A/報表%20資料/[Q1-報告.xlsx]總表 (v2)'!$A$1)` (trims spaces around `'` and `!`)
- After normalize_windows_external_refs: `=SUM('C:\部門A\報表 資料\[Q1-報告.xlsx]總表 (v2)'!$A$1)` (URL-decoded dir; `\` normalized; ensured trailing `\` before `[file]`)

2) Doubled quotes + extra quotes sandwich + double backslashes
- Input: `=1+'' 'C:\\報表\\2025\\[B.xlsm]Sheet, (East)' ' ''! A1`
- After sanitize_external_refs_in_expr: `=1+'C:\報表\2025\[B.xlsm]Sheet, (East)'!A1` (doubled quotes collapsed; internal `\\`→`\`; stray spaces removed)
- After normalize_windows_external_refs: `=1+'C:\報表\2025\[B.xlsm]Sheet, (East)'!A1`

3) Mixed slashes and missing separator before `[file]`
- Input: `='D:報表/區域/[C.xlsx]Sh 1'!B2`
- After normalize_windows_external_refs: `='D:\報表\區域\[C.xlsx]Sh 1'!B2` (adds missing `\` between dir and `[file]`)

4) Already-quoted sheet with Chinese + dot
- Input: `='C:\數據\[銷售.xlsx]表.甲'!$AA$100`
- After sanitize: unchanged (already clean)

Note: sanitize_external_refs_in_expr only touches quoted external ref segments `'... [file]sheet ...'!` and leaves other parts intact.

### B) Extraction (core/link_analyzer.py, utils/exploder_helpers.py)

5) Unusual sheet name requires quoting
- Input: `='C:\data\[F.xlsx]Sheet, (v2)'!A1`
- External pattern extracts dir=`C:\data\`, file=`F.xlsx`, sheet=`Sheet, (v2)`, cell=`A1`.
- Local unquoted pattern would NOT match `Sheet, (v2)!A1` without quotes; quoted local pattern does.

6) Chinese dir + URL-decoded by helper (when using _normalize_formula_text + os.path)
- Input: `=SUM('D:\部門A\一組\[月報.xls]總表'!A1:B2)` → parsed as external, produces display `[月報.xls]總表!A1:B2` and normalized full path `D:\部門A\一組\月報.xls`.

7) Negative lookaround avoids false hits
- Input: `=SUM(TABLE_A1) + A1` → current-single pattern DOES NOT capture the `A1` inside `TABLE_A1`; DOES capture the standalone `A1`.
- Input: `=_xlfn.XLOOKUP(A1, A:A, B:B)` → captures the `A1` after `(` (boundary ok).

8) Local unquoted with dot and spaces (allowed), but not `#`
- Input: `Sheet 2.1!$B$3:$C$9` → matched by unquoted local pattern.
- Input: `Sheet#2!A1` → NOT matched by unquoted pattern (thus must be `'Sheet#2'!A1` to match quoted pattern).

### C) UI aggregation (ui/summary_window.py, core/data_processor.py)

9) External path aggregation with Chinese + parentheses
- Formula: `=SUM('D:\部門X\[報告.xlsm]總表 (v2)'!A1)`
- `external_path_pattern` finds `D:\部門X\[報告.xlsm]總表 (v2)` for display/grouping.
- `workbook_only_pattern` extracts `D:\部門X\[報告.xlsm]`.

### D) openpyxl external link remap (utils/openpyxl_resolver.py)

10) Index-based link to quoted name
- Before remap in formula: `='[12]Region, East'!B2`
- After remap: `='Region, East'!B2` (quoted retained due to comma and space).

### E) Ranges and shorthand (utils/range_utils.py)

11) Expand row range with fallback
- Input: `1:10` → fallback (no wb size) → `A1:Z10`, start=`A1`.

12) Expand column range to full height
- Input: `A:B` → `A1:B1048576` (or sheet max when wb available).

13) Preserve rectangular range
- Input: `A1:C3` → unchanged (`A1:C3`), start=`A1`.

### F) Solver-specific complex examples

14) INDEX with external Chinese sheet and spaces
- Input: `=INDEX('C:\報表\[月報.xlsx]總表 一'!A1:B3, 2, 2)`
- After sanitation + parse → final static ref: `'C:\報表\[月報.xlsx]總表 一'!B2`.

15) OFFSET with URL-encoded dir and quoted special sheet
- Input: `=OFFSET('C:/Dept%20A/[F.xlsx]Sheet, (v2)'!A1, 1, 2, 2, 1)`
- After sanitation/normalize → prefix `'C:\Dept A\[F.xlsx]Sheet, (v2)'!` → final `Sheet, (v2)!C2:C3`.

16) VLOOKUP with mixed slashes and doubled quotes
- Input: `=VLOOKUP(A1, ''D:\\p/[F.xls]表 甲'' ! $A$1:$B$10, 2, FALSE)`
- After sanitation → `'D:\p\[F.xls]表 甲'!$A$1:$B$10` → final static cell `表 甲!B<row>`.

17) HLOOKUP with Chinese dir and parentheses in sheet
- Input: `=HLOOKUP($A$1, 'E:\部門(東)\[G.xlsm]表(一)'!A1:Z3, 2, FALSE)`
- Final static ref: `表(一)!<col>2`.

18) XLOOKUP with quoted return_array special sheet
- Input: `=XLOOKUP(A1, 'C:\p\[F.xlsx]Sh A'!A1:A100, 'C:\p\[F.xlsx]Sh, (B)'!B1:B100)`
- Final: `'Sh, (B)'!B<row>` (prefix quoted due to comma and space).

19) CHOOSE picking an external reference
- Input: `=CHOOSE(3, A1, 'Sh 1'!B2, 'C:\p\[F.xls]Sh,甲'!C3)`
- Parsed chosen #3 → `'C:\p\[F.xls]Sh,甲'!C3`.

---

---

## 入門速覽（給非 Excel/Regex 讀者）

- Excel 參照類型（以 `!` 分隔工作表與儲存格，俗稱 bang）
  - 外部參照 External: `'目錄\[檔案.ext]工作表'!A1`（注意最外層有單引號）
  - 本地參照 Local：
    - 有引號：`'工作 表'!A1`（表名含空白/逗號/括號/特殊字元時需要）
    - 無引號：`Sheet1!A1`（只含英數/底線/點/空格，長度≤31）
  - 當前工作表 Current：`A1` 或 `A1:B2`（無 `!` 前綴，指向當前表）
- A1 與範圍
  - A1：欄字母 + 列數字（如 `B12`）
  - 矩形範圍：`A1:B10`
  - 行範圍：`1:10`（會擴展為 `A1:Z10` 等）
  - 列範圍：`A:B`（會擴展為 `A1:B1048576` 等）
- 何時需要單引號
  - 工作表名含空白、逗號、括號、非 `[A-Za-z0-9_]` 字元 → 需要引號，如 `'Sheet, (v2)'!A1`
  - 外部參照 `'目錄\[檔案]表'!A1` 固定帶外層引號

---

## Glossary（名詞對照）

- bang：`!`，分隔表名與儲存格
- external ref：外部參照 `'dir\[file]sheet'!A1`
- quoted / unquoted sheet：表名是否以單引號包裹
- A1：Excel 單一儲存格座標（如 `C5`）
- rectangular range：矩形範圍（如 `A1:B10`）
- shorthand range：`A:B`、`1:10` 這類簡寫範圍
- 正則與 Excel 方括號：Excel 中 `[file]` 是語法；Regex 中 `[]` 是字符類，意義不同

---

## 視覺化 Before / After（清洗示例）

- 雙重單引號與空白
  - Before: `=1+'' 'C:\\p\\[F.xlsx]Sh' '' ! A1`
  - After:  `=1+'C:\p\[F.xlsx]Sh'!A1`
- URL 編碼與反斜線正規化
  - Before: `='C:/部門A/報表%20資料/[Q1.xlsx]總表'! A1`
  - After:  `='C:\部門A\報表 資料\[Q1.xlsx]總表'!A1`
- 混合斜線與缺少分隔符
  - Before: `='D:報表/區域/[C.xlsx]Sh 1'!B2`
  - After:  `='D:\報表\區域\[C.xlsx]Sh 1'!B2`

---

## Cheat Sheet（常見 regex 與中文解釋）

- 外部參照片段（帶引號 + bang）：
  - `'([^']*\[[^\]]+\][^']*)'!` → 捕捉 `'... [file]sheet ...'!`
- 外部參照（含路徑/檔名/表/儲存格或範圍）：
  - `'?((?:[A-Za-z]:\\)?[^']*)\[([^\]]+\.(?:xlsx|xls|xlsm|xlsb))\]([^']*)'?\s*!\s*(\$?[A-Z]{1,3}\$?\d{1,7}(?::\$?[A-Z]{1,3}\$?\d{1,7})?)`
- 本地（有引號）
  - `'([^']+)'\s*!\s*(\$?[A-Z]{1,3}\$?\d{1,7}(?::\$?[A-Z]{1,3}\$?\d{1,7})?)`
- 本地（無引號，支援中文/空格/點）
  - `([A-Za-z0-9_\u4e00-\u9fa5][A-Za-z0-9_\s\.\u4e00-\u9fa5]{0,30})\s*!\s*(\$?[A-Z]{1,3}\$?\d{1,7}(?::\$?[A-Z]{1,3}\$?\d{1,7})?)`
- 當前表單單格（帶負向邊界，避免誤配函數名）
  - `(?<![!'\[\]A-Za-z0-9_\u4e00-\u9fa5])(\$?[A-Z]{1,3}\$?\d{1,7})(?![A-Za-z0-9_:\(])`
- 矩形範圍（同樣帶負向邊界）
  - `(?<![!'\[\]A-Za-z0-9_\u4e00-\u9fa5])(\$?[A-Z]{1,3}\$?\d{1,7}:\s*\$?[A-Z]{1,3}\$?\d{1,7})(?![A-Za-z0-9_])`

---

## 限制與非目標（Limitations / Non-goals）

- Unicode：現時主要針對 `\u4e00–\u9fa5`（基本中日韓）；未涵蓋擴展平面（如 emoji）。如需擴充，需同步調整字符類與測試。
- 表名長度：常見無引號 pattern 以 `{0,30}` 約束；若要完全貼合 Excel 31 字上限，需留意邏輯與測試一致。
- openpyxl_resolver：屬讀-only externalLink 映射，唔會寫回 Excel 檔。
- Regex 並非單一「萬能式」：維持多條小而準確的模式利於維護與避免誤配。

---

## Do / Don’t（最佳實踐）

- Do：集中在入口（exploder/工具）做外部參照清洗（utils.sanitize），solver 只專注邏輯，避免雙重清洗。
- Don’t：對整段公式做盲目 replace；請限制在 `'... [file]sheet ...'!` 片段之內。
- Do：用帶負向 lookaround 的單格/範圍模式，避免把函數名中的 `A1` 誤配。
- Don’t：在多處 copy/paste 相同 regex；請共用集中模組（未來的 utils.reference_patterns）。
- Do：先做輕量指示檢查（含 `'`, `[`, `]`, `!`）先再跑昂貴 regex；可避免不必要的 backtracking。

---

## 安全與效能

- 大部分 quantifier 有上限（例如欄位寬度、列數字長度），降低 backtracking 風險。
- UI 層（如 summary_window）先做快速指示檢查，再套用完整 regex。
- 清洗步驟分段、只在外部參照片段內處理，避免對整個公式做多次全掃描。

---

## 重複模式合併藍圖（落地指南）

- 立即可行的合併
  - 將所有 solver 內嵌清洗替換為 `utils.sanitize.sanitize_external_refs_in_expr`（必要時入口加 `normalize_windows_external_refs`）。
  - 共用 `'?([^']*\[[^\]]+\][^']*)'?!(.+)` 類的外部/本地泛配 pattern（暫時集中於一處）。
  - 共用 A1 工具（`([A-Z]+)(\d+)` 相關轉換）於 `utils.address`。
- 後續分批
  - 建 `utils/reference_patterns.py`：以函數生成可參數化 regex（是否允許範圍、空白、引號、命名群組）。
  - 在 `xlookup/offset/index` 等 2–3 個模組先落地替換，做回歸測試；再推廣至其餘模組。
- 風險控制
  - 對 near-duplicate 場景（本地無引號、當前單格的邊界集）先保留差異選項；以測試覆蓋後再合併。

---

## 測試矩陣（建議）

- 表名類型
  - 英文、中文、含空白、含逗號、含括號、含點、含 `#`（需引號）
- 路徑類型
  - 正常、雙反斜線、混合斜線、URL 編碼、缺少分隔符（需自動補 `\\`）
- 參照類型
  - 外部 `'dir\[file]sheet'!A1(:B2)`、本地（有/無引號）、當前（單格/矩形）
- 範圍簡寫
  - `A:B`、`1:10`、`A1:B2`、`A1`（應分類與/或擴展）
- 邊界誤配防護
  - `TABLE_A1` 不應匹配；`(A1)` 應匹配；`[1]Sheet!A1` 需在 remap 後正確處理
- 期望產出
  - 解析：`(workbook_path, sheet_name, cell)` 正確
  - 清洗：Before/After 正常；雙重單引號、空白、斜線收斂如預期

---

## FAQ

- Q: 點解唔全部表名都加單引號？
  - A: 會降低可讀性，同時 Excel 對純英數/底線/點/空格且≤31字嘅表名本身就不需要引號。只在必要時加，保持最小變動。
- Q: 點解唔用一條超級 regex 一次解決？
  - A: 可維護性差、誤配風險高、效能不可控。分而治之更穩健。
- Q: 點解外部清洗要集中做？
  - A: 避免 solver 互相疊加副作用（例如多次收斂斜線）、易於測試與審核、提升效能。
- Q: 中文與特殊符號支援到幾多？
  - A: 目前覆蓋基本中日韓（\u4e00–\u9fa5）及常見符號。擴充需調整字符類與測試。

---

## 符號圖例（Regex vs Excel）

- Excel 的 `[file]`：語法中的檔名界定（如 `[Book.xlsx]`）
- Regex 的 `[]`：字符類（如 `[A-Z]`），含義完全不同；若要匹配 Excel 的方括號必須跳脫 `\[`、`\]`

---

（以上章節已全面整合至本文，配合先前的逐檔案清單、重複性統計與複雜案例。）

End of document.
