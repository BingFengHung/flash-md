# AGENTS.md - AI Agent & 開發者通用指南 (General Guidelines)

本文件定義通用型 AI Agent 輔助開發、版本控管、Git 提交規範以及 GitHub Actions CI/CD 工作流之標準原則。適用於各式跨平台軟體與 CLI 工具專案。

---

## 🎯 核心原則與開發規範 (Core Guidelines & Rules)

### 1. 🚫 地端零編譯原則 (Zero Local Heavy Compilation)
- **絕對不要在地端執行耗時編譯或產出發布用二進制檔**（例如 `cargo build`、大型原生編譯等）。
- 地端僅進行程式碼編寫、靜態分析、文件修訂與 Git 版本控制。
- 所有發布用的執行檔 (Executable, Binaries) 與產物編譯，**必須完全交由 GitHub Actions 雲端 CI/CD 矩陣執行**。

### 2. 🔢 語意化版本號規範 (Semantic Versioning & Release Tags)
- **每次更新或修改程式碼功能時，必須同時升級版本號**。
- 升級步驟：
  1. 更新專案版本檔中的 `version` 欄位（例如 `Cargo.toml` / `package.json` 的 `v0.x.x` -> `v0.y.y`）。
  2. 完成 Git 提交與推送主分支 (`main` 或 `master`)。
  3. 建立相對應的版本 Tag 並推送至 GitHub（例如 `git tag vX.Y.Z` -> `git push origin vX.Y.Z`）。

### 3. 💬 Commit Message 規範 (Commit Message Standard)
- **所有 Git Commit Message 必須使用繁體中文撰寫**。
- 訊息格式應簡潔明確，說明異動動機與變更內容（例如：`新增自動更新功能 (update 指令)、升級版本至 v0.2.0`）。

### 4. 📚 雙語文件維護 (Bilingual Documentation)
- 保持專案說明文件同步更新：
  - `README.md`（英文版）
  - `README.zh-TW.md`（繁體中文版）
- 兩份文件頂部需互相提供語系切換連結。

### 5. 🔍 GitHub Actions CI/CD 雲端編譯追蹤與驗證 (Mandatory CI/CD Verification)
- **推送 Tag 後必須主動追蹤 GitHub Actions 建置狀態**：
  - 推送 Release Tag 後，Agent 必須透過 `read_url_content` 輪詢或檢查 GitHub Actions Workflow 執行進度與 Release 發布狀態。
  - 若 CI/CD 發生編譯失敗（如依賴版本衝突、型別不相容、警告錯誤等），**必須立即深入定位問題並修復**，重新升級版本號並推送新 Tag，絕不可放任失敗的建置或未發布的 Release。
  - 確認雲端 Release（包含 Windows x86_64 與 aarch64 的 `.zip` 產物）完整發布成功後，方可引導使用者執行更新或結束任務。

---

## 🛠️ Windows API 與 Rust 開發經驗庫 (Technical Gotchas & Best Practices)

為避免重複發生編譯、借用檢查與型別錯誤，於此專案（包含 Windows Shell COM API、egui 與背景服務）開發時請務必遵循以下規範：

### 1. Windows Crate (0.58+) COM 介面與型別規範
- **`IDispatch` 模組路徑**：
  - 正確：`windows::Win32::System::Com::IDispatch`
  - 錯誤：`windows::Win32::System::Ole::IDispatch`（此路徑不存在）。
- **COM 介面 `.cast::<T>()` 方法**：
  - 必須於檔案頂部匯入 `use windows_core::Interface;`，否則在 `IDispatch` 或 COM 物件上呼叫 `.cast()` 會出現 `no method named cast found`。
- **CoCreateInstance 實例結構名稱**：
  - 在 `windows 0.58+` 中，傳入 coclass 實例結構體而非舊版常數：`CoCreateInstance(&ShellWindows, None, CLSCTX_LOCAL_SERVER)`。
- **`SHANDLE_PTR` 轉型為 `HWND`**：
  - `SHANDLE_PTR` 是一個 tuple struct（`pub struct SHANDLE_PTR(pub isize)`），**嚴禁**使用 `hwnd as *mut _` 直轉。
  - 正確寫法：`HWND(hwnd_val.0 as _)`。
- **Win32 API 傳回值型別注意**：
  - `GetParent(hwnd)` 與 `FindWindowW(None, w!("..."))` 在 `windows` crate 中傳回 `Result<HWND, windows::core::Error>`，需先經 `if let Ok(hwnd) = FindWindowW(...)` 或模式匹配處理，不可直接當作純 `HWND` 操作。
    ```rust
    match GetParent(curr) {
        Ok(p) if p.0 != 0 as _ => curr = p,
        _ => break,
    }
    ```
