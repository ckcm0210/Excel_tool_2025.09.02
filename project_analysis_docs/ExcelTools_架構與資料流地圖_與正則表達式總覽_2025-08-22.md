# ExcelTools 架構與資料流地圖 ＋ 正則表達式總覽（面向非開發人員）

更新日期：2025-08-22

---

## 0. 文件目的
本文件用淺白方式解釋專案（core / ui / utils）三個資料夾之間的「架構」與「資料流」，以及系統如何用正則表達式（Regular Expressions, regex）去辨識 Excel 公式中的各種參照（例如外部工作簿、同一工作簿其他工作表、當前工作表的儲存格）。

- 門外漢也可讀：刻意避免專業術語堆砌，必要時附例子。
- 快速上手：知道要從哪個模組入手、值是怎樣在系統內傳來傳去。
- 方便維護：集中列出全專案常見 regex 模式與用途，避免重覆與錯配。

---

## 1. 從 10,000 呎高度睇整體
系統係一個桌面工具（Tkinter UI）。主要功能係連到 Excel（COM 連線），掃描工作表上的公式，分類、顯示、解析公式中的參照；亦可以在無 COM 連線（只讀）情況，用 openpyxl 去讀檔案顯示參照值。

- 主程式（`main.py`）建立窗口、模式管理（Normal/Inspect），載入 Workspace 與比較工具頁籤。
- UI（`ui/*`）只負責畫面與事件綁定；真正的邏輯由 `core/*` 執行。
- Core 層處理：
  - Excel 連線/導航（`core/excel_connector.py`）
  - 掃描與過濾顯示（`core/worksheet_tree.py` + `ui/worksheet_ui.py`）
  - 公式分類與參照抽取（`core/formula_classifier.py` / `core/link_analyzer.py`）
  - 詳情面板與 Exploder（依賴 `utils/progress_enhanced_exploder.py` 與各 solver）
- Utils 層提供：
  - 外部引用清理/正規化（`utils/sanitize.py`）
  - 由檔案讀儲存格值（`utils/excel_io.py`）、只讀解析（`utils/openpyxl_resolver.py`）
  - 各類解析器/輔助（range、dependency 轉換、solvers）

---

## 2. 一條使用者操作的資料流（由點擊到顯示）
以下以「用戶在清單中點選一行公式，想睇詳情並跳去該參照」作例子：

1) 用戶點選清單 → 事件由 `ui/worksheet_ui.py` 綁定，呼叫 `core/worksheet_tree.on_select(controller, event)`。
2) `on_select` 根據 Treeview 選中項，交由 `core/details_manager.populate_details_panel(controller, selected_item_id)` 填寫詳情。
3) 詳情面板：
   - 顯示基本資料（公式、結果、顯示值）。
   - 如果 Excel COM 已連線（`controller.xl`/`controller.worksheet` 有值）：
     - 用 `core/link_analyzer.get_referenced_cell_values()` 正規抽取各種參照（外部/本地/當前），
     - 外部單格值透過 `utils/excel_io.read_external_cell_value()` 讀入顯示；本地單格值由 COM 直接讀 `Range(cell).Value`。
   - 如果未連線（只讀）：
     - `core/worksheet_tree` 內建只讀分析流程，用 regex 抽參照，
     - 然後以 `utils.openpyxl_resolver.read_cell_with_resolved_references()` 嘗試從檔案讀值。
4) 用戶如要「Go to Reference」：
   - `core/worksheet_tree.go_to_reference(controller, workbook_path, sheet, cell)` →
   - `core/excel_connector.activate_excel_window(controller)` 提窗 Excel、選取儲存格。

【關鍵概念】controller：
- 是整個 UI 事件傳遞的「資料樞紐」，內含：
  - `xl` / `workbook` / `worksheet`（Excel COM 連線）
  - `view`（畫面控件引用：Treeview、Labels、Notebook 等）
  - `all_formulas`（掃描結果，清單內每一行一個 tuple）
  - `cell_addresses`（Treeview item_id → Address 映射）
  - 各種顯示與行為旗標（`show_formula`、`show_local_link`、`show_external_link`、`use_openpyxl`）

---

## 3. 重要模組與「強耦合」關係（重點檔案）
- `ui/worksheet_ui.py` ↔ `core/worksheet_tree.py`
  - UI 綁定的 handler（filter / sort / select / double-click）全部委派到 `worksheet_tree`。
  - 透過 `controller` 傳遞 UI 與資料（`controller.view`、`controller.all_formulas`）。

