# 目前狀態（CURRENT-STATE）

> 最後更新：2026-12-14｜目前階段：48 頁簡報升級＋雄獅文具配色定稿上線（已遷至 `course-make-6hrs` 獨立倉）

## 現況摘要
- Make 6 小時實戰班全套教材（6 單元＋附錄、4 份實機 0 紅球藍圖、互動網頁講義、53 頁 PDF、48 頁雙版簡報、講師口說稿）皆已定稿並統一為雄獅文具配色（水藍 `#3AC9D9`／暖灰 `#ACA39C`／淺灰米 `#EDE9E9`／深咖啡 `#3E352D`）。
- 線上站（`https://skypai0326.github.io/course-make-6hrs/`；原 `Make-6hrs` 舊站已設自動轉址）已完成同步部署（`main` `7194de9`、`gh-pages` `2e6a884`）。

## 下一步（Next Actions）
1. **[優先]** 開課前 15 分鐘依 `units/appendix-課前準備與附錄.md`「附錄五」完成 8 項實機走查，並於投影環境抽檢線上 `slides.html` 與本機 `docs/slides-instructor.html`（按 `N` 檢視備忘錄）。
2. 若需淡江大學場開課前通知信、課前檢核表單或大螢幕 QR Code 入口頁，直接沿用雄獅色系產出。
3. 日後若微調內容，執行 `bash scripts/deploy_gh_pages.sh` 重建推送（`Make-6hrs-講師口說稿.md` 維持本機不提交）。

## 最近完成階段（保留近 3–5 筆）
- 2026-12-14：倉庫由 `Make-6hrs` 遷至獨立倉 `course-make-6hrs` 並完成本機目錄／`origin` 同步，`Make-6hrs-講師口說稿.md` 加入 `.gitignore` 保護不提交。
- 2026-12-04：全套套用雄獅文具配色（`#3AC9D9`/`#ACA39C`/`#EDE9E9`/`#3E352D`），重建網頁（含 5 張 SVG）、48 頁雙版簡報與 53 頁 PDF（頁碼 0 偏移），並推送 `main` (`7194de9`) 與 `gh-pages` (`2e6a884`)；產出見 `scripts/build_*.py`、`web/*`、`docs/slides-instructor.html`。
- 2026-12-04：課堂簡報自 28 頁擴充至 48 頁全覆蓋教學版並 1:1 對齊 `Make-6hrs-講師口說稿.md`，Playwright 1920×1080 驗證 0 溢版（`main` `be4fa16`、`gh-pages` `8456962`）。
- 2026-12-03：完成淡江大學場 6 小時講師口說稿，產出見 `Make-6hrs-講師口說稿.md`（本機未提交）。
- 2026-12-02：完成 0 基礎視角全套走查與 19 項修正，重建 53 頁 PDF 與互動網頁。

## 有效決策與限制
- 公開／私密分離：`web/slides.html` 0 講師備忘；`docs/slides-instructor.html` 不上 `gh-pages`；`Make-6hrs-講師口說稿.md` 維持本機不 commit。
- 全課視覺與 SSOT：雄獅色系（主 `#3AC9D9`／深字 `#159CAE`・`#0C6C7A`／輔 `#ACA39C`・`#EDE9E9`／深咖 `#3E352D`）、`Gemini 3.5 Flash Lite`、`Subject = 測試`、Gmail V4 直接授權、`01_行政信件追蹤總表`（11＋12 欄）。
- 文風紅線：嚴禁 AI 二元對比句式與浮誇修辭，維持直白、一步一動作。

## 深入紀錄索引（冷存檔，按需讀取）
- [2026-12-04 雄獅色系全套換色與上線紀錄](./checkpoints/2026-12-04-simbalion-theme.md)：查詢完整色票對照、WCAG 對比設計與部署紀錄。
- [2026-12-04 48 頁簡報升級與口說稿對齊紀錄](./checkpoints/2026-12-04-slides-48-upgrade.md)：查詢 48 頁簡報規格、頁型分工與溢版驗證。
- [全課進度與 SSOT 總表](../進度紀錄.md)／[課程總藍圖](./課程總藍圖.md)：查詢完整測試信定錨與歷史變更日誌。