- **COM 方法列舉型別參數**：
  - 例如 `FindWindowSW` 中的 `SWC_DESKTOP` 與 `SWFO_NEEDDISPATCH` 已是型別安全的列舉常數，直接作為引數傳遞即可，切勿強制轉型為 `i32`。
- **Win32 訊息迴圈 `must_use` 處理**：
  - `TranslateMessage(&msg)` 與 `DispatchMessageW(&msg)` 傳回 `BOOL`，必須以 `let _ = TranslateMessage(&msg);` 明確接收，避免 `#[warn(unused_must_use)]` 警告。
- **`PWSTR::to_string()` 傳回值型別注意**：
  - `windows_core::PWSTR`（例如 `IShellItem::GetDisplayName` 傳回之物件）呼叫 `.to_string()` 傳回的是 **`Result<String, FromUtf16Error>`** 而非純字串。必須以 `if let Ok(raw_path) = display_name.to_string()` 解包處理。

### 2. 全域快捷鍵攔截與 Windows 系統選單 (SC_KEYMENU) 衝突解決
- **`Alt + Space` 系統預設選單衝突**：
  - `Alt + Space` 在 Windows 中是歷史悠久的視窗控制選單快捷鍵（`SC_KEYMENU`：還原、移動、大小、最小化、最大化、關閉）。
  - 標準 `RegisterHotKey` 無法在所有視窗上吃掉此系統選單，導致按下快捷鍵時跳出選單而無法順暢預覽。
  - **解決方案**：採用 Windows 低階鍵盤掛鉤 **`SetWindowsHookExW(WH_KEYBOARD_LL, ...)`**，在驅動層攔截 `VK_SPACE + Alt`，並回傳 **`LRESULT(1)`** 徹底吞噬按鍵事件，防止 Windows 彈出系統選單。

