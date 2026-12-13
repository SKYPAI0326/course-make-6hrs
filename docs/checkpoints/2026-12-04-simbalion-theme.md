# Checkpoint：2026-12-04 雄獅文具（SIMBALION）色系全套套用與上線

## 背景與目的
依使用者參考 `https://www.lugo.tw/tw/wewrite/detail/website-color-guide` 文中「雄獅文具（SIMBALION）」配色實例，將全套課程交付物（48 頁雙版簡報、互動網頁講義、53 頁 A4 PDF）由原紫色系全面升級為清爽高可讀的水藍 × 暖灰淺米 × 深咖啡色系。

## 核心色票與對比規格
- **主色（清爽水藍）**：`#3AC9D9`（橫幅、進度條、封面主標籤、深咖底亮標與重點線）；白底／按鈕文字採同色相高對比深水藍 `#159CAE`／`#0C6C7A`（符合 WCAG AA 閱讀對比）；柔和淺底 `#E8F8FA`／`#F2FBFD`、邊框 `#9CE4ED`。
- **輔助色（暖灰 × 淺灰米）**：`#ACA39C`（架構連線、分隔線、框線）與 `#EDE9E9`／`#F5F3F2`（整體畫布紙底、表頭與標籤底色）。
- **點綴色（深咖啡）**：`#3E352D`（主內文墨色、深色章節頁、深色程式碼與 Bundle 面板、下午場橫幅），搭配 `#2B241F` 簡報外框。
- **語意狀態色**：保留協調松青綠（`#1E7E78`）、溫潤琥珀（`#B45309`）與沉穩磚紅（`#B91C1C`）以清楚區分成功、警示與錯誤。

## 完成成果與產出路徑
- **建置腳本**：`scripts/build_slides.py`、`scripts/build_web.py`、`scripts/build_pdf.py`（驗證 0 殘留舊紫色）
- **交付物重建**：
  - `web/slides.html`（48 頁學員公開版，0 講師備忘）
  - `docs/slides-instructor.html`（48 頁講師本機版）
  - `web/index.html`（含 5 張向量 SVG 全數換色）
  - `web/Make-6hrs-學員講義.pdf`（維持精準 **53 頁**，目錄頁碼 0 偏移）

## 驗證與部署紀錄
- **視覺實機抽檢**：以 Playwright 與 PyMuPDF 擷圖檢視簡報 `#01`、`#02`、`#04`、`#08`、互動網頁首頁及 PDF 第 1、3 頁（含四層架構 SVG），確認色系一致、文字對比清晰、0 溢版。
- **Git 提交與上線**：
  - `main`：`7194de9`（`style: apply SIMBALION aqua-taupe-espresso palette across slides, web, and PDF`）
  - `gh-pages`：`2e6a884`（`git subtree push --prefix web origin gh-pages`）