- `core/details_manager.py` ↔ `core/link_analyzer.py`
  - 詳情面板如有 COM 連線，會呼叫 `get_referenced_cell_values()`：
    - 外部單格 → 借 `utils.excel_io.read_external_cell_value()` 讀值。
    - 本地單格 → 直接 COM 讀值。

- 只讀模式（無 COM）
  - `core/worksheet_tree.py` 內有只讀分析：正則抽 external/local/current，
  - 單格值改由 `utils.openpyxl_resolver.read_cell_with_resolved_references()` 嘗試讀出。

- 彙總視窗（外部連結統計）
  - `core/worksheet_summary.summarize_external_links()` →
  - `core/data_processor.get_unique_external_links()` 抽外部引用片段 →
  - `ui/summary_window.SummaryWindow` 顯示群組與數量。

- Exploder 與各 Solver
  - `ui/dependency_exploder_view.py` 開啟解析流程 →
  - `utils/progress_enhanced_exploder.py` 做「整段公式 Normalize」→
  - 各 solver（`utils/solvers/*`）在「參數層」做 Sanitize，避免雙重處理。

---

## 4. 值的形狀（資料結構一覽）
- `all_formulas`（List of Tuples）：
  - 形狀：(type, address, formula, result, display_value)
  - 例子：（"external link", "B7", "='C:\\path\\[File.xlsm]Sheet1'!A1", 100, "100"）
- Treeview columns：("type", "address", "formula", "result", "display_value")
- `link_analyzer.get_referenced_cell_values` 回傳：`dict[str, str]`
  - key 例子：`"C:\\path\\File.xlsm|[File.xlsm]Sheet1!A1"` 或 `"Sheet1!A1"`
  - value：例如 "External (OpenPyxl): 123"、"Local: Empty"、"(Range Reference)"
- 只讀解析的參照：`{ display, workbook_path, sheet_name, cell_address, value }`

---

## 5. 正則表達式（Regex）總覽與用途（含檔案位置）
以下選取專案內最常用、最重要嘅 regex。為避免混亂，建議未來集中到 `utils/patterns.py` 供共用。

### 5.1 外部引用（External References）
- 匹配被單引號包住、含 `[file.ext]sheet`、結尾有 `!` 的片段（權威基礎）：
```
'([^']*\[[^\]]+\][^']*)'!
```
  - 位置：`utils/sanitize.py`（_EXT_QUOTED_BANG）等多處
  - 用途：定位外部引用片段，以便清理/正規化或抽取參照。

- 外部單格引用（抽欄與列）：
```
'([^']*\[[^\]]+\][^']*)'!\$?([A-Z]+)\$?(\d+)
```
  - 位置：`core/worksheet_tree.py`、只讀分析 `analyze_formula_references_for_readonly`
  - 用途：抽出（完整外部片段, 欄, 列），方便重建顯示與讀值。

- 另一種外部引用綜合匹配（含可能未引號包裹的情形；包含 range）：
```
'?((?:[a-zA-Z]:\\)?[^']*)\[([^\]]+\.(?:xlsx|xls|xlsm|xlsb))\]([^']*)'?\s*!\s*(\$?[A-Z]{1,3}\$?\d{1,7}(?::\$?[A-Z]{1,3}\$?\d{1,7})?)
```
  - 位置：`core/link_analyzer.py`
  - 用途：同時偵測有無包引號的外部引用，並取得目錄、檔名、工作表、參照範圍（或單格）。

- 只抽 Workbook 部分（用於統計/顯示簡化）：
```
^(.*\\\[[^\]]+\.(?:xlsx|xls|xlsm|xlsb)\])
```
  - 位置：`ui/summary_window.py`

### 5.2 本地引用（同一文件內其他工作表）
- 本地（工作表名稱被單引號包住）：
```
'([^']+)'!(\$?[A-Z]{1,3}\$?\d{1,7}(?::\$?[A-Z]{1,3}\$?\d{1,7})?)
```
  - 位置：`core/link_analyzer.py`

- 本地（未包引號，允許中文字與空白）：
```
([A-Za-z0-9_\u4e00-\u9fa5][A-Za-z0-9_\s\.\u4e00-\u9fa5]{0,30})!(\$?[A-Z]{1,3}\$?\d{1,7}(?::\$?[A-Z]{1,3}\$?\d{1,7})?)
```
  - 位置：`core/link_analyzer.py`、`core/worksheet_tree.py`