### 3. Windows COM 檔案總管路徑正規化 (URL 百分比解碼、Null Byte 與 file:/// 去除)
- **COM 回傳 URI 編碼或 Null Byte 結尾引發 `os error 3 (系統找不到指定的路徑)`**：
  - Windows COM BSTR 傳回的路徑常帶有不可見的結尾 Null Byte (`\0`)，或包含空格時回傳 `file:///C:/.../%20` 等 URL 編碼。
  - 直接以 `std::fs::read_to_string` 或 `path.exists()` 檢驗會直接失敗。
  - **解決方案**：
    1. 強制清除 Null 字元：`raw.trim().trim_matches('\0').trim()`。
    2. 大小寫不敏感去除 `file:///`、`file://` 前綴。
    3. 自訂純數字/位元運算 `url_decode` 還原 `%20` 等特殊字元。
    4. 將路徑斜線一律轉為 Windows 原生反斜線 `\` 比對是否存在。

### 4. 檔案總管多視窗與多分頁焦點競爭 (Strict Foreground Scope Isolation) 與舊檔案殘留防護
- **多個檔案總管視窗同時開啟時誤讀背景視窗問題**：
  - Windows COM 的 `IShellWindows` 列表是依「視窗建立時間」登記，歷史背景視窗會排在當前視窗之前。若背景資料夾先前點選過檔案，全域遍歷時會誤讀取背景視窗殘留的舊檔案。
  - **解決方案**：
    1. **前景視窗嚴格隔離 (Strict Foreground Scope)**：
       - 若前景為檔案總管 (`CabinetWClass` / `ShellTabWindowClass`)，**嚴格跳過所有不屬於該前景 Root HWND 的背景視窗** (`if root_win != root_foreground && win_hwnd != foreground_hwnd { continue; }`)。
       - 若前景為桌面，僅查詢桌面項目；若前景為其他非檔案總管應用程式（如瀏覽器），直接回傳 `None`，嚴禁回退搜尋背景歷史視窗！
    2. **雙軌精確選取 (`SelectedItems` + `FocusedItem` 備援)**：
       - 優先讀取 `SelectedItems()` 中已選取的實體檔案；
       - 若在單擊選取或方向鍵導航下 `SelectedItems` 為空，則透過 `FocusedItem()` 取得當前聚焦檔案（僅限前景視窗內），並嚴格檢驗 `path.is_file()`。
    3. **空狀態重置防護**：
       - 若在空白處點擊或無任何檔案被選取 (`None`)，呼叫 `handle_hotkey_preview` 時必須將 `current_file`、`content` 與圖片狀態完全清空，顯示純淨空狀態卡片，嚴禁殘留前一次開啟的檔案！

### 5. 檔案讀取優先級與 ZIP 記憶體即時解壓預覽
- **資料夾名稱含 `.zip` 造成誤判問題**：
  - 若解壓縮後的實體資料夾名稱帶有 `.zip`（例如 `Downloads\flash-md-windows-x86_64.zip\README.md`），若先做字串匹配會誤判為未解壓檔案。
  - **解決方案**：
    1. `load_file` **永遠第一優先直接嘗試 `fs::read_to_string(path)` 讀取實體檔案**。
    2. 僅在直接讀取失敗且路徑位於 `.zip` 內部時，才啟動 .NET `ZipFile` 記憶體即時解壓引擎進行穿透預覽。

### 6. egui 與 GUI 渲染規範 (CJK 字型與背景常駐喚醒)
- **Windows CJK 中文字型與 Emoji 載入**：
  - `egui` 預設僅內建 ASCII/拉丁字型，若不載入系統 CJK 字型，所有中文、日韓文及 Emoji 都會顯示為方塊 `□` (Tofu)。
  - 必須在 `egui::Context` 初始化時，自 `C:\Windows\Fonts\msjh.ttc`（微軟正黑體）與 `seguiemj.ttf`（Segoe UI Emoji）載入字型數據並插入至 `FontDefinitions` 的 `Proportional` 與 `Monospace` 家族首位。
- **eframe 隱藏視窗「凍結」與 Win32 HWND 強制喚醒機制**：
  - `winit` / `eframe` 在 Windows 下若視窗處於 `Visible(false)` 隱藏狀態，會抑制重繪事件（即使背景執行緒呼叫 `ctx.request_repaint()` 也會被忽略），導致常駐時快捷鍵與系統匣點擊無響應。
  - **解決方案**：
    1. 背景執行緒（快捷鍵、系統匣）收到事件時，必須直接透過 Win32 原生 API `ShowWindow(hwnd, SW_SHOW | SW_RESTORE)` 與 `SetForegroundWindow(hwnd)` 喚醒視窗，從 OS 層強制觸發 Windows 訊息。
    2. 在 `App::update` 中設置 `ctx.request_repaint_after(Duration::from_millis(100))` 保持背景 channel 敏捷輪詢。

### 7. Rust 所有權與借用檢查規範 (Borrow Checker Gotchas)
- **`move` 閉包捕獲 `self` 欄位導致 E0382 所有權轉移 (Move of `self`)**：
  - 在宣告 `let mut layouter = move |ui, string, _wrap_width| { ... }` 閉包時，若在閉包內直接引用 `self.font_scale`，Rust 的 `move` 語意會將整個 `self` 搬移進閉包中，造成閉包宣告之後的程式碼（如 `self.content.clone()`）觸發 `error[E0382]: borrow of moved value: self`。
  - **解決方式**：必須在 `move` 閉包宣告前，先將所有需要存取的 `self` 欄位以局部變數拷貝或克隆（如 `let font_scale = self.font_scale; let font_id_for_layouter = font_id.clone();`），確保閉包僅捕獲純局部變數，絕不搬移 `self`。
- **閉包內部修改 `self` 導致 E0500 借用衝突**：
  - 在 `if let Some(ref val) = self.field` 的外層借用範圍內，傳遞 `|ui|` 閉包並在閉包內部修改 `self` 會觸發 E0500。
  - **解決方式**：先將需要的欄位 `clone()` 或提取出局部變數，在閉包中僅記錄操作旗標（如 `let mut do_action = false;`），待閉包結束後再統一修改 `self`。
- **切片借用與變數所有權移動 E0505 衝突**：
  - 當 `let sub = x.trim_start_matches(...)` 借用了 `x`（傳回 `&str` 參照），隨後又在同作用域嘗試將 `x` 的所有權 move（例如建構結構體 `Struct { x, sub }`）時觸發。
  - **解決方式**：對借用的切片立即轉為獨立擁有之字串 `to_string()`，避免同時持有參照又搬移底層所有權。
- **暫時性值生命週期借用 E0716 錯誤**：
  - 在敘述式中建立暫時陣列切片如 `std::str::from_utf8(&[h1, h2])`，陣列生命週期會在該敘述式結束時被釋放，若外部變數試圖保留其參照會引發 E0716。
  - **解決方式**：使用獨立 `let` 綁定延長生命週期，或使用純數字/位元運算避免建構暫時參照。
- **未使用的公用輔助函式與結構體欄位 (`dead_code` 警告)**：
  - 跨模組公用函式或結構體欄位（如 `set_app_hwnd`、`ReleaseInfo`），若暫未在主流程直接調用，需加上 `#[allow(dead_code)]`，避免觸發編譯警告。

