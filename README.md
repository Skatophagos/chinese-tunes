# 古歌謠輯本互見檢索 · Concordance of Early Chinese Songs and Ballads

明清以來七種歌謠輯本的互見索引：5311 首歌謠，每首記出處、收錄於哪幾本、在各書中的卷次、書內序號與頁碼，正文用繁體。介面可切換中文／English。

A cross-index of seven anthologies of early Chinese songs, ballads, proverbs and prophecies (yáo 謠, yàn 諺, chèn 讖): 5,311 pieces, each with its source and its juàn, entry number and page in every anthology that includes it. The interface switches between Chinese and English.

線上版（開啟 GitHub Pages 後）· Online (once GitHub Pages is enabled): <https://skatophagos.github.io/chinese-tunes/>

## 收錄七書 · The seven anthologies

| 代號 Code | 書名 Title | 編者 Compiler | 年代 Date |
| --- | --- | --- | --- |
| FY 風 | 古今風謠 Gǔjīn fēngyáo | 楊慎 Yáng Shèn | 1543 |
| SJ 紀 | 古詩紀 Gǔshī jì | 馮惟訥 Féng Wéinè | 1557 |
| YY 苑 | 古樂苑 Gǔyuè yuàn | 梅鼎祚 Méi Dǐngzuò | 1591 |
| SY 源 | 古詩源 Gǔshī yuán | 沈德潛 Shěn Déqián | 1719 |
| YZ 諺 | 古謠諺 Gǔ yáoyàn | 杜文瀾 Dù Wénlán | 1861 |
| LU 逯 | 先秦漢魏晉南北朝詩 Xiān Qín Hàn Wèi Jìn Nánběicháo shī | 逯欽立 Lù Qīnlì | 1983 |
| CH 讖 | 古謠讖 Gǔ yáochèn | 欒保群 Luán Bǎoqún | 2018 |

## 檔案 · Files

- `index.html` + `db.json`：網頁版，放在同一資料夾，經由網頁伺服器（如 GitHub Pages）開啟。The web version: keep both files together and serve them over HTTP, e.g. with GitHub Pages.
- `chinese-tunes-offline.html`：單檔版，資料已內嵌，下載後雙擊即可在瀏覽器離線開啟。The single-file version has the data built in: download it and open it offline with a double-click.

直接雙擊 `index.html` 在多數瀏覽器中會讀不到 `db.json`（瀏覽器禁止本機網頁讀取檔案），本機使用請開單檔版。Opening `index.html` directly from disk usually fails because browsers block local pages from reading `db.json`; use the single-file version offline.

## 開啟 GitHub Pages · Enabling GitHub Pages

1. Settings → Pages → Build and deployment：Source 選 “Deploy from a branch”，Branch 選 `main`、資料夾 `/ (root)`，按 Save。Under Settings → Pages, choose “Deploy from a branch”, branch `main`, folder `/ (root)`, and save.
2. 一兩分鐘後網址會出現在同一頁：`https://skatophagos.github.io/chinese-tunes/`。After a minute or two the address appears on the same page: `https://skatophagos.github.io/chinese-tunes/`.

`db.json` 約 3.4 MB，在 GitHub 單檔 100 MB 的上限之內。`db.json` is about 3.4 MB, well under GitHub's 100 MB per-file limit.

放到 Neocities 請用單檔版：Neocities 免費帳號不能上傳 `.json` 檔。For Neocities, use the single-file version, since free Neocities accounts cannot upload `.json` files.

## 使用 · Use

- 檢索框可輸入題名、正文或出處，繁簡皆可。Search by title, text or source, in traditional or simplified characters.
- 輸入編號直接查：`G0361`（總號）、`謠諺1402` 或 `YZ1402`（某書第幾條）。Look up numbers directly: `G0361` for a concordance number, `YZ1402` for an entry in one anthology.
- 點書名可限定「收錄於某書」，勾選「上方所選書須全部收錄」則要求同時收錄。Click anthologies to filter; tick the checkbox to require all selected ones.
- 總號依「最早收錄之輯本」排序；各書序號為該書全書條目的先後次序。Concordance numbers follow the earliest anthology that includes each piece; entry numbers follow each anthology's own order.

## 資料來源與校核 · Sources and reliability

- 古謠諺、古詩源、古今風謠：簡體錄文轉繁，並與中華書局 1958、1963、1985 年本 PDF 的 OCR 逐字對齊；一簡多繁的字依 PDF 決定，頁碼依 PDF。Simplified transcriptions converted to traditional and aligned character by character with OCR of the Zhōnghuá editions (1958, 1963, 1985); ambiguous characters and page numbers follow the PDFs.
- 古詩紀、古樂苑：正文取自 Kanseki Repository（Kanripo）文淵閣四庫全書本錄文，位置以四庫本卷、葉標示；古詩紀另注 Internet Archive 四庫本掃描（浙江大學圖書館，38 冊）的冊次與 PDF 頁，並可直接連到該頁。Texts from the Kanseki Repository (Kanripo) transcriptions of the Wényuāngé Sìkù quánshū edition, located by Sìkù juàn and leaf; Gǔshī jì entries also give the volume and PDF page of the Sìkù scan on the Internet Archive (Zhèjiāng University Library, 38 volumes), with a direct link.
- 逯欽立：簡體錄文轉繁，未與 PDF 逐字對齊；頁碼為依書口抽樣推算的約略頁。Converted from a simplified transcription without alignment to the PDF; page numbers are estimates.
- 古謠讖：只收目錄標題（謠讖關鍵句）、所注出處與頁碼，取自 PDF OCR，未收欒氏按語。Only contents-page headings, cited sources and page numbers, by OCR; the compiler's commentary is not included.
- 每條著錄旁標有校核狀態（已校／部分／未校／四庫／OCR）。「已校」只表示繁體字形以 PDF 為準，不等於全文逐字校過。Every entry carries a status label; “Checked” means the traditional character forms follow the PDF, not that the whole text has been proofread.

詳細凡例見《古歌謠輯本互見索引：凡例與說明》。Full editorial notes are in the accompanying document.

## 公開發布前請確認 · Before publishing publicly

- 古詩紀、古樂苑正文來自 Kanripo，請確認其授權條款並註明出處。The Gǔshī jì and Gǔyuè yuàn texts come from Kanripo; check its licence terms and credit it.
- `db.json` 內的繁簡對照表取自 OpenCC（Apache License 2.0）。The character-mapping table in `db.json` is derived from OpenCC (Apache License 2.0).
- 本 repository 尚未附授權檔，請自行選擇（如 CC BY 4.0）後加入 `LICENSE`。No licence file is included yet; choose one (for example CC BY 4.0) and add it as `LICENSE`.