### 5.3 當前工作表（相對參照）
- 單一儲存格（避免與其他符號相黏）：
```
(?<![!'\[\]A-Za-z0-9_\u4e00-\u9fa5])(\$?[A-Z]{1,3}\$?\d{1,7})(?![A-Za-z0-9_:\(])
```
  - 位置：`core/link_analyzer.py`、`core/worksheet_tree.py`

- 區間參照（A1:B10）：
```
(?<![!'\[\]A-Za-z0-9_\u4e00-\u9fa5])(\$?[A-Z]{1,3}\$?\d{1,7}:\s*\$?[A-Z]{1,3}\$?\d{1,7})(?![A-Za-z0-9_])
```
  - 位置：`core/link_analyzer.py`

### 5.4 其他輔助
- 將連結分成「路徑／檔名／工作表」三段：
```
^(.*\\)?\[([^\]]+)\](.*)$
```
  - 位置：`utils/excel_helpers.py`

- Excel A1 解析（column letters + row numbers）：
```
^([A-Z]+)([0-9]+)$
```
  - 位置：`utils/excel_io.py`（舊 .xls 讀值）、多處（地址解析）

---

## 6. 正規化（Normalize）與清理（Sanitize）— 有乜分別？點用？
- Normalize（整段公式）：
  - 位置：`utils/sanitize.normalize_windows_external_refs(formula)`
  - 做法：只針對外部引用片段 `'dir[File.xlsx]Sheet'!`，
    - 以 `os.path.normpath()` 整理目錄分隔符（統一為 `\`），
    - 補上缺失的尾部 `\`（如需要），
    - 同時清理多餘的單引號與 `!` 前空白。
  - 何時用：Exploder 層（解析前／解析後）統一一次，避免每個 solver/模組各自處理導致重覆或打架。

- Sanitize（參數層片段）：
  - 位置：`utils/sanitize.sanitize_external_refs_in_expr(s)`
  - 做法：只清外部引用片段裏面的殘留：
    - `''...''!` → `'...'!`（合併雙單引號）
    - `'  [file]sheet'!` → `'[file]sheet'!`（移除不該有的空白）
    - `\\` → `\`（只在外部引用片段裏面收斂）
  - 何時用：各 solver 在把參數交給 Excel 計算前。

【為甚麼要分開？】
- 避免「雙重正規化」：之前出現過 INDEX 解析後外部引用被重覆加引號／路徑錯亂的 bug（見 `project_analysis_docs/issue_INDEX_path_quote_normalization.md`）。
- 現在策略：整段只在 Exploder 做 Normalize；solver 僅在參數層做 Sanitize。

---

## 7. 常見陷阱與風險
- 重覆的 regex 與解析邏輯：
  - `core/worksheet_tree.py`、`core/details_manager.py`、`core/link_analyzer.py`、`ui/summary_window.py`、`core/data_processor.py` 各有一套，
  - 建議集中到 `utils/reference_parser.py` 或 `utils/patterns.py`，減少不一致。

- 不一致的正規化：
  - 某些地方用字串替換（`\\` → `\`）、某些地方用 `normpath`，
  - 會重新引入「雙引號/空白/反斜線」問題。

- 只處理被單引號包裹的情況：
  - UI 統計有時只找 `'<dir>[file]sheet'`，而未處理少見但可能存在的「未包引號」情境。

---

## 8. 建議的後續增強（逐步）
1) 建立 `utils/patterns.py`：集中 regex 常量（並編譯成 compiled patterns）。
2) 建立 `utils/reference_parser.py`：提供 `parse_references(formula, options)`：
   - 輸出 external/local/current（可選是否包含 range、是否返回位置 span）
   - 內部統一：URL decode → `sanitize.normalize_windows_external_refs`。
3) 將 `core/link_analyzer.py`、`core/worksheet_tree.py`、`ui/summary_window.py`、`core/data_processor.py` 改用共用 parser/patterns。
4) 小型效能：把常用 regex hoist 到模組層，避免函式內重覆 compile。
5) 測試：把「Unified_External_Ref_Sanitize_Guide.md」的案例加到 smoke 腳本，配 pre-commit。

---

## 10. 快速對照表（Markdown Table）

### 10.1 常見資料物件與欄位
| 物件 | 欄位 | 所在模組（產出/使用） | 用途 | 備註 |
|---|---|---|---|---|
| FormulaRow | type | 產出：core/excel_scanner.py；使用：core/worksheet_tree.py、ui/worksheet_ui.py | 顯示/過濾公式類型（formula/local link/external link） | 類型判定由 core/formula_classifier.py 協助 |
| FormulaRow | address | 產出：core/excel_scanner.py；使用：core/worksheet_tree.py | Treeview 顯示；導航與 cell_addresses 對應 | 例："B7"、"$A$1"（顯示時會去除 $） |
| FormulaRow | formula | 產出：core/excel_scanner.py；使用：details、summary、exploder | 詳情顯示；正則抽參照；Exploder 解析 | 可能含外部引用片段 "'dir\\[file]sheet'!A1" |
| FormulaRow | result | 產出：core/excel_scanner.py；使用：清單顯示 | Excel 計算結果（原值） | 若空白/錯誤視情況顯示 |
| FormulaRow | display_value | 產出：core/excel_scanner.py；使用：清單顯示 | Excel 顯示值（格式化後） | 例如日期/百分比格式 |
| ReadonlyReference | display | 產出：core/worksheet_tree.py（只讀解析）；使用：details | 參照顯示字串（如 "[File]Sheet!A1"） | 只讀路徑下使用 |
| ReadonlyReference | workbook_path | 同上 | 指向外部文件的完整路徑 | 或 "Current Workbook" |
| ReadonlyReference | sheet_name | 同上 | 工作表名 | 可能需要加引號顯示 |
| ReadonlyReference | cell_address | 同上 | A1 格式地址 | 如 "A1"、"F16" |
| ReadonlyReference | value | 同上 | 讀值結果 | 由 openpyxl_resolver 嘗試讀取 |
| Controller | xl/workbook/worksheet | 維護：core/worksheet_tree.py、core/excel_connector.py | Excel COM 連線 | 未連線時為空 |
| Controller | view | 建立：ui/worksheet_ui.py；使用：core/worksheet_tree.py | UI 控件集合（Treeview、Labels、Entries） | 供事件處理更新畫面 |
| Controller | all_formulas | 產出：core/excel_scanner.py；使用：core/worksheet_tree.py | 清單資料來源 | List[FormulaRow] |
| Controller | cell_addresses | 維護：core/worksheet_tree.py | Tree item → Cell Address 映射 | 導航用 |
| Controller | flags | 維護：ui/worksheet_ui.py | 顯示與邏輯控制（show_*、use_openpyxl） | Tk BooleanVar |
| ReferenceValueMap | key | 產出：core/link_analyzer.get_referenced_cell_values | 參照鍵值（如 "full_path|[file]sheet!A1" 或 "Sheet!A1"） | 用於詳情顯示與導航 |
| ReferenceValueMap | value | 同上 | 顯示來源（External/OpenPyxl/Local/Range）+ 值 | 單格為主，range 顯示標記 |

### 10.2 核心模組與職責速覽
| 模組/檔案 | 主要函式/入口 | 主要用途 | 強耦合對象 | 備註 |
|---|---|---|---|---|
| main.py | ExcelToolsApp / Mode 切換 | 啟動、模式管理、建立 UI | core/mode_manager、ui/worksheet_ui | - |
| core/mode_manager.py | ModeManager | Topmost/Mode 狀態管理 | main.py | NORMAL/INSPECT |
| ui/worksheet_ui.py | create_ui_widgets / bind_ui_commands | 畫面與事件綁定 | core/worksheet_tree | 事件全部委派給 core |
| core/worksheet_tree.py | apply_filter/on_select/on_double_click/go_to_reference | 清單過濾、詳情觸發、導航 | ui/worksheet_ui、core/details_manager、core/excel_connector | controller 為資料樞紐 |
| core/details_manager.py | populate_details_panel | 詳情面板 | core/link_analyzer、utils/excel_io、core/worksheet_tree | 連線/只讀兩條路徑 |
| core/link_analyzer.py | get_referenced_cell_values | 用 regex 抽參照並取值 | utils/excel_io、COM Worksheet | 只處理單格值/區間標記 |
| utils/excel_io.py | read_external_cell_value | 讀外部檔案值（openpyxl/xlrd） | core/link_analyzer | .xls/.xlsx 分支處理 |
| utils/openpyxl_resolver.py | read_cell_with_resolved_references | 只讀模式嘗試讀值 | core/worksheet_tree/details | 支援引號判斷 |
| core/worksheet_summary.py | summarize_external_links | 彙總入口 | core/data_processor、ui/summary_window | - |
| core/data_processor.py | get_unique_external_links | 掃描外部引用片段 | ui/summary_window | 可共用 regex |
| ui/summary_window.py | SummaryWindow | 外部引用統計顯示 | core/data_processor | 有效率快篩與 regex |
| ui/dependency_exploder_view.py | DependencyExploderView | 解析視窗入口 | utils/progress_enhanced_exploder、solvers | - |
| utils/progress_enhanced_exploder.py | 解析流程（Normalize） | 交由 solver 計算並回填 | utils/sanitize、utils/solvers/* | Normalize 單一權威入口 |
| utils/solvers/* | Index/Vlookup/Hlookup/Offset | 參數層 Sanitize + 計算 | utils/sanitize、Exploder | 遵守 Sanitize/Normalize 分工 |
| utils/sanitize.py | sanitize_/normalize_ | 外部引用清理與正規化 | Exploder/Solvers | 防止雙重處理 |
| core/excel_connector.py | reconnect_to_excel/activate_excel_window | COM 連線與提窗 | worksheet_ui/worksheet_tree | 導航與重連 |

---

## 9. 參考與延伸閱讀
- `project_analysis_docs/Unified_External_Ref_Sanitize_Guide.md`
- `project_analysis_docs/issue_INDEX_path_quote_normalization.md`
- `utils/sanitize.py`
- `core/link_analyzer.py`
- `core/worksheet_tree.py`
- `utils/openpyxl_resolver.py`

---

## 附錄：模組關係速覽（文字版）
- main.py → ModeManager、Workspace（UI）
- Worksheet UI（ui/worksheet_ui.py） → handler 事件 → core/worksheet_tree.py
- 詳情（core/details_manager.py） →（如 COM）core/link_analyzer.get_referenced_cell_values → utils.excel_io/openpyxl_resolver
- 只讀分析（core/worksheet_tree.py） → utils.openpyxl_resolver
- 彙總（core/worksheet_summary.py） → core/data_processor.get_unique_external_links → ui/summary_window
- Exploder（ui/dependency_exploder_view.py） → utils/progress_enhanced_exploder → utils/solvers/* → utils/sanitize

---

## 附錄：Mermaid 架構圖（文字化關係圖）
以下使用 Mermaid graph（純文字語法，GitHub/VSCode Markdown 外掛可直接顯示）。若無外掛，亦可當作 ASCII 參考。

```mermaid
graph TD
  A[main.py]<-->B[ModeManager]
  A-->C[Workspace (ui)]
  C-->D[worksheet_ui.py]
  D-->E[worksheet_tree.py]
  E-->F[details_manager.populate_details_panel]
  F-->G[get_referenced_cell_values (core/link_analyzer)]
  G-->H[utils.excel_io.read_external_cell_value]
  G-->I[find_matching_sheet (workbook)]
  E-->J[只讀解析 (worksheet_tree)]
  J-->K[utils.openpyxl_resolver.read_cell_with_resolved_references]
  E-->L[go_to_reference → excel_connector.activate_excel_window]
  E-->M[worksheet_summary.summarize_external_links]
  M-->N[data_processor.get_unique_external_links]
  M-->O[ui.summary_window]
  E-->P[Explode 按鈕 → ui.dependency_exploder_view]
  P-->Q[utils.progress_enhanced_exploder]
  Q-->R[utils.solvers/*]
  Q-->S[utils.sanitize]
```

說明：
- A→B 表示呼叫或相依；雙向箭咀 <--> 表示互相通知或狀態共享。
- 只讀與連線兩條路徑：
  - 連線：E → F → G → H/I
  - 只讀：E → J → K
- 彙總與 Exploder 為平行功能：E 可觸發 M 或 P。

---

## 附錄：資料結構圖（Mermaid Class/ER）
以下用 Mermaid classDiagram 總結系統內最重要的資料形狀（物件/集合）。

```mermaid
classDiagram
  class FormulaRow {
    +type: string
    +address: string
    +formula: string
    +result: any
    +display_value: any
  }

  class ReadonlyReference {
    +display: string
    +workbook_path: string
    +sheet_name: string
    +cell_address: string
    +value: string
  }

  class Controller {
    +xl: COM.Application?
    +workbook: COM.Workbook?
    +worksheet: COM.Worksheet?
    +view: View
    +all_formulas: List<FormulaRow>
    +cell_addresses: Dict<TreeItemId, string>
    +flags: {show_formula, show_local_link, show_external_link, use_openpyxl}
  }

  class View {
    +result_tree: Treeview
    +labels/entries/buttons...
  }

  class ReferenceValueMap {
    +[ref_display_or_key]: string
  }

  Controller "1" --> "*" FormulaRow : all_formulas
  Controller "1" --> "*" ReadonlyReference : parsed in readonly
  Controller "1" --> "1" View : view
  Controller "1" --> "1" ReferenceValueMap : from link_analyzer
```

欄位字典（快速說明）：
- FormulaRow
  - type：公式類型（"formula" | "local link" | "external link"）。
  - address：該公式所在儲存格地址（例如 "B7"）。
  - formula：完整公式字串（通常含 "="）。
  - result：Excel 計算結果（原值）。
  - display_value：Excel 顯示值（格式化後）。
- ReadonlyReference（只讀模式抽出的參照）
  - display：顯示字串，例如 "[File.xlsm]Sheet1!A1" 或 "Sheet1!A1"。
  - workbook_path：檔案完整路徑（或 "Current Workbook"）。
  - sheet_name：工作表名稱。
  - cell_address：A1 格式地址，例如 "A1"。
  - value：讀值結果（可能是 "N/A" 或實際數值）。
- Controller（事件與資料樞紐）
  - xl/workbook/worksheet：Excel COM 連線物件（可能為空，取決於是否連線）。
  - view：視圖組件聚合（Treeview、Labels、Entries）。
  - all_formulas：掃描後的所有公式行（FormulaRow 清單）。
  - cell_addresses：Treeview item → 該行 cell 地址映射。
  - flags：顯示與行為控制的布林旗標。
- ReferenceValueMap（參照值字典）
  - key：可能是 "full_path|[file]sheet!A1" 或 "Sheet!A1"。
  - value："External (OpenPyxl): 123" / "Local: Empty" / "(Range Reference)" 等。

---

## 附錄：操作序列圖（點擊 → 顯示詳情 → 讀值/跳轉）
```mermaid
sequenceDiagram
  actor User
  participant UI as ui/worksheet_ui
  participant WT as core/worksheet_tree
  participant DM as core/details_manager
  participant LA as core/link_analyzer
  participant IO as utils.excel_io / utils.openpyxl_resolver
  participant EC as core/excel_connector

  User->>UI: 點選清單行（Treeview）
  UI->>WT: on_select(controller, event)
  WT->>DM: populate_details_panel(controller, item_id)
  alt Excel COM 已連線
    DM->>LA: get_referenced_cell_values(formula, worksheet, workbook_path, ...)
    LA->>IO: read_external_cell_value(...)（外部單格）
    LA-->>DM: 參照值字典（ReferenceValueMap）
  else 只讀模式
    DM->>WT: （使用內部只讀解析）
    WT->>IO: read_cell_with_resolved_references(...)
    WT-->>DM: ReadonlyReference 清單
  end
  User->>WT: 按「Go to Reference」
  WT->>EC: go_to_reference / activate_excel_window
  EC-->>User: Excel 跳轉到指定儲存格
```

---

## 附錄：ModeManager 狀態圖（Normal / Inspect）
```mermaid
stateDiagram-v2
  [*] --> NORMAL
  NORMAL --> INSPECT: toggle_mode()
  INSPECT --> NORMAL: toggle_mode()

  state NORMAL {
    [*] --> WorkspaceUI
  }
  state INSPECT {
    [*] --> InspectModeUI
  }
```

---

## 附錄：Normalize / Sanitize 流程圖（責任分工）
```mermaid
flowchart LR
  A[原始公式 formula] --> B[Normalize 整段公式\nutils.sanitize.normalize_windows_external_refs]
  B --> C[Exploder 解析 (utils.progress_enhanced_exploder)]
  C --> D[Solver 參數層 Sanitize\nutils.sanitize.sanitize_external_refs_in_expr]
  D --> E[求值/解析 → 靜態參照]
  E --> F[Normalize（可選，用於顯示一致）]
```