### 8. Windows GUI 子系統 (`windows_subsystem = "windows"`) 與命令列終端機輸出 (`AttachConsole`)
- **CLI 指令輸出被 Windows 吞噬問題**：
  - 當程式為了消除啟動時黑色視窗而宣告 `#![windows_subsystem = "windows"]` 時，Windows OS 會預設分離 (Detach) 標準輸出入 (`stdout` / `stderr`)。
  - 這會導致在 PowerShell 或 cmd 中執行 `flash-md --version` 或 `flash-md --update` 時，`println!` 內容無法顯示於終端機中。
  - **解決方案**：在 `main()` 進入點開頭呼叫 Win32 API **`AttachConsole(ATTACH_PARENT_PROCESS)`**。若程式是從終端機呼叫，將自動接回父行程終端機輸出；若為桌面雙擊開啟，則靜默失敗維持 0 黑框！

### 9. egui::Image (0.29+) 縮放與 ViewMode 模式窮舉規範
- **`egui::Image` 縮放 API**：
  - `egui::Image` 在 0.29+ 中無 `.scale(f32)` 方法，正確的比例縮放方法為 **`.fit_to_original_size(scale: f32)`** 或 `.max_size(Vec2)`。
- **列舉型別 `ViewMode` 窮舉性檢驗**：
  - 當新增 `ViewMode::Image` 等新列舉成員時，務必同步更新所有 `match self.view_mode`（包含全域快捷鍵 `Ctrl + M` 切換邏輯、Toast 提示文字、狀態列以及 CentralPanel 檢視），以避免觸發 E0004 未窮舉錯誤。

### 10. Syntect 語法高亮 LinesWithEndings 與搜尋關鍵字 LayoutJob 規範
- **Syntect 換行字元遺失導致語法著色失效**：
  - `syntect` 的語法分析狀態機預設基於含結尾換行符號的行分析。若使用 `code.lines()`，會自動去除 `\r\n` 與 `\n`，導致跨行註解、多行字串與正規表示式狀態轉移異常。
  - **解決方案**：必須使用 **`syntect::util::LinesWithEndings::from(code)`** 保留行尾 `\n` 傳入 `highlighter.highlight_line(...)`。
- **全域關鍵字搜尋高亮 (Search Highlighting)**：
  - 搜尋關鍵字需支援中文與 Unicode 字元安全切片（使用 `char_indices`），在 `LayoutJob` 中動態將符合片段套用強調背景與前景對比色，支援 Markdown、獨立程式碼與純文字檢視。

### 11. Pulldown-cmark (0.12+) 列舉結構與型別匯入規範
- **`CodeBlockKind` 型別明確匯入**：
  - `CodeBlockKind` 屬於獨立列舉型別，若使用 `CodeBlockKind::Fenced(..)`，必須於檔案頂部匯入 `use pulldown_cmark::CodeBlockKind;`，否則會觸發 `error[E0433]: cannot find type CodeBlockKind in this scope`。
- **`Tag` 與 `TagEnd` 結構體形式變體**：
  - 在 `pulldown-cmark 0.12+` 中，許多 Tag 改為帶有具名字位的結構體變體，如 `Tag::Heading { level, .. }`、`Tag::Link { dest_url, .. }`、`Tag::Image { dest_url, .. }`、`Tag::BlockQuote(..)`，匹配時務必使用結構體語法 `{ field, .. }` 或 `TagEnd::BlockQuote(..)`。

### 12. 編譯警告零容忍規範 (Zero Compiler Warnings Policy)
- **浮點數字面值明確型別後綴 (`_f32`)**：
  - 在 `Stroke::new(1.5_f32, color)` 或各類座標/邊距運算中，浮點數必須明確帶上 `_f32` 後綴，避免觸發 `#[warn(float_literal_f32_fallback)]` 未來相容性錯誤。
- **未使用的局部變數與匯入即時清除**：
  - 嚴格清理未使用的變數（如 `query_len`）與未使用的 Windows API 匯入（如 `GA_ROOTOWNER`），確保 CI/CD 雲端建置 0 警告、0 錯誤通過。

### 13. Windows 11 分頁式檔案總管與核取方塊模式選取規範 (IFolderView & SVGIO_CHECKED)
- **Windows 11 分頁與 XAML 容器 COM 介面降級問題**：
  - Windows 11 的分頁式檔案總管（`md-preview > src` 等分頁架構）在呼叫 `IWebBrowserApp.Document()` 時，若直接透過 `.cast::<IShellFolderViewDual>()` 會因 COM 介面版本跳轉回傳 `E_NOINTERFACE`，導致選取項目完全解析失敗。
