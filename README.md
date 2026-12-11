# Biochem Prep Master｜生化國考練習系統

一個為醫學生設計的生物化學題庫練習網站，整合章節練習、模擬考、錯題本、收藏、題庫搜尋、標籤題庫與 AI 輔助解析，幫助學生有效複習生物化學並準備考試。

網站介紹頁：`about.html`

開發者：康展碩

## 主要功能

- 3,421 題內建題庫，涵蓋 CH03–CH26 等章節
- 練習模式與考試模式，選項順序隨機排列
- 錯題本、收藏與個人筆記
- 依關鍵字、章節、來源與年份搜尋題目
- 章節精熟度與學習進度統計
- 中英題目顯示與翻譯快取
- AI 解剖、記憶口訣、錯題盲點分析與智能命題（需自行輸入 Gemini API Key）
- 學習紀錄匯出與還原備份
- 開啟網站時檢查新版題庫，提醒主畫面使用者更新

## 使用方式

直接開啟 `index.html` 即可使用；部署於 GitHub Pages 時，首頁為測驗大廳，`about.html` 為網站介紹頁。

學習紀錄、錯題、收藏、筆記與 API Key 保存在使用者裝置的瀏覽器 localStorage 中，不會上傳到伺服器。手機與平板進度彼此獨立，換裝置前請先使用網站內的匯出備份功能。

## 更新題庫

新增題目或功能後，請同步更新：

1. `index.html` 內的 `APP_VERSION`
2. `version.json` 內的 `version` 與 `totalQuestions`

這樣已將網站加入主畫面的使用者，開啟時就能收到更新提示。

## 使用技術

- HTML / CSS / JavaScript
- Tailwind CSS
- localStorage
- Gemini API
- GitHub Pages