- **檔案總管「項目核取方塊」模式 (`SVGIO_CHECKED`)**：
  - 當使用者開啟「項目核取方塊」模式勾選檔案（如 ☑ `main.rs`）時，選取狀態在 Windows 底層不屬於傳統的 `SVGIO_SELECTION`，而是登記於 `SVGIO_CHECKED`。
- **標準解決架構 (原生 ShellView 引擎)**：
  - **步驟 1**：自 `IShellWindows` 取得之分頁物件透過 `IServiceProvider.QueryService::<IShellBrowser>(&sid_s_top_level_browser)` 取得 `IShellBrowser`（`windows 0.58+` 中 `QueryService` 僅需傳入 service GUID，並由泛型型別推導回傳）。
  - **步驟 2**：呼叫 `shell_browser.QueryActiveShellView()` 取得 `IShellView`，並 `.cast::<IFolderView>()`。
  - **步驟 3**：依序呼叫 `folder_view.ItemCount(SVGIO_SELECTION)`、`folder_view.Items::<IShellItemArray>(SVGIO_SELECTION)`、`SVGIO_CHECKED`（支援核取方塊）以及 `GetFocusedItem()` + `SHGetPathFromIDListW(pidl, &mut [u16; 260])`。
  - **步驟 4**：透過 `IShellItemArray.GetItemAt(i).GetDisplayName(SIGDN_FILESYSPATH)` 取得絕對路徑，穿透所有 Windows 10/11 分頁與勾選模式！

### 14. Mermaid 圖表混合渲染架構 (Hybrid SVG Layout + Native Font Overlay)
- **純 SVG 渲染字型丟失與依賴衝突問題**：
  - `egui_extras` 內建的 SVG 渲染器在解析 Mermaid 生成的 SVG 時，因缺乏向量文字路徑化引擎，會忽略 `<text>` 標籤導致方框內文字空白。
  - 若強行引入外部重型套件（如不同版本的 `resvg` / `usvg`），會因依賴樹版本衝突引發雲端 CI/CD 建置失敗。
- **標準混合渲染解決架構**：
  - **步驟 1**：透過 `mermaid_rs_renderer::render(code)` 取得 SVG 字串與 viewBox 尺寸。
  - **步驟 2**：輕量解析 `<text ...>` 節點的座標 `(x, y)`、`text-anchor`、`font-size`、`fill` 與文字內容。
  - **步驟 3**：使用 `egui::Image::from_bytes` 以 `paint_at` 渲染底層 SVG 形狀（節點框、連線、箭頭）。
  - **步驟 4**：使用 `ui.painter().text(...)` 將文字疊加於精確座標上，直接運用 `egui` 已載入的微軟正黑體與 Emoji 字型，兼具 100% CJK 中文支援、深色主題適應、0 外部衝突依賴與 60fps 高效渲染！

### 15. Windows IME (注音/拼音/日文輸入法) Enter 選字確認防誤換行規範
- **IME 選字確認 Enter 伴隨換行問題**：
  - 在 Windows 下使用微軟注音、拼音或日文輸入法時，使用者鍵入 CJK 漢字或候選詞後，會按下 `Enter` 作為組字確認 (Commit)。
  - Windows OS 在送出確認文字後，底層仍會發送 `Key::Enter` 與 `Text("\n")` 事件至佇列中，導致 `egui::TextEdit::multiline` 插入確認文字後又立即額外插入一個換行。
- **標準解決方案 (IME 組字事件狀態機)**：
  - 只依 `Event::Ime` 的組字與確認事件處理確認 Enter，確認結束後清除當次多餘的 Enter／換行事件。
  - 不得以一般 CJK、非 ASCII 文字或貼上內容推測組字確認；普通中文輸入後的 Enter 必須保留。
  - 自動化驗證須同時涵蓋真正組字事件與普通中文／貼上事件；實體 Windows 輸入法仍需裝置驗證。

### 16. egui (0.29+) ScrollArea 雙向滾動狀態與鍵盤導航規範 (Double-Hash 陷阱與 vertical_scroll_offset)
- **`ScrollArea` Double-Hash 陷阱**：
  - 在 `egui` 中若手動透過 `egui::scroll_area::State::load/store` 存取捲動狀態，`ScrollArea::id_source` 內部會執行二次雜湊 (`ui.make_persistent_id`)，導致外部存入的 ID 與內部讀取的不一致，捲動完全無效。
- **`ui.scroll_with_delta` 單幀結算失效**：
  - 在 `scroll.show` 內部呼叫 `ui.scroll_with_delta`，因 ScrollArea 在當前幀已完成佈局與位移結算，若當幀結束即重置 delta，下一幀無法生效。
- **標準解決架構 (官方原生 `vertical_scroll_offset` 雙向滾動引擎)**：
  - **步驟 1**：在主 App 結構體維護 `current_scroll_offset: f32` 實時追蹤視口位置。
  - **步驟 2**：透過官方一級 API **`ScrollArea::vertical_scroll_offset(target)`** 進行精確強制位移。
  - **步驟 3**：每次幀結算時自動回讀 `scroll_out.state.offset.y`，確保滑鼠滾輪與鍵盤操作無縫混合。
  - **步驟 4 (雙軌事件探測器)**：同時監聽 `input.key_pressed` / `input.key_down`（長按連發）以及 `input.events` 中的 `Event::Key` 與 `Event::Text`，確保 Vim `j`/`k`/`g`/`G`、方向鍵 `↑`/`↓` 與 `PageUp`/`PageDown`/`Space` 零漏接！

### 17. UI 模組化拆分與現代卡片設計規範 (Modular View Architecture)
- **單一檔案膨脹與維護性低落問題**：
  - 嚴禁讓單一 `app.rs` 膨脹至數千行，UI 元件與彈窗必須高度解耦。
- **標準視圖模組架構**：
  - 將所有獨立畫面拆分至 `src/views/`（如 `settings_modal.rs`、`empty_state.rs`、`status_bar.rs`、`toc_sidebar.rs`、`editor.rs`、`image_viewer.rs`、`presentation.rs`）。
  - 元件透過純函式接收 `ctx` / `ui` 與狀態，回傳強型別 Action Output（如 `SettingsModalOutput`），`app.rs` 僅專注於生命週期與狀態調度。
  - **現代 Fluent/macOS 卡片設計規範**：偏好設定與彈窗優先採用「分段膠囊控制器 (Segmented Control)」、「整塊互動式功能卡片」與圓角微邊框，避免使用陽春的預設按鈕與單選點。

### 18. Cargo Release 編譯提速與 CI/CD 效能規範 (ThinLTO & Codegen Units)
- **Fat LTO 雲端過度耗時問題**：
  - `[profile.release]` 若設為 `lto = true` 與 `codegen-units = 1`，會使雲端單次 Release 建置耗時長達 5 分鐘。
- **最佳效能配置**：
  - 採用 `lto = "thin"` 配合 `codegen-units = 16`，多核心並行編譯與鏈結提速 60% 以上，二進制體積與執行效能近乎相同。
- **分支極速檢查**：
  - 在 `ci.yml` 中善用 `Swatinem/rust-cache@v2`，達成 15 秒內完成雙架構（x86_64 / aarch64）型別安全驗證。

### 19. 全面單元測試與功能回歸防護規範 (Automated Unit Testing & Regression Guard)
- **新功能覆蓋與歷史功能劣化問題**：
  - 隨著專案模組擴充，未受測試保護的核心邏輯（如 Markdown 大綱解析、投影片分頁、心智圖樹狀幾何、搜尋索引匹配、設定檔序向化與自動更新版本比較）容易在重構或新增功能時被意外破壞。
- **標準單元測試架構**：
  - 核心模組（`markdown.rs`、`views/mindmap.rs`、`config.rs`、`updater.rs`）必須內嵌 `#[cfg(test)] mod tests` 單元測試套件。
  - 涵蓋場景：
    1. **語法與大綱解析**：各級標題提取、Slug 唯一性去重流水號、投影片 `---` 分割與 YAML frontmatter 過濾。
    2. **文字與表格引擎**：中英文字數統計、CSV/TSV 帶引號欄位解析、JSON 美化/壓縮與壞損容錯。
    3. **心智圖演算法**：樹狀層級建立、清單項嵌入、行內語法過濾與節點收折高度幾何計算。
    4. **設定與版本控制**：偏好設定 JSON 雙向讀寫與損壞回退、語意化版本號比較。
  - **CI/CD 自動化防線**：在 `ci.yml` 與 `release.yml` 的建置流程中強制加入 `cargo test --verbose`，只要有任何一項歷史或現有測試失敗，即刻中斷建置並阻擋發布，徹底根絕功能回歸劣化！

### 20. 檔案安全、更新與快取回歸規範 (v1.0.104)
- 原始類型由 `DocumentKind` 管理，圖片、PDF 與 ZIP 內容不得寫回原始檔案；儲存使用同目錄暫存檔與原子替換，遇到外部修改保留草稿。
- 開新檔必須完整讀取成功後才替換目前狀態；未儲存修改經儲存、捨棄或取消流程後才可切換、退出與更新。
- 更新器必須確認程序退出狀態、正確架構的 PE 格式，替換失敗回復備份；錯誤與「已是最新版本」分開回報。
- 快取必須以內容或修改版本區分；修改、重載後同步更新心智圖、圖片與搜尋。搜尋定位依實際文字排版，不得估算原始 Markdown 行高。
- CI 同時覆蓋 main 與其他分支，執行 `cargo fmt --all -- --check`、Clippy、`cargo test --verbose --locked` 與雙架構建置；Release 必須等待相依安全稽核通過。main 的新版本通過全部檢查後，由 CI 自動建立版本標籤並發布兩個架構的已驗證產物；已發布版本不重複發布。

### 21. 表格、章節定位與快捷鍵時序規範 (v1.0.105)
- Markdown 表格必須先量測各欄寬度，再依換行後的最大儲存格高度配置整列；窄視窗使用水平捲動，不依賴 Grid 的前一幀估算欄寬。
- egui 巢狀水平 ScrollArea 結束時也會取走垂直捲動請求；標題目標需等整份文件與所有巢狀表格渲染完成後才送出，並驗證實際 offset 與標題位置。
- Alt+Space 掛鉤僅捕捉按鍵當下的前景 HWND 並送出序號。COM 查詢由單一背景執行緒執行，查詢前後與 UI 接收端都拒絕過期序號。
- 背景查詢先送事件，再喚醒視窗而不取得焦點；新文件讀取成功後才由 UI 取得焦點，禁止因查詢視窗晚於焦點切換而預覽錯誤檔案。
- 切檔使用目錄快取，開新文件以獨立預覽代數隔離舊捲動與動畫狀態；重載同一文件保留閱讀位置。


### 22. 操作與效能驗證規範 (v1.0.106)
- 檔案、PDF／ZIP、圖片解碼、語法／Mermaid 初始化及首次目錄掃描在單一背景載入器執行；圖表渲染不得長時間持有全域快取鎖。請求使用序號合併，接收端確認序號與內容版本，關閉、取消或新增草稿後拒絕晚到結果；讀取失敗保留原文件並讓導航游標繼續前進。
- 原生視窗快取需確認 HWND 仍有效且屬於目前程序；初始標題查找失敗時，以程序 ID 與應用程式標題前綴列舉主視窗，避免動態標題或過期 HWND 阻擋常駐喚醒。原生測試也應依程序 ID 查找。
- 表格分配完整捲動高度，但只繪製可見列與欄；搜尋索引涵蓋未繪製的列，列高依多行內容決定，快取鍵包含分隔符號。搜尋定位和大綱定位都等巢狀捲動區結束後提交。
- 長按捲動依經過時間計算，禁止每幀固定加大位移；Ctrl+P 不得觸發簡報，設定與文字輸入焦點不得觸發文件導航，圖片縮放不得修改文字比例。
- 自動儲存檢查尚未到期時必須再次排程剩餘時間；只依 IME 組字／確認事件過濾 Enter，禁止以一般 CJK 文字或貼上內容判斷確認鍵。
- CI 在 Windows 跑實際 App 操作回歸、正式版八種預覽情境的 CPU 排版／圖形生成量測與原生視窗啟動／訊息回應檢查；只在測試副本配置經 SHA-256 驗證的 Mesa 軟體 OpenGL，禁止將測試驅動加入發布套件。
- 效能結果需區分冷啟動與熱快取平均／p95；雲端量測不得宣稱已驗證使用者電腦的 GPU、檔案總管分頁或系統 IME。

### 23. 交互狀態與格式回歸規範 (v1.0.107)
- 大綱、Markdown 預覽與心智圖必須共用解析後的 canonical heading ID；自動 ID 預先避開所有明確自訂 ID，圖片標題的定位矩形涵蓋整個標題區塊。
- 表格搜尋先在所屬水平 ScrollArea 提交水平定位，再於所有巢狀區結束後提交文件垂直定位；驗證命中文字位於實際 clip rect 內。
- 搜尋單行 TextEdit 在 Enter 當幀可能失去焦點，需接受 lost_focus 並重新 request_focus；Ctrl+F 由編輯／簡報／心智圖返回支援搜尋的預覽，保留草稿。
- 離開簡報使用同一狀態清理流程，包含工具列與快捷鍵；大綱不在編輯器／簡報顯示。工具列 Close 必須走 PendingAction 流程，避免繞過未儲存確認。
- 快取切檔先驗證資料夾一致；檔案刪除後依排序插入位置選擇相鄰檔案。目錄變更使用獨立背景掃描器與序號合併，開新文件／清空時取消過期掃描。檔案載入中的快捷鍵也必須尊重搜尋／編輯輸入與設定焦點。
- 已識別圖片格式的解碼 feature 需在直接 image 相依中明確啟用，不得只依 Cargo.lock 推測可用性；TIFF 必須有 encode／decode 回歸。GIF 使用 egui 動畫解碼器而非靜態 Raster，測試實際不同時間的 texture 上傳；BOM 只在解析時去除，JSON 寫回保留原始 BOM。標準 JSON 重寫按鈕不得用於 JSON Lines／JSONC／JSON5。
- Explorer 選取只接受實體檔案或有效 ZIP 虛擬路徑，不接受資料夾。ZIP 路徑匹配需尋找實際 archive 檔案，跳過名稱含 `.zip` 的資料夾。

### 24. 冷幀與虛擬程式碼規範 (v1.0.108)
- 大型 CSV／TSV 的短儲存格量測需重用實際 glyph advance、pair kerning 與像素取整，禁止用平均字寬猜測。換行或需要自動折行的儲存格仍採真正 galley 列高；只為可見格與搜尋目標生成短文字 galley，快取鍵包含 DPI。
- 獨立程式碼預覽只排版可見行，搜尋索引涵蓋完整原始碼，目標使用該行實際 galley 游標座標。行號、CRLF、中文位元組範圍、長行截斷與完整複製需有回歸。
- 語法上色在可取消的單一背景工作執行，僅保留最新待處理來源，避免快速編輯排隊複製大量字串；依文件、語言、主題拒絕過期批次。保留多行語法狀態，UI 不等待上色。
- CI 同時限制代表性 CSV／程式碼冷幀與遠處搜尋耗時；程式碼熱快取量測需等上色完成，並檢查批次上色套用時未卡住介面。不得只量測尚未上色的空快取狀態。

### 25. 字體基準線與行內文字規範 (v1.0.109)
- 字型對齊使用實際 ascent、descent、line gap 與 egui 備援字型置中規則校正，不得以字元外框頂部／底部、平均字高或固定像素偏移代替基準線。保留 glyph 大小與字寬；像素取整允許備援字型最多一個實體像素差。
- 行號與程式碼共用同一字型和 line_height，測試最終繪製位置的基準線必須相同。
- 段落及標題中的連結、樣式與彩色 Emoji 共用完整 galley，禁止以獨立可換行 Label 置中拼接。Emoji 保留原字元作為排版／搜尋佔位，SVG 依實際 glyph 位置繪製；連結依各行文字範圍建立可點擊區。
- Windows 回歸覆蓋不同 DPI、70%–180% 字型比例、短／多行儲存格、編輯器、窄視窗、連結點擊與跨樣式搜尋，並保留原生視窗截圖。測試截圖與 OpenGL 驅動不得加入發布套件。

---

### 26. 相依安全稽核維護規範 (v1.0.110)
- 排程稽核失敗須先讀取 cargo-audit 與 cargo-deny 完整日誌，分辨漏洞、撤回版本及 Action 執行環境警告；不得以忽略通報或關閉檢查取代修補。
- 優先以 Cargo 定向更新受影響的相依套件及鎖定檔，保留其他相依版本；修正後須通過雙架構 CI 與安全稽核才可發布。
- Checkout 使用支援 Node.js 24 的版本；安全稽核固定 Ubuntu 24.04，避免 ubuntu-latest 自動換代造成未驗證的環境變更。

## 🚀 標準開發與發布工作流程 (Standard Release Workflow)

當進行程式碼修改與功能更新時，請遵循以下五步驟標準流程：

```bash
# 1. 升級版本號與相關程式碼、雙語 README、AGENTS.md

# 2. 進行 Git 提交 (使用全中文 Commit Message)
git add .
git commit -m "更新說明與新功能描述..."

# 3. 推送主分支
git push origin main

# 4. main 的 CI 通過後會自動建立標籤與發布；手動發布時才執行以下指令
# 建立對應版本的 Release Tag 並推送 (觸發 GitHub Actions 雲端自動編譯與發布)
git tag vX.Y.Z
git push origin vX.Y.Z

# 5. 追蹤 GitHub Actions CI/CD 雲端編譯狀態並驗證發布 (Mandatory)
# 透過 https://github.com/BingFengHung/flash-md/actions 確認 Workflow 成功通過並產出 Release
```
